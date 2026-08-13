# Domain 2 Decision Guide

Format per row: USE WHEN / AVOID WHEN / KEY TRADE-OFF / EXAM CLUE. Drill until instant.

---

## D1 — Extraction package per source format [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **pypdf** | PDFs with an embedded text layer; plain text is enough | Scanned/image-only PDFs (returns empty); complex tables | Fewest lines, no layout awareness | "digital PDFs", "fewest lines of code" |
| **pdfplumber** | Text-layer PDFs where **tables/layout/coordinates** matter | Scans; simple prose PDFs (overkill) | Layout fidelity vs extra code | "extract the tables from PDFs" |
| **pytesseract** | Scanned images (.jpeg/.png), photos, image-only PDFs | Any file with real encoded text (slower, error-prone) | Only option for pixels; OCR noise downstream | "scanned", ".jpeg/.png", "pypdf returns empty strings" |
| **BeautifulSoup** | Parsing HTML/XML you already have; stripping nav/boilerplate | Fetching sites (no crawling); non-markup formats | Precise tag control; per-page code | "saved HTML files", "strip navigation" |
| **scrapy** | Crawling/fetching many web pages on a schedule | Files already local; parsing-only tasks | Acquisition framework, not an extractor | "crawl the website", "spider" |
| **python-docx** | .docx Word documents | Anything else; legacy .doc | Native Office XML access | ".docx" |
| **unstructured** | Heterogeneous corpus, many formats, one pipeline | Single known format (heavier dep, less control) | One code path vs per-format fidelity | "PDFs, HTML, Word and images in one pipeline" |
| **ai_parse_document** | Databricks-native PDF parsing, least infra | Need for non-Databricks portability | Managed convenience vs library control | "AI Function", "without managing parsing libraries" |

**Rule:** match the package to the BYTES (text container vs pixels vs remote), never to the topic.

## D2 — Quality filtering action [MUST KNOW]

| Problem | DO | DON'T (trap answers) |
|---|---|---|
| Nav/footers/cookie banners retrieved | Strip elements at parse time (bs4), re-chunk, re-index | Raise top-K; prompt "ignore the navigation" |
| Same text retrieved K times | Dedupe (hash / near-dup similarity) before indexing | Raise K; add a reranker to "diversify" |
| Empty/garbage extractions | Heuristic validation (min length, alnum ratio, langid); route scans to OCR | Index anyway and let the LLM cope |
| Stale doc versions answered | Filter out, or keep + `version` metadata and filter at query | Fine-tune the model on "current" docs |

**Rule:** retrieval quality is bounded by corpus quality — fix the index content, not the reader.

## D3 — Chunking strategy [MUST KNOW]

