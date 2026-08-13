# SOURCES — consolidated bibliography

Every URL cited across `13_sources/research_vector_search_serving.md`,
`13_sources/research_agents_mcp_apps.md`, `13_sources/research_mlflow_eval_monitoring.md`,
and `RESEARCH_REPORT.md`, deduplicated and organized by the tier hierarchy.

**Retrieval date: 2026-08-07.** All facts were verified against these pages on that date.
**⚠️ Re-verify volatile numbers within 2 weeks of your exam date** — index/vector limits,
VSU capacities, rate-limit maxima, model lists, and pricing have each changed at least once.
Also remember the post-March-2026 renames (Vector Search → "AI Search", Genie rebrand):
the exam uses **March 2026 names**; live pages may show newer branding.

---

## Tier 1 — Official exam guide

- `13_sources/Databricks-GenAI-Engineer-Associate-Exam-Guide-Mar2026.pdf` (local copy) — the authoritative March 2026 exam guide: objectives, item counts, logistics. Supports: everything; §B of `RESEARCH_REPORT.md` restates its objectives.

## Tier 2 — Official product documentation (docs.databricks.com / mlflow.org / official mirrors)

### Vector Search & retrieval

- https://docs.databricks.com/aws/en/vector-search/vector-search — Vector Search overview: endpoints vs indexes, HNSW/L2, standard vs storage-optimized capacities, limits (4096 dims, 50 indexes/endpoint, result caps). Supports: 02, 04 (S4.6, S4.8, S4.10).
- https://docs.databricks.com/aws/en/vector-search/create-vector-search — creating endpoints and Delta Sync / Direct Vector Access indexes; CDF prerequisite; managed vs self-managed embeddings. Supports: 04 (S4.6), Lab 2.
- https://docs.databricks.com/aws/en/vector-search/query-vector-search — similarity_search API, query_type (ann/HYBRID/FULL_TEXT), filter syntax per endpoint type. Supports: 04 (S4.6), Labs 2–3.
- https://docs.databricks.com/aws/en/vector-search/vector-search-retrieval-quality — retrieval-quality levers: hybrid search, reranker (`databricks_reranker`), metadata filtering, embedding fine-tuning. Supports: 02 (S2.6–S2.8), Labs 3–4.
- https://docs.databricks.com/aws/en/vector-search/vector-search-cost-management — VSU billing, auto-scaling, consolidation guidance, standard-vs-storage-optimized cost. Supports: 04 (S4.10), 06 (S6.5).

### Model Serving & Foundation Model APIs

- https://docs.databricks.com/aws/en/machine-learning/model-serving/ — Mosaic AI Model Serving overview (endpoint types, custom models). Supports: 04 (S4.1, S4.7).
- https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/ — FMAPI: pay-per-token vs provisioned throughput vs external models. Supports: 04 (S4.7), 03 (S3.7).
- https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/supported-models — current hosted foundation model list. Supports: 03 (S3.7, S3.9). Volatile — re-verify.
- https://docs.databricks.com/aws/en/machine-learning/model-serving/route-optimization — route-optimized endpoints: creation-time only, OAuth-only (no PATs), QPS/latency gains. Supports: 04 (S4.2, S4.7).
- https://docs.databricks.com/aws/en/machine-learning/model-serving/inference-tables — legacy inference tables for custom endpoints. Supports: 06 (S6.4, S6.6).
- https://docs.databricks.com/aws/en/machine-learning/model-inference/ — model inference overview. Supports: 04.
- https://docs.databricks.com/aws/en/machine-learning/manage-model-lifecycle/ — UC model registry: three-level names, versions, aliases (no stages). Supports: 04 (S4.5), Lab 6.

### AI Gateway

- https://docs.databricks.com/aws/en/ai-gateway/ — AI Gateway overview: guardrails, PII detection, rate limits, usage tracking, fallbacks, traffic splitting. Supports: 03 (S3.6), 05 (S5.1–S5.2), 06 (S6.8).
- https://docs.databricks.com/aws/en/ai-gateway/configure-ai-gateway-endpoints — configuring gateway features per endpoint; guardrail modes and limits. Supports: 05, 06 (S6.8).
- https://docs.databricks.com/aws/en/ai-gateway/inference-tables-serving-endpoints — gateway-path inference tables (UC Delta, ~1 h latency, payload caps). Supports: 06 (S6.4, S6.6).

