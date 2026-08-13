# Domain 2 Concepts — Data Preparation

Pattern used throughout: **CONCEPT → INTUITION → REAL SYSTEM EXAMPLE → DATABRICKS IMPLEMENTATION →
TRADE-OFF → EXAM SCENARIO → WHY OTHER ANSWERS ARE WRONG.** Depth markers on every section.

Primary doc anchors (verified 2026-08, full URLs in `13_sources/research_vector_search_serving.md`):
- https://docs.databricks.com/aws/en/vector-search/vector-search-retrieval-quality
- https://docs.databricks.com/aws/en/vector-search/vector-search
- https://docs.databricks.com/aws/en/vector-search/create-vector-search
- https://docs.databricks.com/aws/en/vector-search/query-vector-search

---

## §1 Document ingestion — choosing the extraction package [MUST KNOW]

### CONCEPT
Before you can chunk or embed anything, you must turn a source file into plain text. The correct
Python package is determined by **what the bytes actually are**, not by the file extension or by
what the document "is about".

### INTUITION
Three fundamentally different kinds of input exist:
1. **Encoded text** — the characters are in the file (text-layer PDF, HTML, DOCX, JSON, TXT).
   You need a *parser* that understands the container format.
2. **Pixels** — the "text" is an image (scans, photos, screenshots, image-only PDFs). No parser can
   help; you need **OCR** to recognize characters from pixels.
3. **Not yet on your disk** — content lives on websites you must fetch first. That's a *crawler*,
   which is an acquisition tool, not an extraction tool.

The single most common exam trap is offering an HTML parser for images, or a crawler for local files.

### THE PACKAGE MAP (memorize cold)

| Source format | Package | What it actually does |
|---|---|---|
| PDF **with a text layer** | **pypdf** | Extracts embedded text; simple, few lines of code |
| PDF with **tables / layout** you must preserve | **pdfplumber** | Text + table/word geometry extraction from text-layer PDFs |
| **Scanned images / photos** (.jpeg, .png) or image-only PDFs | **pytesseract** (Tesseract OCR) | Optical character recognition on pixels |
| **HTML / XML** files you already have | **BeautifulSoup** (bs4) | Parses markup tree; lets you select/strip tags (nav, footer) |
| Websites you must **fetch at scale** | **scrapy** | Crawling/spidering framework (acquisition, pair with a parser) |
| **.docx** Word documents | **python-docx** | Paragraphs, tables, styles from Office XML |
| **Mixed corpus, many formats at once** | **unstructured** | One library that routes PDFs/HTML/DOCX/images to partitioners |
| **JSON / JSONL** | stdlib `json` / Spark reader | It's already structured — parse, don't "extract" |
| Plain text / Markdown | plain file read | Nothing to extract |

Quick discriminators:
- **pypdf vs pdfplumber**: both need a text layer. pypdf = fewest lines for plain text;
  pdfplumber when the question stresses **tables, columns, or layout coordinates**.
- **pypdf vs pytesseract**: run pypdf on a scan and you get **empty strings** — there is no
  embedded text to extract. "pypdf returns empty/garbage on these PDFs" ⇒ they are scans ⇒ OCR.
- **BeautifulSoup vs scrapy**: bs4 *parses* markup you already have; scrapy *fetches* pages.
  "Saved HTML files" ⇒ bs4. "Crawl the docs site every night" ⇒ scrapy (then parse with bs4).
- **unstructured**: the "many heterogeneous formats, one pipeline" answer — accepts more
  dependency weight in exchange for not writing per-format code.

### REAL SYSTEM EXAMPLE
An enterprise knowledge assistant ingests: (a) product manuals as digital PDFs → pypdf;
(b) 15 years of vendor invoices scanned to .png → pytesseract; (c) the public support site saved as
HTML exports → BeautifulSoup with nav/footer stripping; (d) HR policies in .docx → python-docx.
A team that standardizes on `unstructured` covers all four with one partitioning call — at the cost
of a heavier dependency and less per-format control.

