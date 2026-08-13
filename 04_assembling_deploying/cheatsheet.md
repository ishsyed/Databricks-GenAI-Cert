# Domain 4 Cheatsheet — one page, final 24 hours

## Vector Search numbers (@768-dim, verified 2026-08)
| | STANDARD | STORAGE-OPTIMIZED |
|---|---|---|
| Max/endpoint | ~320M (160M @1536, 80M @3072) | ~1B |
| Per VSU | 2M | 64M (32×, ~7× cheaper) |
| Latency / QPS | low / high-QPS yes | +~250 ms / high-QPS NO |
| Sync | continuous OR triggered | TRIGGERED ONLY |
| Indexing | baseline | 10–20× faster |
| Filters | dict `{"price <": 200}` | SQL string `'price < 200'` |

**Q6 rule:** find the forbidden currency. Fine-tuned embeddings → upfront cost, zero at
query time. Hybrid + reranker → query-time latency. Storage-optimized → latency +
freshness + QPS. 100M is BAIT — it fits standard. Freshness-in-seconds ⇒ continuous ⇒
standard forced.

- Delta table source ⇒ Delta Sync index; API-pushed vectors ⇒ Direct Vector Access.
- Managed embeddings = least maintenance, no skew; self-managed = fine-tuned/custom model
  (you embed queries with the SAME model; storage-opt dim % 16). CDF required (standard).
- Hybrid `query_type="HYBRID"` (BM25+RRF): exact tokens/SKUs/error codes; cap 200 results.
- Reranker `databricks_reranker`: overfetch ~50, ~15% lift, <1 s; RAG agents ≲5 QPS;
  NOT <100 ms search bars. Ladder: filters → hybrid → reranker → fine-tune (unless
  latency forbidden — then invert).
- Embedding model change = re-embed ALL into a NEW index → validate → swap. Never mix.

## Serving & FMAPI
- Pay-per-token: prototype/sporadic. Provisioned throughput: production SLA, high
  throughput, **fine-tuned models**, compliance. External models: third-party LLM behind
  Databricks governance (gateway limits/fallbacks). Same request shape all three.
- Batch = `ai_query()` / AI Functions in SQL: whole table in ONE query, platform retries/
  parallelizes/scales; `failOnError => false`; prefer `databricks-` endpoints. Words
  "nightly/backfill/entire table" ⇒ ai_query; "chatbot/interactive" ⇒ endpoint.

## Auth — the credential rule (no PATs, ever)
- Endpoint callers: CAN QUERY; service principals + OAuth.
- Deployed agent → its resources: `resources=[DatabricksVectorSearchIndex(...),
  DatabricksServingEndpoint(...)]` at **LOG time** → auto short-lived creds.
  Deployed 403 ⇒ missing resources=.
- Per-user data: OBO — `AuthPolicy(SystemAuthPolicy, UserAuthPolicy(api_scopes))`;
  `ModelServingUserCredentials()` inside `predict()` (never `__init__`); token downscoped.
- Apps: dedicated SP per app (`DATABRICKS_CLIENT_ID/SECRET` auto-injected); OBO user via
  `x-forwarded-access-token` + scopes + consent. Same-for-all data ⇒ app SP; per-user ⇒ OBO.
- External keys: Databricks Secrets; external MCP creds: UC HTTP connection.

## Registries — the alias rule
- UC models: `catalog.schema.model`; immutable versions; mutable aliases;
  `models:/name@champion`. No stages (legacy distractor). CREATE MODEL to register,
  EXECUTE to use. Promotion/rollback = alias repoint, no redeploy.
- Prompts: MLflow Prompt Registry in UC; `prompts:/cat.sch.name@production`;
  `register_prompt` / `load_prompt` / `set_prompt_alias`; `{{var}}` templates.
  Git alone = no runtime binding (redeploy to change). "Overwrite" in an option = WRONG.

## pyfunc / RAG packaging
- `PythonModel`: `load_context()` once (init), `predict()` per request (pre → retrieve →
  LLM → post). Models-from-code: `python_model="agent.py"`.
- Package: flavor + embedding model + retriever + pip_requirements + input_example +
  signature (+ resources=). Missing deps ⇒ container ImportError; missing resources ⇒ 403.

## Memory
- Conversation checkpoints (LangGraph, transactional, resume) ⇒ **Lakebase** (managed
  Postgres). Per-user cross-session, zero infra ⇒ **managed agent memory (Beta,
  UC securable)**. Traces/logs/analytics ⇒ **Delta**. "Online tables" = dated distractor.

## MCP — managed-first ladder
Managed (Vector Search `/api/2.0/mcp/vector-search/...`, UC functions
`/api/2.0/mcp/functions/...`, Genie `/api/2.0/mcp/genie/{space}`) → external (UC HTTP
connection holds creds) → custom (Databricks App, streamable HTTP). Never rebuild a
managed capability; never hardcode keys.

## UI — the layer rule
Agent lives on **Model Serving**; UI is a layer in front: Databricks Apps (custom UI,
SSO, per-user), Slack/Teams bot (meet users in chat), external portal (backend SP),
Playground (quick test), Review App (SME labels). "App instead of endpoint" = layer
confusion = wrong.

## Reflexes
- Buried constraint decides: "latency critical" / "least maintenance" / "no long-lived
  tokens" / "rollback + history".
- Managed capability exists ⇒ it's the answer. Overwrite ⇒ wrong. PAT/key in
  client/code ⇒ wrong. Big vector count ⇒ check against 320M before storage-optimized.