### ai_query / AI Functions

- https://docs.databricks.com/aws/en/large-language-models/ai-functions — task-specific AI Functions (ai_classify, ai_translate, ai_parse_document…). Supports: 01 (S1.2), 04 (S4.9).
- https://docs.databricks.com/aws/en/large-language-models/ai-query — ai_query() reference and usage patterns. Supports: 04 (S4.9).
- https://docs.databricks.com/aws/en/large-language-models/ai-query-batch-inference — batch LLM inference with ai_query (failOnError, scaling). Supports: 04 (S4.9). (GCP variant also cited: https://docs.databricks.com/gcp/en/large-language-models/ai-query-batch-inference)
- https://docs.databricks.com/aws/en/sql/language-manual/functions/ai_query — SQL language-manual entry for ai_query. Supports: 04 (S4.9).

### Agent Framework, Agent Bricks, Genie, MCP, Apps

- https://docs.databricks.com/aws/en/generative-ai/agent-framework/author-agent — authoring agents with ResponsesAgent (predict/predict_stream). Supports: 03 (S3.11).
- https://docs.databricks.com/aws/en/generative-ai/agent-framework/log-agent — logging agents (models-from-code, resources declaration). Supports: 04 (S4.2, S4.4). (Azure mirror: https://learn.microsoft.com/en-us/azure/databricks/generative-ai/agent-framework/log-agent)
- https://docs.databricks.com/aws/en/generative-ai/agent-framework/deploy-agent — agents.deploy(): endpoint + Review App + tracing + inference tables. Supports: 04, 06.
- https://docs.databricks.com/aws/en/generative-ai/agent-framework/create-custom-tool — defining agent tools (UC functions, code tools). Supports: 01 (S1.5).
- https://docs.databricks.com/aws/en/generative-ai/agent-framework/multi-agent-genie — multi-agent systems with GenieAgent. Supports: 03 (S3.13).
- https://docs.databricks.com/aws/en/generative-ai/agent-framework/stateful-agents — stateful agents / conversation memory (Lakebase, checkpointing). Supports: 04 (S4.11).
- https://docs.databricks.com/aws/en/generative-ai/agent-framework/debug-agent — debugging deployed agents. Supports: 04.
- https://docs.databricks.com/gcp/en/generative-ai/agent-framework/agent-authentication-model-serving — agent auth: system auth via declared resources vs on-behalf-of-user. Supports: 04 (S4.2). (Azure mirror: https://learn.microsoft.com/en-us/azure/databricks/generative-ai/agent-framework/authenticate-on-behalf-of-user)
- https://docs.databricks.com/gcp/en/generative-ai/agent-framework/agent-legacy-schema — legacy ChatModel/ChatAgent schemas (deprecated interfaces). Supports: 03 (S3.11), stale-API kill list.
- https://docs.databricks.com/aws/en/agents/agent-framework/migrate-agent-to-apps — post-exam agents-on-Apps deployment path (know it exists; exam uses agents.deploy). Supports: 04 caution notes.
- https://developers.databricks.com/docs/agents/overview — agent development overview on the developer portal. Supports: 03 (S3.11).
- https://docs.databricks.com/aws/en/generative-ai/agent-bricks/ — Agent Bricks overview (KA, MAS, IE, Custom LLM). Supports: 01 (S1.6).
- https://docs.databricks.com/aws/en/generative-ai/agent-bricks/knowledge-assistant — Knowledge Assistant capability + configuration. Supports: 01 (S1.6).
- https://docs.databricks.com/aws/en/agents/agent-bricks/multi-agent-supervisor — Multi-Agent Supervisor (subagent limits, permissions). Supports: 01 (S1.6), 03 (S3.13).
- https://docs.databricks.com/aws/en/agents/agent-bricks/info-extraction — Information Extraction brick (docs → structured rows). Supports: 01 (S1.6).
- https://docs.databricks.com/aws/en/generative-ai/agent-bricks/custom-llm — Custom LLM brick (beta; auto-optimization input counts). Supports: 01 (S1.6).
- https://docs.databricks.com/aws/en/genie/ — Genie spaces: curated tables, instructions, trusted assets. Supports: 03 (S3.13).
- https://docs.databricks.com/aws/en/genie/conversation-api — Genie Conversation API (start/poll/fetch pattern). Supports: 03 (S3.13).
- https://docs.databricks.com/aws/en/generative-ai/mcp/ — MCP on Databricks overview: managed vs external vs custom. Supports: 04 (S4.13).
- https://docs.databricks.com/aws/en/generative-ai/mcp/managed-mcp — managed MCP servers (Vector Search, UC functions, Genie). Supports: 04 (S4.13).
- https://docs.databricks.com/aws/en/generative-ai/mcp/external-mcp — external MCP via UC HTTP connections (credential storage). Supports: 04 (S4.13).
- https://docs.databricks.com/aws/en/generative-ai/mcp/custom-mcp — custom MCP servers hosted on Databricks Apps. Supports: 04 (S4.13).
- https://learn.microsoft.com/en-us/azure/databricks/agents/mcp/use-mcp-in-agents — using MCP servers from agent code. Supports: 04 (S4.13).
- https://api-docs.databricks.com/python/databricks-ai-bridge/latest/databricks_mcp.html — databricks-ai-bridge MCP client API reference. Supports: 04 (S4.13).
- https://docs.databricks.com/aws/en/dev-tools/databricks-apps/ — Databricks Apps overview (hosting, frameworks). Supports: 04 (S4.15).
- https://docs.databricks.com/aws/en/dev-tools/databricks-apps/auth — Apps auth: per-app service principal, OAuth env vars, x-forwarded-access-token (OBO). Supports: 04 (S4.2, S4.15).
- https://docs.databricks.com/aws/en/dev-tools/auth — Databricks authentication methods overview (OAuth, PATs). Supports: 04 (S4.2).