### DATABRICKS IMPLEMENTATION
- In a Databricks RAG pipeline these libraries run inside a notebook/Lakeflow job (often via a
  Spark UDF over a binary-file DataFrame) writing extracted text to a Delta table.
- Databricks-native alternative: **`ai_parse_document`** (an AI Function) parses PDFs — the
  retrieval-quality docs recommend it for PDF parsing without managing an OCR/parser stack.
  https://docs.databricks.com/aws/en/vector-search/vector-search-retrieval-quality

### TRADE-OFF
Specialized parser = fewest lines, best fidelity for that one format. General tool (unstructured,
ai_parse_document) = one code path for everything, less control, heavier. OCR = the only option for
pixels, but slower, error-prone (misrecognized characters become embedded noise), and needs quality
review downstream.

### EXAM SCENARIO (≈ official Q3)
"Sources are scanned .jpeg/.png images; the engineer wants the fewest lines of code. Which package?"
→ **pytesseract**.

### WHY OTHER ANSWERS ARE WRONG
- *BeautifulSoup / pyquery*: parse HTML/XML markup — there is no markup in a .jpeg.
- *scrapy*: crawls websites — the files are already local, and it still couldn't read pixels.
- *pypdf*: needs an embedded text layer; scans have none.

---

## §2 Document quality filtering [MUST KNOW]

### CONCEPT
Filter out content that will be embedded and retrieved but can never *answer* anything:
navigation menus, headers/footers, cookie banners, legal boilerplate, ads, duplicated documents,
and malformed extraction output (OCR garbage, encoding errors, empty strings).

### INTUITION
The retriever returns the K most *similar* chunks — not the K most *useful*. Every junk chunk in
the index competes for those K slots. Boilerplate is especially toxic because it is repeated across
thousands of pages, so it matches *everything* weakly and floods results. Garbage in the index is
worse than a smaller index: **retrieval quality is bounded by corpus quality**.

### WHAT TO FILTER (checklist)
1. **Structural boilerplate** — nav bars, sidebars, footers, headers, cookie/consent banners
   (strip at parse time: bs4 tag/CSS selection is the tool).
2. **Repeated page furniture** — running headers/footers and page numbers in PDFs (they get
   glued mid-sentence into chunks and corrupt semantics).
3. **Duplicates and near-duplicates** — same doc in two portals, versioned copies, mirrored
   pages. Dedupe by content hash (exact) or similarity threshold (near-dupes). Duplicates waste
   vector-record budget AND can fill all top-K slots with the same text, crowding out the second
   piece of evidence an answer needs.
4. **Malformed extraction** — empty strings (scans through pypdf), mojibake/encoding errors, OCR
   noise, table extractions collapsed into word soup. Validate with cheap heuristics: min length,
   ratio of alphanumeric chars, language detection.
5. **Stale / superseded versions** — either filter out, or keep with a `version`/`effective_date`
   metadata column so retrieval can filter (see §4, §7.2).
6. **Irrelevant sections** — legal disclaimers repeated on every doc, signature blocks, email
   footers/threads quoted repeatedly.

### REAL SYSTEM EXAMPLE
A support-docs RAG kept answering every question with the same "Contact our support team 24/7…"
footer because it appeared on all 8,000 pages — it was the nearest neighbor to *everything*
customer-service-flavored. Stripping the footer at parse time fixed answer quality more than any
retriever tuning did.

### DATABRICKS IMPLEMENTATION
Quality filtering is a Delta-to-Delta transformation step in the ingestion pipeline
(raw extracted text table → cleaned table → chunked table), so it is versioned, auditable, and
re-runnable. The cleaned table is what the Delta Sync index syncs from — fixing the filter and
re-syncing repairs the index without touching serving code.

### TRADE-OFF
Aggressive filtering risks deleting real content (a "footer" regex that eats the last paragraph);
lax filtering leaves noise that silently caps retrieval quality. Prefer *structural* removal at
parse time (drop the `<nav>` element) over post-hoc regex, and keep raw + cleaned as separate Delta
tables so filtering is reversible.

