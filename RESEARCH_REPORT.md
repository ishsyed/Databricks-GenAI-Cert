# RESEARCH_REPORT — Databricks Certified Generative AI Engineer Associate (March 2026)

Compiled 2026-08-07 from the official exam guide (Tier 1, PDF in `13_sources/`) and current Databricks/MLflow documentation (Tier 2, verified Aug 2026). Detailed per-fact findings with URLs: `13_sources/research_vector_search_serving.md`, `13_sources/research_agents_mcp_apps.md`, `13_sources/research_mlflow_eval_monitoring.md`.

## A. Exam metadata [MUST KNOW]

- 45 scored multiple-choice / multiple-select items (+ unscored pilot items), 90 minutes, $200, online proctored, no prerequisite, validity 2 years, full-exam recertification. Live version as of **2026-03-18**.
- Recommended prep: Databricks Academy "Generative AI Engineering with Databricks" (Building Retrieval Agents · Building Single-Agent Applications · GenAI Application Evaluation and Governance · GenAI Application Deployment and Monitoring).
- Domain weights (community-corroborated, not printed in the guide): Design 14% · Data Prep 14% · **App Dev 30%** · **Assembling/Deploying 22%** · Governance 8% · Eval/Monitoring 12%. Over half the exam sits in Sections 3+4.

## B. Official objectives (all 40, restated)

**S1 Design (6):** format-eliciting prompts · model-task selection for a business requirement · chain-component selection for desired I/O · business goals → pipeline inputs/outputs · define+order tools for multi-stage reasoning · when/how to use Agent Bricks (Knowledge Assistant, Multiagent Supervisor, Information Extraction).

**S2 Data Prep (8):** chunking strategy for document structure + model constraints · filter extraneous content degrading RAG quality · choose Python extraction package per source format · operations+sequence to write chunked text to Delta/UC · identify needed source documents for a RAG app · tools/metrics for retrieval evaluation · advanced chunking strategies in retrieval design · role of re-ranking.

**S3 App Dev (13):** select LangChain/similar tools · qualitatively assess responses (quality/safety) · chunking strategy from model & retrieval evaluation · augment prompts from user input (fields/terms/intents) · prompt that shifts baseline → desired output · LLM guardrails · best LLM for app attributes · embedding-model context length selection · model selection from hub metadata/model cards · best model from experiment metrics · MLflow + Agent Framework for agentic systems · evaluation vs monitoring phases · multi-agent with Genie Spaces / conversational API.

**S4 Assembling/Deploying (14):** pyfunc chain with pre/post-processing · control endpoint access to resources · code a simple chain · RAG elements (flavor, embedding model, retriever, dependencies, input examples, signature) · register model to UC via MLflow · create+query Vector Search index · serve apps on Foundation Model APIs · Mosaic AI Vector Search concepts · batch inference with ai_query() · configure vector search by embeddings count/update frequency/latency/cost · persistent datastore for memory/structured state · CI/CD (index updates, prompt promotion, component testing) · managed/external/custom MCP integration · prompt version control + lifecycle · interactive UI selection (Apps, Slack, Teams…).

**S5 Governance (4):** masking as guardrail for a performance objective · guardrails vs malicious inputs · legal/licensing requirements of data sources · alternatives for problematic source text.

**S6 Eval/Monitoring (10):** LLM size/architecture from quantitative metrics · key metrics per deployment scenario · agent evaluation with MLflow scoring+tracing · inference logging for deployed RAG · Databricks cost controls · inference tables + Agent Monitoring for live endpoints · judges requiring ground truth · AI Gateway (inference tables, usage tables, rate limiting) · custom Scorers · SME feedback incorporation.

