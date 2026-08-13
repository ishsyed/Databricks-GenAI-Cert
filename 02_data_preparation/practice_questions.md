# Domain 2 — Practice Questions

Closed book. Answers are below the `---` separator, each with a one-line decision rule.

## Part 1 — Rapid fire (10)

**RF1.** Which package extracts text from scanned .png invoices?

**RF2.** A corpus produces 40M chunks; you need ~20M. Name the two chunking levers.

**RF3.** Does switching from a 1536-dim to a 384-dim embedding model reduce vector record count,
vector storage size, both, or neither?

**RF4.** Which table property must be enabled on a source Delta table before creating a Delta Sync
index on a standard endpoint?

**RF5.** Which metric: "was at least one relevant document retrieved in the top 10?"

**RF6.** Which retrieval mode does `query_type="HYBRID"` enable, and what fusion method combines
the two rankings?

**RF7.** pypdf vs pdfplumber — which one when PDF *tables* must be extracted faithfully?

**RF8.** What does the built-in `databricks_reranker` automatically do before reranking, and
roughly how many documents does it consider?

**RF9.** Name the chunking strategy that indexes small chunks but returns their enclosing section
to the LLM.

**RF10.** Which reserved column name can you NOT use in a source table for Vector Search?

## Part 2 — Scenario (5)

**SC1.** A RAG app over 25,000 exported HTML knowledge-base pages retrieves cookie banners and
footer links for most queries. The team proposes raising `num_results` from 5 to 25. Evaluate the
proposal and give the correct fix.

**SC2.** A pharma team chunks regulatory filings at 2,000 tokens for an embedding model with a
512-token context limit. Retrieval quality is inexplicably poor for content late in each chunk.
What is happening and what are the two compliant fixes?

**SC3.** An assistant for field technicians gets `device_serial` in every request. It explains
repair procedures perfectly but fails "what firmware is MY device on?". The team wants to ingest
firmware release notes into the vector index. Judge the plan; state the right architecture.

**SC4.** A retrieval eval at K=5 shows Recall@5 = 0.55. Inspecting traces: the right chunks are
almost always ranked 6–30. Generation latency (an LLM agent) dominates end-to-end time. Name the
single most effective change and why it beats (a) K=30, (b) fine-tuning embeddings.

**SC5.** A team must make 4M contracts searchable with automatic nightly updates and per-chunk
traceability to the source contract. List the operation sequence from raw .docx files to a
queryable index, naming the package, the id/metadata requirements, and the sync mode.

## Part 3 — A or B (3)

**AB1.** Chunking a wiki with reliable Markdown headings where users ask section-level questions:
**A** semantic chunking, or **B** section-aware chunking?

**AB2.** Queries containing exact SKU codes miss their documents; some latency headroom exists:
**A** enable hybrid search, or **B** fine-tune the embedding model?

**AB3.** Evaluating a search-bar retriever where exactly one document is correct per query and its
rank position drives UX: **A** Recall@10, or **B** MRR?

## Part 4 — Why is it wrong? (3)

**WW1.** "Our vector DB is at its 100M-record cap. We'll switch to a smaller embedding model with
384 dimensions to get under the limit." — why wrong?

**WW2.** "Users complain answers cite an outdated policy version. We'll fine-tune the LLM on the
current policies so it stops using old ones." — why wrong (two reasons)?

**WW3.** "Dense retrieval misses exact error codes, so we'll add the reranker — it will find the
error-code documents and move them to the top." — why wrong?

## Part 5 — Architecture scenario (1)

**ARCH1.** Design the data-preparation layer for an enterprise support assistant with these inputs
and constraints:
- Sources: (a) product manuals as digital PDFs, (b) 10 years of scanned warranty claims (.tiff),
  (c) the public help-center website (must stay current weekly), (d) an orders database
  (customers ask "where is order #X?").
