# 11_hands_on_labs

Ten labs (30–60 min each) that turn the exam's decision rules into things you have
seen happen. They are **certification-understanding exercises, not engineering
projects** — small corpus, minimal code, every lab ends in exam-stem self-checks.

All labs live in a single file: **[HANDS_ON_LABS.md](HANDS_ON_LABS.md)**.

| # | Lab | Core exam rule it makes tangible |
|---|---|---|
| 1 | Chunk two ways, compare counts | Vector COUNT = chunking (size ↑ / overlap ↓); dimension = SIZE (official Q1) |
| 2 | Create/query a Vector Search index | Delta → CDF → Delta Sync → triggered vs continuous freshness; dict filters = standard |
| 3 | Semantic vs hybrid retrieval | Hybrid (BM25+RRF) fixes exact tokens, costs latency; one parameter |
| 4 | Add reranking | Precision lever, ~50-doc overfetch, query-time cost (Q6 lever→cost map) |
| 5 | Simple RAG chain | RAG elements, prompt augmentation, and RAG's designed failure on ID-keyed facts (Q2) |
| 6 | Log/register with MLflow to UC | signature/deps/input_example/**resources**; aliases = promote & rollback without code change |
| 7 | Inspect MLflow tracing | Trace vs span; autolog; assessments; UC-Delta storage recommendation |
| 8 | mlflow.genai.evaluate + scorers | Ground-truth judge trio vs the no-GT set; @scorer works in eval AND monitoring |
| 9 | Prompt promotion with aliases | Immutable versions + mutable aliases; overwrite kills rollback (Q7) |
| 10 | Agent with MCP/Genie/tools (design) | Managed > external > custom MCP; system auth vs OBO; Apps UI auth (Q8/Q9) |

## Prerequisites

- UC-enabled workspace with serverless compute; permission to create schemas/tables, a vector search endpoint, and to query a pay-per-token FMAPI chat model.
- `pip install databricks-vectorsearch databricks-langchain langchain "mlflow[databricks]>=3.1"`.
- A reusable ~20–50 document corpus (labs 1–8 share it).

## Cost hygiene

Delete indexes and endpoints when finished (vector search billing stops 24 h after
the last index is deleted); pay-per-token LLM usage at lab scale costs cents.

## Suggested schedule (14-day plan fit)

Labs 1–2 with the data-prep domain days · 3–5 with app-dev days · 6–9 with the
deploy + eval days · Lab 10 as capstone right before the first mock exam.