### Memory & state

- https://docs.databricks.com/aws/en/oltp/projects/use-cases — Lakebase (managed Postgres) use cases incl. agent state. Supports: 04 (S4.11).
- https://docs.databricks.com/aws/en/agents/agent-memory/managed-memory — managed agent memory (beta): UC-securable memory stores, scopes. Supports: 04 (S4.11).

### MLflow 3 evaluation, tracing, prompts

- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/evaluate-app — mlflow.genai.evaluate() usage (data, predict_fn, scorers). Supports: 06 (S6.3), Lab 8.
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/predefined-judge-scorers — built-in judges catalog + ground-truth requirements. Supports: 06 (S6.7).
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/concepts/judges/ — judge concepts (how LLM judges assess traces). Supports: 06 (S6.7), 03 (S3.2).
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/concepts/judges/is_correct — Correctness judge: requires expectations/expected_facts. Supports: 06 (S6.7).
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/custom-scorers — writing @scorer functions (return types, Feedback). Supports: 06 (S6.9).
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/custom-scorer-reference — custom scorer API reference. Supports: 06 (S6.9).
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/run-scorer-in-prod — registering/starting scorers on live traffic (ScorerSamplingConfig, 20-scorer cap). Supports: 06 (S6.6), 03 (S3.12).
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/production-monitoring — production monitoring architecture over traces. Supports: 06 (S6.6).
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/build-eval-dataset — building evaluation datasets (UC-backed, expectations). Supports: 06 (S6.10).
- https://docs.databricks.com/aws/en/mlflow3/genai/agent-eval-migration — migrating from mlflow.evaluate(model_type="databricks-agent"). Supports: stale-API kill list (06).
- https://docs.databricks.com/aws/en/mlflow3/genai/agent-eval-migration-reference — old→new API mapping reference (@metric→@scorer). Supports: stale-API kill list (06).
- https://docs.databricks.com/aws/en/mlflow3/genai/tracing/ — MLflow Tracing overview (traces, spans, autolog). Supports: 06 (S6.3), Lab 7.
- https://docs.databricks.com/aws/en/mlflow3/genai/tracing/integrations/ — tracing autolog integrations (LangChain, OpenAI…). Supports: 06 (S6.3).
- https://docs.databricks.com/aws/en/mlflow3/genai/tracing/prod-tracing — production tracing for deployed agents. Supports: 06 (S6.4). (GCP variant also cited: https://docs.databricks.com/gcp/en/mlflow3/genai/tracing/prod-tracing)
- https://docs.databricks.com/aws/en/mlflow3/genai/human-feedback/ — human feedback: Review App, assessments on traces. Supports: 06 (S6.10), 03 (S3.2).
- https://docs.databricks.com/aws/en/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces — SME labeling sessions over existing traces. Supports: 06 (S6.10).
- https://docs.databricks.com/aws/en/mlflow3/genai/prompt-version-mgmt/prompt-registry/ — MLflow Prompt Registry: versions, aliases, UC storage. Supports: 04 (S4.14), Lab 9.
- https://docs.databricks.com/aws/en/mlflow3/genai/prompt-version-mgmt/prompt-registry/use-prompts-in-deployed-apps — loading prompts by alias in deployed apps. Supports: 04 (S4.14).
- https://mlflow.org/docs/latest/python_api/mlflow.genai.html — mlflow.genai Python API reference (evaluate, prompts, scorers). Supports: 06.

