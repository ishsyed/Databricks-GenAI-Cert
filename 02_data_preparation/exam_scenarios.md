# Domain 2 — Worked Exam Scenarios

Each scenario in exam voice. Method (from `OFFICIAL_SAMPLE_ANALYSIS.md`): find the ONE buried
decisive constraint first; it eliminates 2–3 options instantly. Distractors are real techniques
mismatched to the constraint.

---

## S1 — Record count over the limit (Q1 family) [MUST KNOW]

**Scenario.** A team indexes a 2M-document corpus with 200-token chunks and 50% overlap. Their
vector search deployment is hitting its record capacity. Latency and answer quality are currently
acceptable. Which TWO changes reduce the number of vector records? (multi-select)

A. Reduce chunk size to 100 tokens  B. Increase chunk size to 500 tokens
C. Reduce overlap to 10%  D. Switch to a 384-dimension embedding model  E. Enable hybrid search

**Decisive constraint:** "number of vector records" — COUNT, not bytes, not quality.

**Answer: B + C.** records ≈ tokens / (chunk_size − overlap). 200-token chunks at 50% overlap =
stride 100 → the corpus is embedded ~2×. 500 tokens at 10% overlap = stride 450 → ~4.5× fewer
records.

**Why the others are wrong.** A *increases* count (smaller stride). D changes vector SIZE —
storage per record — count identical (the trap answer, present in nearly every version of this
question). E doesn't touch the index contents at all.

**Reusable rule:** count = chunking (size ↑, overlap ↓ ⇒ count ↓); dimension = size only.

---

## S2 — The scanned-invoice pipeline (Q3 family) [MUST KNOW]

**Scenario.** A finance RAG must ingest 40,000 vendor invoices. A prototype using pypdf returns
empty strings for ~90% of files. Inspection shows those PDFs are page-image scans. What is the
correct extraction approach?

**Decisive constraint:** "page-image scans" + "pypdf returns empty" — there is no text layer.

**Answer:** OCR — pytesseract (or an OCR-capable pipeline such as `unstructured`'s OCR path /
`ai_parse_document`). pypdf can only pull *embedded* text; scans carry pixels.

**Why the others are wrong.** pdfplumber: same limitation — needs a text layer. BeautifulSoup:
parses markup, not PDFs or pixels. scrapy: fetches web pages; the files are local. "Increase
pypdf's extraction settings": no setting creates text that isn't there.

**Reusable rule:** empty extraction from PDFs ⇒ suspect scans ⇒ OCR path.

---

## S3 — Boilerplate flooding the top-K [MUST KNOW]

**Scenario.** A knowledge assistant built over 12,000 exported product pages keeps producing
answers like "You can find more in our Help Center". Traces show 3–4 of every 5 retrieved chunks
are navigation menus, footers, or cookie notices. Least-effort durable fix?

A. Increase `num_results` from 5 to 20 so real content is also retrieved
B. Add a system-prompt instruction to ignore navigation text
C. Strip nav/footer/banner elements during HTML parsing, re-chunk and re-sync the index
D. Fine-tune the LLM to recognize boilerplate

**Decisive constraint:** the junk is IN the index; retrieval is working "correctly" on a dirty corpus.

**Answer: C.** Remove the noise at the source (BeautifulSoup tag/CSS stripping), rebuild chunks,
let the Delta Sync index pick up the cleaned table.

**Why the others are wrong.** A retrieves more junk too, and spends context/latency. B is
unreliable and the junk still displaces real evidence within top-K. D is maximal cost for a data
cleaning problem — and retrieval still surfaces junk.

**Reusable rule:** garbage in the index is fixed in the ingestion pipeline, never in the prompt.

---

## S4 — Contract clauses and chunk boundaries [MUST KNOW]