### EXAM SCENARIO
"A RAG app over exported web pages frequently retrieves navigation menus and cookie notices instead
of substantive content. What is the best fix?" → strip the boilerplate elements during HTML parsing
(BeautifulSoup), re-chunk, re-index.

### WHY OTHER ANSWERS ARE WRONG
- *Increase top-K*: retrieves MORE junk along with more content; treats the symptom.
- *Bigger LLM*: the model cannot cite content that was never retrieved; junk still occupies context.
- *Lower chunk size*: makes more, smaller junk chunks — worse.
- *Prompt "ignore navigation text"*: burns context and is unreliable; the junk still displaces
  real evidence in the top-K.

---

## §3 Chunking strategies [MUST KNOW]

### CONCEPT
Chunking splits extracted documents into the units that get embedded, indexed, retrieved, and
stuffed into the LLM prompt. **The chunk is the atom of retrieval**: one chunk = one embedding =
one vector record = one candidate context passage.

### INTUITION
Two forces pull in opposite directions:
- **Small chunks** → each embedding represents one focused idea → precise matching → but retrieved
  context may lack surrounding information ("who is 'he'?" — antecedent was in the previous chunk),
  and record count explodes.
- **Big chunks** → complete context arrives with each hit → but the embedding averages many topics
  ("diluted" vectors match everything a little and nothing well), chunks may exceed the embedding
  model's context window (silent truncation!), and fewer chunks fit in the LLM prompt.