### Governance & cost

- https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/ — UC row filters and column masks. Supports: 05 (S5.1).
- https://docs.databricks.com/aws/en/data-governance/unity-catalog/abac/common-patterns — ABAC policies + governed tags patterns. Supports: 05 (S5.1).
- https://docs.databricks.com/aws/en/admin/usage/ — account usage/billing overview. Supports: 06 (S6.5).
- https://docs.databricks.com/aws/en/admin/usage/system-tables — system tables reference (billing, serving). Supports: 06 (S6.5, S6.8).
- https://docs.databricks.com/aws/en/admin/system-tables/model-serving-cost — attributing model-serving cost (endpoint_usage). Supports: 06 (S6.5).

## Tier 3 — Databricks Academy

No public URLs cited (Academy content sits behind login). The exam guide's recommended
curriculum — "Generative AI Engineering with Databricks": *Building Retrieval Agents* ·
*Building Single-Agent Applications* · *GenAI Application Evaluation and Governance* ·
*GenAI Application Deployment and Monitoring* — is mirrored by this repo's folders 01–06.

## Tier 4 — Official Databricks blogs

- https://www.databricks.com/blog/announcing-storage-optimized-endpoints-vector-search — storage-optimized endpoint launch: 64M vectors/VSU, ~1B scale, latency/sync trade-offs, auto scale-down. Supports: 04 (S4.8, S4.10). Numbers volatile — re-verify.
- https://www.databricks.com/blog/announcing-hybrid-search-general-availability-mosaic-ai-vector-search — hybrid search GA (BM25 + RRF). Supports: 02 (S2.6), 04.
- https://www.databricks.com/blog/reranking-mosaic-ai-vector-search-faster-smarter-retrieval-rag-agents — built-in reranker: overfetch ~50, latency envelope, when to self-serve a cross-encoder. Supports: 02 (S2.8).
- https://www.databricks.com/blog/agent-bricks-governed-enterprise-agent-platform — Agent Bricks platform positioning and governance. Supports: 01 (S1.6).
- https://www.databricks.com/blog/agent-bricks-supervisor-agent-now-ga-orchestrate-enterprise-agents — Multi-Agent Supervisor GA announcement. Supports: 01 (S1.6), 03 (S3.13).
- https://www.databricks.com/blog/introducing-simple-fast-and-scalable-batch-llm-inference-mosaic-ai-model-serving — batch LLM inference with ai_query positioning. Supports: 04 (S4.9).

## Tier 5 — Community / secondary

- https://medium.com/@AI-on-Databricks/build-a-cybersecurity-ai-agent-with-postgres-lakebase-on-databricks-03f206a83edb — worked example of Lakebase as agent state store (directional only; not doc-verified). Supports: 04 (S4.11).

---

*Excluded from this bibliography: `https://<workspace-url>/...` and `https://<app-url>/...`
placeholder URL templates appearing in code snippets — they are patterns, not sources.*