- Users query by product line; retrieving another product's docs is a hard failure.
- Many queries contain exact model numbers ("TX-9920").
- The embedding model has a 512-token limit; the corpus must stay under a record budget.
- Success gate: "all evidence needed for an answer is retrieved" measured on a labeled set.

Specify: extraction per source, what does NOT go in the vector index, chunking + sizing approach,
the Delta/UC write steps, index/sync configuration, query-time retrieval features, and the
evaluation metric.

---

# Answers

## Part 1

**RF1.** pytesseract (OCR). — *Rule: pixels ⇒ OCR; parsers need encoded text.*

**RF2.** Increase chunk size; decrease overlap. — *Rule: records ≈ tokens/(size−overlap).*

**RF3.** Storage size only — count unchanged. — *Rule: COUNT = chunking; SIZE = dimension.*

**RF4.** Change Data Feed (`delta.enableChangeDataFeed = true`). — *Rule: Delta Sync tracks
changes via CDF (standard endpoints).*

**RF5.** Hit rate@10. — *Rule: "at least one" ⇒ hit rate; "all" ⇒ recall.*

**RF6.** Hybrid = dense ANN + BM25 keyword search, fused by Reciprocal Rank Fusion (RRF). —
*Rule: hybrid is one parameter; fusion is RRF.*

**RF7.** pdfplumber. — *Rule: tables/layout ⇒ pdfplumber; plain text ⇒ pypdf.*

**RF8.** Overfetches (~50 documents), then reranks them; can use text + metadata columns. —
*Rule: rerankers rescore a shortlist, never the whole index.*

**RF9.** Parent-child (small-to-big) retrieval. — *Rule: match small, read big.*

**RF10.** `_id`. — *Rule: `_id` is reserved in Vector Search source tables.*

## Part 2

**SC1.** Raising K retrieves *more* junk alongside — the boilerplate is in the index and remains
top-ranked; it also spends context and latency. Fix: strip nav/footer/banner elements during
parsing (BeautifulSoup), re-chunk, re-sync the index. — *Rule: dirty corpus ⇒ fix ingestion, not
retrieval parameters.*

**SC2.** Chunks exceed the embedding context window, so tokens past ~512 are silently truncated —
late-chunk content is never embedded, hence never searchable. Fixes: (1) token-based chunking with
size ≤ 512 of the *embedding model's tokenizer*; (2) switch to an embedding model whose context
length ≥ chunk size (only if larger chunks are genuinely needed — else the smallest sufficient
model wins). — *Rule: chunk tokens must fit the embedding window, or the tail silently vanishes.*

**SC3.** Plan fails: release-notes prose cannot answer a per-device keyed question; similarity
search cannot look up `device_serial`. Right architecture: structured lookup (device registry
table/API tool) keyed by serial for device state; keep RAG for repair *procedures*. Release notes
in the index are fine for "what changed in firmware 4.2?" questions — not for "what is MY
version?". — *Rule: an ID in the question ⇒ table/tool lookup; RAG is for unstructured knowledge.*

**SC4.** Add the built-in reranker (`databricks_reranker`): the evidence is already retrieved into
the top-30, the failure is *ordering*, which is exactly what a cross-encoder fixes (~overfetch 50,
rerank, ~15% quality lift), and its latency hides under dominant LLM latency. (a) K=30 stuffs ~6×
context into the LLM — cost, latency, lost-in-the-middle degradation. (b) Fine-tuning is a heavy
upfront project to fix a ranking problem the reranker solves immediately; docs treat it as last
resort. — *Rule: right docs retrieved but badly ranked ⇒ rerank; not retrieved at all ⇒ fix
retrieval.*

