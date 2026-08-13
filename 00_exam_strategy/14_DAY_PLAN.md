# 14-Day Plan — ruthless version

Rules: ~3–4 focused hours/day. Every day ends with that chapter's active-recall block (answers hidden) + flashcard pass + log every miss in `12_final_revision/MISTAKE_LOG.md`. Weights: S3=30%, S4=22% get double time.

| Day | Focus | Materials | Output gate |
|---|---|---|---|
| 1 | Exam map · GenAI architecture · design decisions (prompt vs chain vs RAG vs agent vs Agent Brick) | `RESEARCH_REPORT.md`, `01_design_applications/`, `OFFICIAL_SAMPLE_ANALYSIS.md` Q2/Q5 | Recite the 7-way design decision boundary cold |
| 2 | Ingestion · extraction packages · document quality · chunking | `02_data_preparation/` (½), Lab 1 | Solve any vector-count arithmetic question in <60s (Q1 pattern) |
| 3 | Embeddings · retrieval fundamentals · Recall@K/Precision@K/MRR/NDCG | `02_data_preparation/` (½), `03_…/concepts.md` embeddings | Q4 pattern: smallest-sufficient-model rule internalized |
| 4 | Vector Search deep dive: std vs storage-opt, Delta Sync vs Direct, managed vs self-managed embeddings, hybrid, reranking, filters | `04_assembling_deploying/` VS sections, Labs 2–4 | Rebuild the std-vs-storage-opt matrix from memory; re-solve Q6 |
| 5 | LLM/model selection · prompt engineering · guardrails | `03_application_development/` (½) | Model-selection framework + guardrail layer map from memory |
| 6 | Agents · Agent Framework (ResponsesAgent) · Agent Bricks · Genie · multi-agent | `03_application_development/` (½), Lab 10 design | KA vs MAS vs IE vs custom decision cold; Genie-as-subagent pattern |
| 7 | MLflow pyfunc · packaging · signatures · UC registry · FM APIs | `04_assembling_deploying/` (¼), Labs 5–6 | Spot the broken pyfunc/log_model snippet in <90s |
| 8 | Serving security · Databricks Apps (app vs user identity) · batch ai_query | `04_assembling_deploying/` (¼), Q8 pattern | Auth flow diagram from memory; no-PAT reflex |
| 9 | MCP (managed/external/custom) · memory/Lakebase · CI/CD · prompt registry | `04_assembling_deploying/` (¼), Lab 9, Q7/Q9 patterns | MCP decision tree + alias-promotion story cold |
| 10 | Evaluation: mlflow.genai.evaluate · judges (GT vs no-GT) · custom scorers · SME calibration | `06_evaluation_monitoring/` (½), Labs 7–8, Q10 | List GT-requiring judges from memory |
| 11 | Monitoring: tracing · inference tables · Agent Monitoring · AI Gateway · cost | `06_evaluation_monitoring/` (½) + `05_governance/` | Eval-vs-monitoring contrasts + Gateway feature list cold |
| 12 | Cross-domain hard scenarios (A–D) + weak-area repair from mistake log | `08_exam_traps/`, hard scenarios, `07_decision_tables/` full pass | Every trap's CORRECT PRINCIPLE recitable |
| 13 | Mock 1 (diagnostic) AM → error analysis → Mock 2 PM | `10_mock_exams/` | Score both; classify every miss K/C/D/R/T/M |
| 14 | Mock 3 → repair → Mock 4; if both ≥85%: `FINAL_24_HOUR_REVISION.md` + `EXAM_DAY_STRATEGY.md`; Mock 5 morning-of or day+1 | `10_mock_exams/`, `12_final_revision/` | Sit exam only after two consecutive unseen mocks ≥85% |

**If behind schedule:** protect Days 4, 8, 9, 10 (highest-yield, newest material). Compress Days 2–3 before touching those.
**Governance (8%)** is deliberately embedded in Day 11 — four objectives, all rule-based, cheap points.