**Scenario.** Legal RAG over 3,000 contracts. Users ask clause-specific questions ("what does the
indemnification clause say in MSA-2214?"). Fixed 512-token chunking gives mediocre retrieval;
inspection shows chunks that end mid-clause and weld two clauses together. Documents have reliable
numbered headings. Best chunking change?

**Decisive constraint:** reliable structure exists AND user questions align with that structure.

**Answer:** Section-aware chunking — one clause per chunk, with `contract_id` and `clause_number`
metadata (enabling metadata filtering by contract, and precise citations). Cap oversized clauses
with a recursive second pass.

**Why the others are wrong.** *Bigger fixed chunks*: still boundary-blind, dilutes embeddings.
*More overlap*: papers over boundaries at the cost of record count — structure is available, use it.
*Semantic chunking*: for structureless prose; here the author already marked the boundaries.
*Parent-child*: solves "match small, need big context", not "boundaries cut clauses".

**Reusable rule:** when structure exists and queries follow it, split on structure first, size second.

---

## S5 — Precise hits, missing context [SHOULD KNOW]

**Scenario.** A troubleshooting RAG uses 128-token chunks. Retrieval eval shows excellent
matching (the right passage is almost always ranked #1), but answers are wrong because the
retrieved snippet lacks surrounding steps ("proceed as in the previous step…"). Context budget
allows larger passages. Best fix?

**Answer:** Parent-child retrieval — keep indexing/searching the 128-token child chunks (that's
what makes matching precise) but return the parent section to the LLM. On Databricks: store parent
text/`parent_doc_summary` columns on the chunk row and request them via `columns` in
`similarity_search`.

**Why the others are wrong.** *Just enlarge chunks to 1024*: fixes context but degrades the
matching that currently works (diluted embeddings) — you trade the solved problem for a new one.
*Increase K*: neighbors-by-similarity aren't the *enclosing* context. *Reranker*: ordering is
already perfect; ordering isn't the failure.

**Reusable rule:** match small, read big — parent-child decouples the retrieval unit from the
context unit.

---

## S6 — The Delta/UC operation sequence [MUST KNOW]

**Scenario.** Order the steps to make a folder of product-manual PDFs searchable via a Delta Sync
index on a standard endpoint, with automatic incremental updates.

**Answer (canonical sequence):**
1. Extract text (pypdf / ai_parse_document) → raw Delta table.
2. Clean/filter boilerplate + failed extractions → cleaned table.
3. Chunk (explode to row-per-chunk), assign unique `chunk_id` (PK; `_id` is reserved), attach
   metadata (source path, doc id, section, timestamps).
4. Write to a UC Delta table with **Change Data Feed enabled** (required for Delta Sync on
   standard endpoints; needs CREATE TABLE on the schema).
5. Create the Delta Sync index on a Vector Search endpoint (managed embeddings: text column +
   embedding endpoint; or self-managed `array<float>` column).
6. Choose sync mode — continuous for near-real-time, triggered for scheduled.

**Common wrong orderings:** creating the index before the table (Delta Sync derives FROM a table);
embedding before chunking; skipping CDF (sync can't track changes); skipping ids/metadata (no
upserts, no citations, no filtering later).

**Reusable rule:** extract → clean → chunk(+id+metadata) → Delta/UC(+CDF) → index → sync.

---

## S7 — "When will MY order arrive?" (Q2 family) [MUST KNOW]

**Scenario.** An e-commerce assistant receives `customer_id` and `order_id` with every session. It
answers product and policy questions well but fails delivery-date questions. The team proposes
adding the carrier's shipping-policy handbook to the vector index. Why will this fail, and what is
right?

**Answer.** The handbook contains *policy prose*; the question needs *this order's* ETA — a value
keyed by `order_id`. Semantic similarity cannot perform a keyed lookup. Right fix: a structured
lookup (Delta/feature table or API tool) keyed by order_id returning shipment status + ETA.

**Why the other options are wrong.** *Fine-tune on delivery data*: volatile per-order facts baked
into weights — stale the moment a truck is late. *Prompt heuristic ("assume 5–7 days")*: fabricated
data. *More policy docs*: more of the same category error.

**Reusable rule:** an ID in the question ⇒ the answer lives in a table, not an index.

---

## S8 — Choosing the evaluation metric [MUST KNOW]

**Scenario.** Three teams evaluate retrievers:
(a) RAG team: "every fact needed for the answer must be somewhere in the K=5 we pass the LLM."
(b) Search-bar team: "the ONE right doc should be as close to rank 1 as possible."
(c) Discovery team: has graded labels (highly/partially/not relevant), cares about the whole
top-20 ordering. Which metric for each?

**Answer:** (a) **Recall@5** (MLflow analog: RetrievalSufficiency judge — needs ground truth).
(b) **MRR**. (c) **NDCG@20**.

**Why others are wrong per team.** (a) Precision@K can be perfect while missing evidence; MRR
sees only the first hit. (b) Recall@K is order-blind past inclusion. (c) Recall/MRR can't use
graded labels; hit rate wastes them entirely.

**Reusable rule:** completeness→Recall · first-hit rank→MRR · graded full ranking→NDCG ·
purity→Precision · smoke test→hit rate.

---

## S9 — Accuracy without latency (Q6 family) [MUST KNOW — hardest pattern]

**Scenario.** Product search, 60 QPS, "latency is the most critical metric", team happy to invest
engineering time upfront to improve accuracy *as long as query latency does not increase*. Corpus
80M items. Which combination?

A. Storage-optimized endpoint + hybrid + reranker
B. Standard endpoint + hybrid + reranker
C. Standard endpoint, fine-tuned domain embedding model, hybrid OFF, reranker OFF
D. Storage-optimized endpoint, fine-tuned embeddings, reranker ON

**Answer: C.** Map every accuracy lever to where its cost lands: fine-tuned embeddings — upfront,
zero query-time; hybrid and reranking — query-time latency; storage-optimized — ~+250 ms latency,
no high-QPS mode, for scale/cost you don't need (80M < ~320M standard capacity).

**Why the others are wrong.** A/B spend the forbidden resource (query latency) on hybrid+rerank;
A/D pick the higher-latency endpoint type against an explicit latency constraint.

**Reusable rule:** latency-critical ⇒ accuracy must be bought upfront (embeddings, chunking,
metadata), never per-query (hybrid, rerank, multi-query, big K).

---

## S10 — Exact identifiers failing [MUST KNOW]

**Scenario.** Internal support RAG: paraphrased questions retrieve well, but queries containing
error codes ("E-4417") or part numbers miss the exact doc. Moderate latency headroom exists.
Cheapest effective fix?

**Answer:** Enable hybrid search — `query_type="HYBRID"` (BM25 catches exact rare tokens, RRF
fuses with dense results). One parameter; note hybrid caps num_results at 200.

**Why the others are wrong.** *Fine-tune embeddings*: slow/expensive; identifiers are BM25's home
turf, and docs advise fine-tuning as last resort. *Reranker*: can only reorder what dense
retrieval already fetched — if the exact-match doc wasn't retrieved, there's nothing to promote.
*Bigger K*: dense similarity still ranks the identifier doc arbitrarily low.

**Reusable rule:** exact-token failures ⇒ lexical/hybrid, not better vectors; reranking cannot
rescue what retrieval never fetched.