There is no universal best size; the docs suggest **starting points of 256 / 512 / 1024 bytes** and
tuning with retrieval evaluation (https://docs.databricks.com/aws/en/vector-search/vector-search-retrieval-quality).

### §3.1 The strategy families

| Strategy | How it splits | Best for | Weakness |
|---|---|---|---|
| **Fixed-size (chars/bytes)** | Every N characters (+ overlap) | Quick baseline, uniform prose | Cuts mid-sentence/mid-word; ignores structure |
| **Token-based fixed** | Every N *tokens* of the embedding model's tokenizer | Guaranteeing chunks fit the embedding context window | Still ignores semantic boundaries |
| **Recursive (character) splitting** | Try separators in order (¶¶ → ¶ → sentence → word) until pieces fit the size budget | General default; keeps natural boundaries when possible | Not structure-aware beyond separators |
| **Section-aware / structure-aware** | Split on document structure: Markdown/HTML headings, docstrings, clauses | Manuals, contracts, wikis, code — anything with meaningful headings | Needs parseable structure; sections vary wildly in size (may still need a size-capped second pass) |
| **Semantic chunking** | Embed sentences, split where topic similarity drops | Unstructured prose without headings | Extra embedding compute at ingestion; nondeterministic sizes |
| **Parent-child (small-to-big)** | Index small child chunks; return the larger parent (or doc summary) as LLM context | Precision matching + complete context at once | Two-level bookkeeping (parent_id), larger prompt payloads |

**Overlap** repeats the tail of chunk *i* at the head of chunk *i+1* so sentences/ideas that
straddle a boundary exist intact in at least one chunk. Typical 10–20%. Overlap is insurance
against boundary loss — paid for in **more chunks, more storage, duplicated text in results**.

**Model constraints bind twice** [MUST KNOW]:
1. **Embedding model context length** — chunk tokens MUST fit or the tail is silently truncated
   and never searchable. This is why token-based sizing exists, and it drives embedding-model
   choice (official Q4: pick the *smallest* model whose context ≥ max chunk size when cost/latency
   dominate).
2. **LLM context window** — top-K × chunk size + prompt + history must fit the generator. Bigger
   chunks ⇒ lower feasible K.

### §3.2 REAL SYSTEM EXAMPLE
A contracts assistant: clause-aware (section-aware) chunking, one clause per chunk with
`{contract_id, clause_number, effective_date}` metadata — because users ask about *clauses*, and a
fixed 500-token window would weld the end of clause 7 to the start of clause 8, producing chunks
that answer neither. A news-archive RAG with no structure at all uses recursive splitting at ~400
tokens with 15% overlap.

### §3.3 THE ARITHMETIC — vector record count [MUST KNOW — official Q1 territory]

With sliding-window chunking, each chunk advances the window by (chunk_size − overlap):

```
record_count ≈ corpus_tokens / (chunk_size − overlap)
```

Worked example — 100M-token corpus:

| chunk_size | overlap | stride | records |
|---|---|---|---|
| 256 | 128 (50%) | 128 | ~781K |
| 256 | 32 | 224 | ~446K |
| 512 | 50 | 462 | ~216K |
| 1024 | 100 | 924 | ~108K |

Four levers, know their directions cold:
- **chunk size ↑ ⇒ record count ↓** (same corpus, fewer pieces)
- **overlap ↓ ⇒ record count ↓** (less re-embedded duplicate text)
- **embedding dimension** ⇒ changes each vector's **SIZE** (bytes, storage, ANN speed) — **count
  unchanged**. Switching 1024-dim → 384-dim does NOTHING to a row-count/record-count limit.
- **dedup/filtering ⇒ record count ↓** (smaller corpus) — the only *corpus-side* lever.

Capacity context (see `13_sources/research_vector_search_serving.md`): standard Vector Search
endpoints hold ~320M vectors @768-dim, storage-optimized ~1B; 1 VSU covers 2M (standard) vs 64M
(storage-optimized) vectors @768-dim. Fewer records and smaller dimensions both cut VSU cost — via
different axes.

### EXAM SCENARIO (≈ official Q1)
"150M embeddings, vector DB caps at 100M records. Pick TWO actions that reduce record count."
→ **increase chunk size** + **decrease overlap**.

### WHY OTHER ANSWERS ARE WRONG
- *Decrease chunk size / increase overlap*: both INCREASE count.
- *Smaller embedding model (fewer dims)*: shrinks bytes per record; you still embed the same
  number of chunks. The record cap is still breached. (Count vs size — never mix the axes.)

### §3.4 Section-aware chunking [SHOULD KNOW]
Split where the *author* split: headings, clauses, docstrings. Chunks inherit natural topical
coherence and carry citable locators (`section="4.2 Warranty"`). The exam clue is any mention of
document structure: "markdown headings", "contract clauses", "API reference sections", "HR policy
articles". When sections exceed the embedding window, apply a recursive size-capped pass *within*
sections — structure first, size second.

### §3.5 Semantic chunking [SHOULD KNOW]
Compute sentence embeddings at ingestion and cut where consecutive-sentence similarity drops
(topic shift). Best answer when the corpus is **unstructured prose with no headings** and fixed
windows demonstrably split ideas. Trade-off: ingestion-time embedding cost and variable chunk
sizes. It is an *ingestion-time* investment — zero query-time latency cost.

### §3.6 Parent-child / small-to-big retrieval [SHOULD KNOW]
Embed and search **small child chunks** (precise matching); return the **parent** (enclosing
section/doc, or a doc summary column) to the LLM (complete context). Decouples the matching unit
from the context unit — the direct answer to "small chunks retrieve precisely but the LLM lacks
surrounding context".

Databricks implementation: store `parent_id` / parent text or `parent_doc_summary` as columns on
the chunk row; retrieve child, return parent columns via the `columns` parameter of
`similarity_search` — the built-in reranker can even rerank on `parent_doc_summary`
(https://docs.databricks.com/aws/en/vector-search/vector-search-retrieval-quality).

**Why not just bigger chunks?** Bigger chunks degrade *matching* (diluted embeddings).
Parent-child keeps matching sharp AND context complete — paying with index bookkeeping and larger
prompt payloads.

---

## §4 Writing chunked text to Delta / Unity Catalog [MUST KNOW]

### CONCEPT
The chunked corpus lands in a **Delta table registered in Unity Catalog**; a **Delta Sync index**
is created FROM that table. Order of operations matters and is directly examinable.

### THE CANONICAL SEQUENCE
1. **Extract** raw documents → text (per-format packages, §1) → raw Delta table.
2. **Clean/filter** (§2) → cleaned Delta table.
3. **Chunk** (§3) — typically `explode()` one row-per-document into row-per-chunk.
4. **Assign a unique primary key per chunk** (e.g. `chunk_id`) — the index requires a PK; note
   `_id` is a **reserved column name** (https://docs.databricks.com/aws/en/vector-search/create-vector-search).
5. **Attach metadata columns**: source URI/path, doc id, section/page, title, timestamps, version,
   access tags — this is what enables metadata filtering (§7.2), citations, and re-ingestion.
6. **Write to a UC Delta table** (needs `CREATE TABLE` privilege on the target schema) and
   **enable Change Data Feed** on the source table — required for Delta Sync on standard endpoints:
   `TBLPROPERTIES (delta.enableChangeDataFeed = true)`.
7. **Create the Vector Search index** from the table:
   - **Databricks-managed embeddings**: point the index at the text column + an embedding model
     endpoint; Databricks computes and syncs embeddings.
   - **Self-managed embeddings**: you precompute an `array<float>` column yourself; sync is still
     automatic. (You cannot convert self-managed → managed later.)
8. **Choose sync mode**: continuous (near-real-time, standard endpoints only, higher cost) or
   triggered (manual/scheduled; the ONLY mode on storage-optimized endpoints).

### INTUITION
Delta as the substrate means the chunk corpus gets everything the Lakehouse already gives tables:
ACID upserts (re-ingest one doc without rebuilding), time travel, lineage, and **UC governance**
(the same grants/permissions model as all other data). The index is a *derived artifact* of the
table — fix the table, sync, and the index follows.

### REAL SYSTEM EXAMPLE
Nightly job: new PDFs land in a UC Volume → extraction + cleaning + chunking job MERGEs into
`prod.rag.doc_chunks` (PK `chunk_id`, metadata `source_path, doc_id, section, ingested_at`) → the
Delta Sync index picks up changed rows via CDF on the next triggered sync. A bad parse discovered
in prod is fixed by repairing rows in the table — no serving change.

### TRADE-OFF
Managed embeddings = least code, embedding model choice bound to the index (default works;
production recommendation on standard endpoints: `databricks-qwen3-embedding-0-6b` with provisioned
throughput). Self-managed = full control over embedding computation, but you own the pipeline and
its failure modes. Continuous sync = freshness at standing compute cost; triggered = cheap, stale
between syncs.

### EXAM SCENARIO
"Order the operations to make chunked documents searchable in Mosaic AI Vector Search."
→ extract → clean → chunk (+ per-chunk id + metadata) → write UC Delta table (CDF enabled) →
create Delta Sync index against an endpoint → sync.

### WHY OTHER ANSWERS ARE WRONG
- *Create the index first, then load chunks into it*: a Delta Sync index is created FROM a table;
  data flows table → index. (Only a Direct Vector Access index takes direct writes — and then YOU
  manage all updates; it's the niche answer, not the default.)
- *Skip the primary key*: the index requires one; and without stable ids you can't upsert or trace
  a retrieved chunk to its source.
- *Embed first, then chunk*: you embed *chunks*; chunking precedes embedding by definition.
- *Store chunks in cloud object storage as JSON*: loses ACID/CDF sync/governance; Delta+UC is the
  documented substrate.

---

## §5 Source selection — what belongs in vector retrieval (and when RAG is WRONG) [MUST KNOW]

### CONCEPT
Pick the storage/access pattern per *kind of knowledge*. Vector retrieval is ONE of five options:

| Knowledge kind | Right home | Signal |
|---|---|---|
| Unstructured explanatory text (manuals, policies, wikis, past tickets) | **Vector index (RAG)** | "answers questions about/explains…" |
| **Specific values keyed by an ID** (order status, bill date, account balance) | **Structured table / feature-lookup / SQL tool** | an id or account number appears in the question |
| Live transactional state (inventory now, ticket status now) | **Transactional system via API/tool call** | "current", "right now", changes by the minute |
| Stable world knowledge the base model already has | **Model knowledge** (no retrieval) | generic concepts, public knowledge |
| Style, tone, format, domain jargon | **Fine-tuning** | "respond in our house style", persistent format |
| Computations/actions | **Tools/functions** | "calculate", "look up", "create a ticket" |

### INTUITION
Embedding similarity finds *text that talks about the same topic*. It cannot find *the row where
transaction_id = 8842*. A shipping-policy chunk is maximally similar to "where is my order?" —
and maximally useless. Conversely, fine-tuning bakes knowledge into weights: fine for stable
style/jargon, absurd for facts that change daily (stale at the first data change, and a full
retrain to "update").

### REAL SYSTEM EXAMPLE (≈ official Q2)
Parts-selling assistant receives `account_id` + `transaction_id`; great on billing-policy
questions, fails on "when will my order arrive?". Missing piece: a **lookup table keyed by
transaction_id** carrying invoice + expected delivery date, exposed to the app/agent — NOT more
documents in the vector store.

### DATABRICKS IMPLEMENTATION
Structured lookups: Delta/feature tables via feature serving, a UC SQL function as an agent tool,
or a Genie space for NL-over-tables (Domain 3 covers agent wiring). Unstructured knowledge:
Vector Search. The point tested in THIS domain is only the *classification decision*.

### TRADE-OFF
Vector retrieval degrades gracefully with fuzziness but can't do exactness; SQL is exact but
needs a key; fine-tuning is durable but frozen; tools are live but per-call latency. Real apps
combine several — the exam asks which piece is MISSING for a specific failure.

### EXAM SCENARIO
"Assistant answers plan-feature questions well but fails 'when is MY next bill due?'" → add a
structured lookup keyed by account_id.

### WHY OTHER ANSWERS ARE WRONG
- *Add billing documents to the vector store*: policy text ≠ this customer's date; semantic
  retrieval cannot do keyed lookup.
- *Fine-tune on billing data*: volatile per-account facts in weights — stale immediately,
  operationally absurd, and a privacy hazard.
- *Prompt-engineer a heuristic ("add 14 days")*: hardcodes a guess; wrong data, not architecture.
- (Reverse direction — when documents ARE the fix: failures on general explanatory knowledge
  absent from the corpus. "It doesn't know our returns policy" ⇒ ingest the policy doc.)

---

## §6 Retrieval evaluation metrics [MUST KNOW]

### CONCEPT
Retrieval is evaluated **separately from generation**, against a ground-truth set of
(query → relevant document/chunk ids). The metrics differ in *what they reward*:

| Metric | Definition | Rewards | Use when |
|---|---|---|---|
| **Recall@K** | fraction of ALL relevant docs that appear in top-K | completeness | RAG default — the LLM can ignore extras, but can't cite what wasn't retrieved |
| **Precision@K** | fraction of the top-K that are relevant | purity of the context window | context budget is tight; noise measurably distracts the generator |
| **Hit rate @K** | 1 if ≥1 relevant doc in top-K, else 0 (averaged) | getting at least one hit | single-gold-answer eval sets; coarse smoke test |
| **MRR** | mean of 1/rank of the FIRST relevant result | putting one right answer near the top | one relevant doc matters and position counts (search bars, dedup lookups) |
| **NDCG@K** | discounted gain over GRADED relevance, normalized | full ranking quality with degrees of relevance | graded labels exist; ranking order across many results matters (search/recsys, reranker eval) |

### INTUITION
Ask two questions: *does rank order matter?* and *how many relevant docs are there?*
- Order-blind, many relevant → Recall/Precision@K.
- Order matters, one relevant → MRR.
- Order matters, graded relevance → NDCG.
- Just "did we find anything?" → hit rate.

For RAG specifically, **Recall@K is the headline metric**: every chunk the answer needs must be
IN the top-K, because the generator only sees those K. Precision matters second — irrelevant
chunks waste context and can mislead.

### REAL SYSTEM EXAMPLE
Tuning chunk size for a support RAG: build 50 (question → gold chunk ids) pairs, grid over
{256, 512, 1024}×overlap, compare Recall@5. This is also the loop that justifies chunking changes
(objective 2.6 "tools/metrics for retrieval evaluation" + S3's "chunking strategy from retrieval
evaluation").

### DATABRICKS IMPLEMENTATION
- `mlflow.genai.evaluate()` with retrieval-relevance scorers/judges over traces; the
  **RetrievalSufficiency** judge (one of the only judges REQUIRING ground truth, with Correctness)
  checks whether retrieved context suffices to answer — details in `06_evaluation_monitoring/`.
- Classic rank metrics (Recall@K etc.) can be computed directly over an eval Delta table of
  labeled (query, retrieved_ids, relevant_ids).

### TRADE-OFF
Recall@K is cheap to label (binary relevance) but blind to ordering; NDCG is the most informative
and the most expensive to label (graded judgments). Raising K raises recall "for free" on the
metric while silently spending LLM context and latency — always evaluate at the K you will serve.

### EXAM SCENARIO
"Team wants to verify that ALL information needed to answer is present in the retrieved set."
→ **Recall@K** (or the RetrievalSufficiency judge in MLflow terms).

### WHY OTHER ANSWERS ARE WRONG
- *Precision@K*: high precision is compatible with missing half the needed docs.
- *MRR*: only sees the FIRST relevant result — indifferent to completeness.
- *Hit rate*: one hit ≠ all needed evidence.
- *Answer-quality (LLM-judge) metrics alone*: confound retrieval and generation — you can't tell
  which stage failed. Evaluate the retriever in isolation first.

---

## §7 Advanced retrieval [MUST KNOW]

### §7.1 Lexical (BM25) vs dense (vector) vs hybrid + RRF

**CONCEPT.** BM25 scores exact token overlap (rare terms weigh more). Dense retrieval matches
meaning via embeddings. **Hybrid** runs both and merges rankings with **Reciprocal Rank Fusion**
(RRF, constant 60 in Databricks).

**INTUITION.** Dense retrieval is great at paraphrase ("laptop won't turn on" ↔ "computer fails to
boot") and terrible at identifiers: "error XR-2200-B" embeds close to every other error string.
BM25 nails exact tokens (SKUs, part numbers, error codes, names) and fails paraphrase. Hybrid
buys both failure modes' complements — for extra query-time work.

**DATABRICKS IMPLEMENTATION.** One parameter: `similarity_search(query_type="HYBRID")` (default
`"ann"`; `"FULL_TEXT"` = BM25-only, Beta, storage-optimized endpoints). Under the hood: HNSW ANN
(L2) + Okapi BM25, fused by RRF. Hybrid/full-text cap `num_results` at **200** (vs 10,000 ANN).
https://docs.databricks.com/aws/en/vector-search/query-vector-search

**TRADE-OFF / EXAM SCENARIO.** Hybrid costs query-time latency. Official Q6: when "latency is the
most critical metric", hybrid (and reranking) stay OFF; accuracy is bought *upfront* with a better
(fine-tuned) embedding model instead. Conversely: "semantic queries fine, exact part-number queries
fail, some latency headroom" → **enable hybrid** (the cheap targeted fix — before fine-tuning).

**WHY OTHER ANSWERS ARE WRONG.** *Fine-tune embeddings for part numbers*: slow, expensive, and
identifier matching is exactly what BM25 already does. *Full-text only*: loses paraphrase matching.

### §7.2 Metadata filtering [MUST KNOW]

Attach structured columns to chunk rows (§4) and constrain the search:
`filters={"product": "X", "version": "2026.1"}`. The docs call filtering "your biggest lever for
retrieval quality" — it can cut the search space 90%+, raising both precision and speed
(https://docs.databricks.com/aws/en/vector-search/vector-search-retrieval-quality).

Syntax differs by endpoint type [SHOULD KNOW]: **standard = dict** (`{"price <": 200}`,
`{"title NOT": "Hercules"}`); **storage-optimized = SQL-like string** (`'price < 200'`, LIKE with
`%`). Exam clue for filtering: "users get results from the wrong product version / region /
department" → the fix is metadata columns + filters, not a better embedding model. Filtering only
works if the metadata was written at ingestion — another reason §4's metadata step is not optional.

### §7.3 Query rewriting / expansion [SHOULD KNOW]

The user's raw query is often a bad search query (typos, chat context "what about the second one?",
underspecified terms). An LLM **rewrites** the query (resolve pronouns from history, add synonyms,
expand acronyms) *before* retrieval. This is a *pre-retrieval* fix: use it when the failure is
query-side (conversational follow-ups retrieving garbage), not corpus-side. Cost: one extra LLM
call of latency per query.

### §7.4 Multi-query retrieval [SHOULD KNOW]

Generate several reformulations (or decompose a multi-part question), retrieve for each, union/
fuse results (RRF again). Raises recall for ambiguous or compound questions ("compare the 2024 and
2026 policies" → two sub-queries). Cost: N× retrieval + a generation call. Exam discriminator vs
§7.3: rewriting fixes a *bad* query; multi-query covers a *broad/compound* one.

### §7.5 Reranking — retriever vs reranker vs LLM roles [MUST KNOW]

**CONCEPT.** Two-stage retrieval: a fast retriever (ANN/hybrid) overfetches candidates cheaply;
a **reranker** (cross-encoder) rescores each candidate *jointly with the query* — far more
accurate than embedding-distance ranking — and the top few survivors go to the LLM.

**Roles, one line each:** the **retriever** casts a wide, cheap net (recall); the **reranker**
re-orders that shortlist precisely (precision@top); the **LLM** reads the survivors and writes the
answer. The reranker never searches the whole index (too slow) and never generates text.

**INTUITION.** Bi-encoder retrieval compresses query and doc into separate vectors BEFORE they
meet — lossy. A cross-encoder reads query+doc *together*, token-by-token — accurate but O(candidates)
model calls, affordable only on a shortlist. Rerank = spend compute on 50 candidates, not 50M.

**DATABRICKS IMPLEMENTATION.** Built-in reranker `databricks_reranker` via the `reranker` argument
to `similarity_search`; automatically **overfetches ~50 docs** and reranks them (any combination of
text + metadata columns, e.g. `parent_doc_summary`); ~15% quality improvement; <1 s for 50 results
(~250 ms short chunks). Works with `VectorSearchRetrieverTool` unchanged. For <100 ms budgets the
documented answer is a lightweight cross-encoder (e.g. `cross-encoder/ms-marco-TinyBERT-L-2-v2`) on
custom Model Serving. https://docs.databricks.com/aws/en/vector-search/vector-search-retrieval-quality

**TRADE-OFF.** Reranking is a **query-time latency** spend. Fine for RAG agents (LLM generation
dominates total latency anyway; low/moderate QPS ~5). Wrong for latency-critical, high-QPS search
bars — official Q6 again.

**EXAM SCENARIO.** "Right documents are usually *somewhere* in the top-50 but rarely in the top-5
the LLM sees; generation latency dominates. What helps most?" → add the built-in reranker.

**WHY OTHER ANSWERS ARE WRONG.**
- *Increase K to 50 and give all to the LLM*: blows the context budget; mid-context evidence gets
  lost; more latency AND worse answers.
- *Fine-tune the embedding model*: heavyweight; the retriever already achieves recall — the gap is
  ordering, which is the reranker's job.
- *Swap the generator LLM*: generation can't fix what ranking buried below the cutoff.
- *Use the reranker as the retriever over the whole index*: computationally impossible; rerankers
  only rescore shortlists.

### §7.6 Putting it together — where each lever spends its cost [MUST KNOW]

| Lever | Improves | Cost lands at |
|---|---|---|
| Better/fine-tuned embedding model | matching quality | **upfront** (training/dev) — zero query-time |
| Semantic/section-aware chunking, filtering, dedup | corpus quality | **ingestion time** |
| Metadata filtering | precision + speed | ~free at query time (needs ingestion-time metadata) |
| Hybrid (BM25+RRF) | exact-term recall | query-time latency |
| Query rewriting / multi-query | query quality / recall | query-time latency (+LLM call) |
| Reranking | top-K ordering (precision@top) | query-time latency |
| Bigger K | recall on the metric | LLM context + latency |

Official Q6 is exactly this table: latency forbidden at query time ⇒ the only admissible accuracy
levers are the upfront/ingestion ones.