(Count note: S4's UI objective is sometimes listed under S4 — 40 total bullets in the guide.)

## C. Objective → documentation mapping

Full URL-level mapping lives in the three `13_sources/research_*.md` files. Folder routing:

| Objective cluster | Primary docs area | Curriculum home |
|---|---|---|
| Prompts, model tasks, chains, tool ordering | Prompt engineering + AI Functions docs | `01_design_applications/` |
| Agent Bricks (KA / MAS / IE) | Agent Bricks product docs | `01_design_applications/` |
| Extraction, chunking, Delta/UC writes | RAG data-pipeline docs | `02_data_preparation/` |
| Retrieval metrics, reranking | Vector Search + eval docs | `02_data_preparation/` |
| LangChain, guardrails, model/embedding selection | databricks-langchain, AI Gateway guardrails, FMAPI model list | `03_application_development/` |
| Agent Framework, ResponsesAgent, Genie multi-agent | Agent Framework docs | `03_application_development/` |
| pyfunc, UC registry, signatures | MLflow models + UC registry docs | `04_assembling_deploying/` |
| Vector Search config (std vs storage-opt), FMAPI, ai_query | Vector Search limits + serving + AI Functions docs | `04_assembling_deploying/` |
| Memory (Lakebase), CI/CD, prompt registry, MCP, Apps | Lakebase, MLflow Prompt Registry, MCP, Apps docs | `04_assembling_deploying/` |
| Masking, licensing, malicious inputs | AI Gateway guardrails + UC column masks/ABAC | `05_governance/` |
| mlflow.genai.evaluate, judges, scorers, SME, tracing, inference tables, Agent Monitoring, AI Gateway, cost | MLflow 3 GenAI eval + monitoring + system tables docs | `06_evaluation_monitoring/` |

## D. Current technologies on the exam [MUST KNOW]

Mosaic AI Vector Search (standard + storage-optimized) · Mosaic AI Model Serving + Foundation Model APIs (pay-per-token / provisioned throughput / external models) · AI Gateway · Agent Framework (MLflow **ResponsesAgent**) · Agent Bricks (Knowledge Assistant GA, Multi-Agent Supervisor GA, Information Extraction, Custom LLM beta) · MCP (managed: Vector Search, UC functions, Genie; external via UC HTTP connections; custom on Databricks Apps) · Genie Spaces + Conversation API · Databricks Apps (app SP identity + on-behalf-of-user OAuth) · MLflow 3 (`mlflow.genai.evaluate`, judges/scorers, tracing, Prompt Registry, eval datasets, Review App) · Unity Catalog (model registry, aliases, permissions, column masks) · `ai_query()` / AI Functions · Lakebase (agent memory) · inference tables + usage/system tables + Agent/production monitoring.

## E. Changed vs older (2024-era) exam material — where old tutorials mislead [MUST KNOW]

1. **`mlflow.evaluate(model_type="databricks-agent")` → `mlflow.genai.evaluate(data, predict_fn, scorers)`**; `@metric`→`@scorer`. Old agent-evaluation tutorials are stale.
2. **ChatModel (deprecated) → ChatAgent → ResponsesAgent** as the authoring interface.
3. **Storage-optimized Vector Search endpoints** are newer: ~1B vector scale, 64M vectors/VSU (vs 2M standard), 10–20× faster indexing, but ~+250 ms latency, **triggered sync only**, SQL-string filter syntax. Standard: ~320M vectors @768d, low latency, continuous or triggered sync.
4. **Built-in reranker** (`databricks_reranker`) and hybrid search (`query_type="HYBRID"`, BM25+RRF) now documented first-class.
5. **Agent Bricks, MCP, Databricks Apps, AI Gateway, Prompt Registry, Lakebase** — entirely new topic families vs the 2024 exam.
6. **Auth**: resources declared at `log_model` time → automatic auth passthrough; on-behalf-of-user via `AuthPolicy` + `ModelServingUserCredentials`; Apps get dedicated service principals + downscoped `x-forwarded-access-token`. PAT-based patterns are the *wrong answer* everywhere.
7. **Post-exam renames (Aug 2026 docs)**: Vector Search surfacing as "AI Search", Genie One/Genie Agents rebrand. The exam uses **March 2026 names** — study those, note the renames.
8. "Online tables" for feature/memory serving → superseded by **Lakebase** (managed Postgres) + managed agent memory (beta).

## F. Most-likely-misunderstood areas (study priority ↑)

1. Standard vs storage-optimized (candidates over-index on "100M ⇒ storage-optimized"; latency wording decides — see official Q6, answer C).
2. Judges requiring ground truth: only **Correctness**, **RetrievalSufficiency** (+ ToolCallCorrectness); Relevance/Groundedness/Safety/Guidelines do not.
3. Vector COUNT (chunking) vs vector SIZE (dimension) — official Q1.
4. Evaluation (pre-deploy, curated data, gate) vs monitoring (post-deploy, live traffic, alert).
5. App identity vs user identity (on-behalf-of) in Apps.
6. Managed vs external vs custom MCP + where credentials live (Secrets / UC HTTP connections).
7. RAG vs structured lookup vs fine-tuning (official Q2 — keyed facts are NOT a RAG problem).
8. Prompt lifecycle: Git files vs MLflow versions+aliases (official Q7).
9. ai_query batch vs online serving.
10. SME disagreement → rubric+calibration, never averaging (official Q10).

## G. Sample-question pattern analysis

See `00_exam_strategy/OFFICIAL_SAMPLE_ANALYSIS.md` (all 10 solved, distractor-by-distractor, + 20 derived questions). Meta-patterns: one buried decisive constraint; distractors are real techniques mismatched to the constraint; multi-selects ask for two independent levers; "least code/maintenance" ⇒ managed capability; security options always include a client-side-credential trap.

## H. Recommended study priority

1. (30%) Section 3 — model/embedding selection, guardrails, Agent Framework, multi-agent/Genie.
2. (22%) Section 4 — Vector Search config, MCP, Apps auth, prompt lifecycle, ai_query, pyfunc/UC.
3. (12%) Section 6 — judges/scorers, eval-vs-monitoring, AI Gateway, cost.
4. (14%+14%) Sections 1–2 — Agent Bricks decisioning; chunking/extraction/retrieval metrics (high certainty questions, cheap points).
5. (8%) Section 5 — four objectives only; learn the masking/licensing/guardrail decision rules.

## I. Documentation links

Per-fact URLs in the three `13_sources/research_*.md` files; consolidated bibliography will be `13_sources/SOURCES.md`.

## J. Cautions

- Trust the March-2026 exam guide over any Aug-2026 UI/rename; where they diverge this repo teaches both, labelled.
- Numbers that changed at least once (index limits, VSU capacities, rate-limit maxima) are quoted with retrieval date; re-verify within 2 weeks of sitting the exam.
- No exam-dump content anywhere in this repo; all bank questions are original derivations from objectives + docs.