**SC5.** python-docx extraction → cleaning/filtering (dedupe versions, strip signature
boilerplate) → section/clause-aware chunking, explode to row-per-chunk → assign unique `chunk_id`
(PK; `_id` reserved) + metadata (`contract_id`, `clause_number`, `source_path`, `ingested_at`) →
write UC Delta table with CDF enabled (CREATE TABLE privilege) → create Delta Sync index
(managed embeddings: text column + embedding endpoint) → **triggered** sync scheduled nightly
(continuous buys freshness that a nightly requirement doesn't need, at standing cost). — *Rule:
extract → clean → chunk(+id+metadata) → Delta/UC(+CDF) → index → sync; match sync mode to update
frequency.*

## Part 3

**AB1.** **B** — section-aware. The author already marked topic boundaries; semantic chunking is
for structureless prose and adds ingestion cost to rediscover structure you have. — *Rule:
structure exists + queries follow it ⇒ split on structure.*

**AB2.** **A** — hybrid. BM25 catches exact rare tokens with one parameter; fine-tuning is
slow, costly, and a last resort per docs. — *Rule: exact-token misses ⇒ lexical/hybrid, not better
vectors.*

**AB3.** **B** — MRR. One relevant doc + rank position matters. Recall@10 is order-blind: rank 1
and rank 10 score identically. — *Rule: single answer + position ⇒ MRR.*

## Part 4

**WW1.** Dimension changes each vector's SIZE (bytes/storage), not the NUMBER of records — the
same chunks still produce 100M+ embeddings and the record cap is still breached. Count is a
chunking function: bigger chunks / less overlap / dedupe. — *Rule: never fix a COUNT limit with a
SIZE lever.*

**WW2.** (1) Fine-tuning encodes volatile facts into weights — stale at the next policy revision,
with a retrain per update; (2) it doesn't remove the outdated text from the *index* — retrieval
still surfaces the old version, and grounded generation will follow it. Fix the corpus: purge or
version-tag old docs and filter to current at query time. — *Rule: freshness problems are corpus
problems; fine-tuning is for style/format, never facts.*

**WW3.** A reranker only reorders documents the retriever already fetched — if dense retrieval
never retrieved the error-code doc, there is nothing to promote. The fix is retrieval-side: hybrid
search so BM25 fetches exact-token matches (then a reranker may help ordering). — *Rule:
reranking cannot rescue what retrieval never fetched.*

## Part 5

**ARCH1.**
- **Extraction:** (a) manuals → pypdf (or `ai_parse_document`); (b) scanned .tiff claims →
  pytesseract OCR, with quality heuristics to drop failed recognitions; (c) help center → scrapy
  weekly crawl + BeautifulSoup parse with nav/footer/banner stripping; (d) orders DB → **NOT
  ingested into the index** — exposed as a structured lookup/tool keyed by order id ("where is
  order #X" is a keyed fact, not unstructured knowledge).
- **Quality:** dedupe near-identical pages across sources; drop malformed OCR output; strip
  boilerplate at parse time.
- **Chunking:** section-aware where structure exists (manual headings, help-center articles) with
  a recursive size-capped pass; token-based cap ≤ 512 tokens (embedding window); modest overlap
  (~10–15%) and larger chunk sizes preferred to respect the record budget
  (records ≈ tokens/(size−overlap)).
- **Delta/UC write:** row-per-chunk with unique `chunk_id`, metadata `product_line`, `source_uri`,
  `doc_id`, `section`, `ingested_at`; UC Delta table with CDF enabled; Delta Sync index on a
  standard endpoint; **triggered** sync aligned to the weekly crawl (continuous unnecessary).
- **Query time:** **metadata filtering on `product_line`** (the hard-isolation requirement — a
  filter, not hoped-for embedding behavior); **hybrid search** for exact model numbers ("TX-9920");
  optional reranker since agent LLM latency dominates.
- **Evaluation:** labeled (query → relevant chunk ids) set; **Recall@K at the serving K** ("all
  evidence retrieved"); MLflow RetrievalSufficiency judge as the managed analog (ground truth
  required).
- *Rule: route each source by its nature (pixels→OCR, markup→parser, keyed facts→tables), enforce
  hard constraints with metadata filters, buy exact-match with hybrid, and gate on Recall@K.*
