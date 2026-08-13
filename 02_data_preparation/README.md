# Domain 2 — Data Preparation (14%)

~6–7 of 45 scored questions. These are the **cheapest points on the exam**: the questions are
deterministic (package-to-format matching, chunk-count arithmetic, metric definitions) and the
official samples show exactly how they are asked (Q1 chunk arithmetic, Q2 source selection,
Q3 extraction package — see `00_exam_strategy/OFFICIAL_SAMPLE_ANALYSIS.md`). Target: drop **zero**
points in this domain.

## Official objectives covered (S2, 8 bullets)

| # | Objective | Where taught |
|---|---|---|
| 2.1 | Chunking strategy for a given document structure and model constraints | `concepts.md` §3, `decision_guide.md` D3 |
| 2.2 | Filter extraneous content that degrades RAG quality | `concepts.md` §2 |
| 2.3 | Choose the appropriate Python package to extract document content | `concepts.md` §1, `decision_guide.md` D1 |
| 2.4 | Operations + sequence to write chunked text into Delta / Unity Catalog | `concepts.md` §4 |
| 2.5 | Identify needed source documents for a RAG application | `concepts.md` §5, `decision_guide.md` D5 |
| 2.6 | Tools/metrics for retrieval evaluation | `concepts.md` §6, `decision_guide.md` D6 |
| 2.7 | Advanced chunking strategies in retrieval design | `concepts.md` §3.4–3.6 |
| 2.8 | Role of re-ranking | `concepts.md` §7.5 |

## Files in this folder

- **`concepts.md`** — full teaching material (CONCEPT → INTUITION → REAL SYSTEM EXAMPLE →
  DATABRICKS IMPLEMENTATION → TRADE-OFF → EXAM SCENARIO → WHY OTHER ANSWERS ARE WRONG).
- **`decision_guide.md`** — the seven decision tables for this domain (USE WHEN / AVOID WHEN /
  KEY TRADE-OFF / EXAM CLUE).
- **`exam_scenarios.md`** — worked multi-constraint scenarios in exam voice.
- **`practice_questions.md`** — active-recall block: 10 rapid-fire + 5 scenario + 3 A-or-B +
  3 why-wrong + 1 architecture. Answers below the separator, each with a one-line decision rule.
- **`cheatsheet.md`** — one page, final-24-hours format.

## The four facts that decide most Domain 2 questions [MUST KNOW]

1. **Vector COUNT is a function of chunking only.** chunk size ↑ or overlap ↓ ⇒ fewer records.
   Embedding **dimension** changes vector **SIZE** (bytes/storage), never count. (Official Q1.)
2. **Package matches source format**: text-layer PDF → pypdf/pdfplumber · scanned image → pytesseract
   (OCR) · HTML → BeautifulSoup · crawling → scrapy · DOCX → python-docx · mixed corpus →
   unstructured · Databricks-native → `ai_parse_document`. (Official Q3.)
3. **A value keyed by an ID is NOT a RAG problem** — structured table/tool lookup. RAG = unstructured
   knowledge; fine-tuning = style/domain language, never volatile facts. (Official Q2.)
4. **Retriever recalls, reranker refines, LLM reads.** Reranking = quality at the cost of
   **query-time latency**; a fine-tuned embedding model = quality paid **upfront**. (Official Q6.)

## Study order

Read `concepts.md` once end-to-end (~60 min), then drill `decision_guide.md` until every table is
recall-perfect, then do `practice_questions.md` closed-book. Re-do misses after 24 h.
