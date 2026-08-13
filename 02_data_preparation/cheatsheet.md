# Domain 2 Cheatsheet — Data Preparation (one page)

## Extraction: match package to BYTES
text-layer PDF → **pypdf** · PDF tables/layout → **pdfplumber** · scans/.jpeg/.png → **pytesseract** (OCR)
HTML in hand → **BeautifulSoup** · fetch websites → **scrapy** · .docx → **python-docx**
mixed formats → **unstructured** · Databricks-native PDF → **`ai_parse_document`**
⚠ pypdf on a scan = empty strings (no text layer) ⇒ OCR.

## Record-count arithmetic (official Q1)
`records ≈ corpus_tokens / (chunk_size − overlap)`
- chunk size ↑ ⇒ count ↓ · overlap ↓ ⇒ count ↓ · dedupe ⇒ count ↓
- **embedding dimension ⇒ SIZE (bytes) only, COUNT unchanged** ← the eternal trap
- Chunk tokens MUST ≤ embedding context window (else silent truncation).
- Sizing starts: 256/512/1024; smallest embedding model whose context ≥ chunk size wins when
  cost/latency dominate (Q4).

## Chunking picker
No structure → recursive (baseline) or semantic (topic-shift, ingestion cost).
Headings/clauses users ask about → **section-aware** (+metadata locators).
Precise match but missing context → **parent-child** (index child, return parent).
Overlap 10–20% = boundary insurance, paid in records.

## Delta/UC write sequence
extract → clean/filter → chunk (+ unique PK `chunk_id`; `_id` reserved; + metadata: source, doc_id,
section, version) → UC Delta table + **CDF enabled** → Delta Sync index (managed or self-managed
`array<float>` embeddings) → sync: continuous (std only, $$, fresh) | triggered (scheduled; only
mode on storage-optimized). Index is derived FROM the table — never "load the index first".

## Quality filtering
Strip nav/footers/banners AT PARSE TIME · dedupe (hash/near-dup) · drop malformed/OCR-garbage ·
version-tag stale docs. Junk in index ⇒ fix ingestion, never top-K or prompts.

## Source selection (Q2 — when RAG is WRONG)
ID-keyed value (order/account/transaction) → **structured table/tool lookup**
Live state → transactional API/tool · Explanatory prose → **RAG**
Style/format/jargon → fine-tune · **Fine-tuning NEVER for volatile facts**

## Retrieval metrics
"ALL evidence in top-K" → **Recall@K** (RAG default; MLflow: RetrievalSufficiency, needs ground truth)
"top-K purity" → Precision@K · "≥1 hit" → hit rate · "rank of THE one answer" → **MRR**
"graded relevance, whole ranking" → **NDCG**

## Advanced retrieval — where the cost lands (Q6)
| Lever | Fixes | Cost |
|---|---|---|
| Fine-tuned embeddings | matching quality | **upfront** (0 query-time) |
| Metadata filter | wrong version/product/region | ~free ("biggest lever" per docs) |
| Hybrid `query_type="HYBRID"` (BM25+**RRF**) | exact SKUs/error codes | query latency; max 200 results |
| Query rewrite / multi-query | bad / compound queries | +LLM call / N× retrieval |
| Reranker `databricks_reranker` | right docs below cutoff | query latency (overfetch ~50, <1 s, ~+15%) |

**Latency-critical ⇒ only upfront/ingestion levers.** Reranker can't rescue what retrieval never
fetched. Retriever recalls → reranker reorders → LLM reads. <100 ms budget ⇒ light cross-encoder
on Model Serving, not `databricks_reranker`.

## Capacity anchors
Standard endpoint ~320M vectors @768d, low latency, continuous or triggered.
Storage-optimized ~1B, +~250 ms, triggered only, no high-QPS, SQL-string filters.
1 VSU = 2M (std) vs 64M (storage-opt) vectors @768d.

## Reflexes
"fewest lines + scans" → pytesseract · "reduce record count" → chunk↑ overlap↓ (never dims) ·
"transaction_id in hand" → lookup table · "latency most critical" → no hybrid/rerank, standard
endpoint, better embeddings · "clauses/headings" → section-aware · "match good, context missing" →
parent-child · "wrong version retrieved" → metadata filter · "all info present?" → Recall@K