| Strategy | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| Fixed-size + overlap | Baseline; uniform unstructured prose | Docs with meaningful structure | Trivial, cuts mid-idea | "simplest to implement" |
| Token-based | Must guarantee chunks fit embedding context window | n/a (it's a sizing unit, combine with any) | Exact fit vs tokenizer coupling | "embedding model max tokens", "truncation" |
| Recursive | General default; wants natural boundaries + size cap | — | Good default, structure-blind past separators | "paragraph/sentence boundaries" |
| Section-aware | Headings/clauses/docstrings exist and users ask about them | Structureless prose | Coherent, citable chunks vs variable sizes | "markdown headings", "contract clauses" |
| Semantic | Structureless prose; topic-shift splitting needed | Cost-sensitive ingestion; structured docs (use structure!) | Quality vs ingestion-time embedding cost | "no headings", "topic boundaries" |
| Parent-child | Precise matching AND full surrounding context both needed | Simple corpora (bookkeeping overkill) | Best of both vs 2-level ids + bigger prompts | "chunks match well but lack context" |

**Overlap:** 10–20% insurance for boundary-straddling ideas; costs records + duplicate text.
**Size:** start 256/512/1024 (docs' starting points), tune with Recall@K at serving K.

## D4 — Vector record count vs size [MUST KNOW — the Q1 table]

| You change | Record COUNT | Record SIZE (bytes) |
|---|---|---|
| chunk size ↑ | **↓** | — (per-row text ↑ slightly) |
| overlap ↓ | **↓** | — |
| dedupe/filter corpus | **↓** | — |
| embedding dimension ↓ | **unchanged** | **↓** |

`records ≈ corpus_tokens / (chunk_size − overlap)`.
**Rule:** COUNT = chunking. SIZE = dimension. Any option that changes dimension to fix a
row/record limit is WRONG.

## D5 — Where does this knowledge live? (when RAG is the wrong answer) [MUST KNOW]

| Signal in the question | Answer |
|---|---|
| Value keyed by an ID (order, account, transaction) | Structured table / feature lookup / SQL tool — **not RAG** |
| Live state ("current inventory", "ticket status now") | Transactional system via API/tool call |
| Explanatory unstructured text (policies, manuals, wikis) | Vector retrieval (RAG) |
| Stable public/world knowledge | Base model knowledge — no retrieval needed |
| Tone / format / domain jargon, persistent behavior | Fine-tuning |
| Math, actions, side effects | Tools/functions |
| Facts that change often | NEVER fine-tuning (stale weights); RAG or lookup |

**Rule:** "specific value for a specific key" ⇒ lookup. "explain/describe/how-to" ⇒ RAG.
"speak like us" ⇒ fine-tune.

## D6 — Retrieval metric [MUST KNOW]

| Metric | USE WHEN | AVOID WHEN | EXAM CLUE |
|---|---|---|---|
| **Recall@K** | RAG default — all needed evidence must be in top-K | Ranking order is the concern | "all relevant info present", "complete context" |
| **Precision@K** | Tight context budget; noise demonstrably hurts | Completeness is the concern | "irrelevant chunks polluting the prompt" |
| **Hit rate@K** | Single-gold-answer sets; smoke tests | Multiple relevant docs per query | "at least one relevant result" |
| **MRR** | One relevant doc; its RANK matters | Many relevant docs; order-blind eval | "position of the first correct result" |
| **NDCG@K** | GRADED relevance labels; full ranking quality | Only binary labels exist | "highly/partially relevant", "ranking quality" |

MLflow tie-ins: RetrievalSufficiency (needs ground truth) ≈ recall-style sufficiency judge;
Correctness also needs ground truth; Relevance/Groundedness do not (details in domain 6).

## D7 — Advanced retrieval lever [MUST KNOW — the Q6 table]

| Lever | USE WHEN | AVOID WHEN | COST LANDS | EXAM CLUE |
|---|---|---|---|---|
| Hybrid (BM25+RRF, `query_type="HYBRID"`) | Exact terms fail: SKUs, error codes, names | Latency is the critical metric | Query time | "part numbers", "error codes" |
| Metadata filtering | Wrong version/product/region retrieved | Metadata never ingested (fix §4 first) | ~free (needs ingestion metadata) | "restrict to product X / latest version" |
| Query rewriting | Conversational follow-ups, vague/typo queries | Corpus-side failures | +1 LLM call | "works standalone, fails mid-conversation" |
| Multi-query | Compound/ambiguous questions | Simple queries, tight latency | N× retrieval | "multi-part question", "compare A and B" |
| Reranker (`databricks_reranker`) | Right docs in top-50 but not top-5; LLM latency dominates | <100 ms budgets, high QPS (use light cross-encoder on Model Serving, or skip) | Query time (overfetch ~50, <1 s, ~+15% quality) | "relevant docs buried below the cutoff" |
| Fine-tuned embedding model | Accuracy needed with ZERO query-time cost; upfront cost OK | Quick fixes exist (hybrid/filtering first — docs: fine-tune last resort) | Upfront | "latency most critical + upfront cost acceptable" |
| Increase K | Recall genuinely limited by K and context allows | Context/latency budget tight | LLM context + latency | rarely the intended answer |

**Rule:** put each lever's cost where the scenario says cost is acceptable. Latency forbidden ⇒
only upfront/ingestion levers admissible.
