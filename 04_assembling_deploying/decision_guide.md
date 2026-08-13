# Domain 4 Decision Guide — the matrices

Second-pass material. Each matrix: USE WHEN / AVOID WHEN / KEY TRADE-OFF / EXAM CLUE.
Numbers verified 2026-08 (`13_sources/research_vector_search_serving.md`) — re-verify
within two weeks of the exam.

---

## 1. THE Q6 MASTER RULE — where does each lever's cost land? [MUST KNOW]

| Lever | Cost lands... | Buys |
|---|---|---|
| Fine-tuned / better embedding model | **Upfront** (training + re-embedding corpus) — zero query-time cost | Accuracy |
| Hybrid search (BM25 + RRF) | **Query time** (extra keyword pass + fusion) | Exact-token recall (SKUs, codes) |
| Built-in reranker | **Query time** (~250 ms–1 s over ~50 overfetched docs) | ~15% relevance |
| Metadata filtering | ~Free (often *reduces* query work) | Precision — first lever to pull |
| Storage-optimized endpoint | **Latency (+~250 ms) + freshness (triggered-only) + QPS** | Scale (~1B) + cost (~7× cheaper/vector) |
| Continuous sync | **Money** (sync compute always on) | Freshness (seconds) |
| Triggered sync | **Freshness** | Money |

**Procedure:** find the scenario's forbidden currency (latency? cost? freshness?) →
eliminate every lever that spends it → spend the currencies the scenario explicitly
permits. Official Q6: latency forbidden, upfront cost permitted, 100M fits standard →
fine-tuned embeddings + standard + hybrid/reranker OFF.

---

## 2. Standard vs storage-optimized Vector Search endpoint [MUST KNOW]

|  | Standard | Storage-optimized |
|---|---|---|
| Capacity/endpoint | ~320M @768d (~160M @1536, ~80M @3072) | ~1B @768d |
| Vectors per VSU | 2M | 64M (32×; up to ~7× cheaper/vector) |
| Latency | low | +~250 ms |
| High QPS | yes | **no** |
| Sync | continuous or triggered | **triggered only** |
| Indexing | baseline | 10–20× faster |
| Filters | Python dict | SQL string |

- **USE standard WHEN:** interactive/low-latency, high QPS, near-real-time freshness
  (continuous sync), corpus under ~320M @768d.
- **USE storage-optimized WHEN:** very large corpus (100s of millions–1B), batch/periodic
  refresh acceptable, latency tolerant, cost per vector dominates; also when bulk
  indexing speed matters.
- **AVOID storage-optimized WHEN:** the words "latency-critical", "high QPS", or
  "real-time updates" appear — any one disqualifies it.
- **KEY TRADE-OFF:** 32× density & scale ↔ +250 ms, no continuous sync, no high-QPS.
- **EXAM CLUE:** a big vector count is BAIT — 100M still fits standard. Latency/QPS/
  freshness wording decides, not count, until >~320M forces storage-optimized.

## 3. Delta Sync vs Direct Vector Access index [MUST KNOW]

- **Delta Sync USE WHEN:** corpus lives in a Delta table (the default RAG case);
  you want managed sync. **AVOID WHEN:** no Delta source of truth.
- **Direct Vector Access USE WHEN:** you must write vectors/metadata programmatically via
  API, outside any Delta pipeline. **AVOID WHEN:** a Delta table exists — you'd be
  hand-rolling sync for nothing.
- **KEY TRADE-OFF:** automation ↔ write-path control (Direct = no automatic sync at all).
- **EXAM CLUE:** "data is in a Delta table" ⇒ Delta Sync, full stop. "application pushes
  vectors directly / full update control" ⇒ Direct Vector Access.

## 4. Managed vs self-managed embeddings (Delta Sync) [MUST KNOW]

- **Managed USE WHEN:** least maintenance; Databricks embeds docs at sync AND queries at
  search (`query_text=`); no skew possible. **AVOID WHEN:** you need a custom/fine-tuned
  embedding model.
- **Self-managed USE WHEN:** fine-tuned/custom embedder, or embeddings already computed
  upstream (`embedding_vector_column`, `array<float>`; query with `query_vector=`).
  **AVOID WHEN:** nothing forces it — you take on the query/doc model-consistency
  contract; cannot convert to managed later; storage-optimized requires dim % 16 == 0.
- **KEY TRADE-OFF:** zero-skew convenience ↔ model freedom.
- **EXAM CLUE:** "least operational overhead" ⇒ managed. "fine-tuned in-house embedding
  model" (Q6's accuracy lever!) ⇒ self-managed.

## 5. Continuous vs triggered sync [MUST KNOW]

- **Continuous USE WHEN:** freshness in seconds/minutes matters (news, tickets, live
  catalog). Standard endpoints only. **AVOID WHEN:** cost-sensitive with periodic data.
- **Triggered USE WHEN:** nightly/weekly refresh, batch pipelines, cost control; the only
  choice on storage-optimized. **AVOID WHEN:** "must reflect new docs immediately".
- **KEY TRADE-OFF:** freshness ↔ always-on sync compute cost.
- **EXAM CLUE:** "documents update nightly" ⇒ triggered. "new content searchable within
  seconds" ⇒ continuous ⇒ *forces standard endpoint*.

## 6. ANN vs hybrid vs reranker vs fine-tuned embeddings (quality ladder) [SHOULD KNOW]

Default escalation order: **metadata filters → hybrid → reranker → fine-tune embeddings
(last resort)** — UNLESS latency is the forbidden currency, which reverses it (fine-tuned
embeddings first; see matrix 1).

- Hybrid: fixes exact-token misses (part numbers, error codes); result cap 200; one param.
- Reranker (`databricks_reranker`): overfetch ~50 → re-score; RAG agents at ≲5 QPS where
  LLM latency dominates; NOT for <100 ms search bars (deploy a light cross-encoder on
  custom serving instead).
- **EXAM CLUE:** "misses exact SKUs/IDs" ⇒ hybrid. "top results poorly ordered, latency
  headroom exists" ⇒ reranker. "sub-100ms search-as-you-type" ⇒ neither built-in — custom
  cross-encoder or skip reranking.

## 7. Pay-per-token vs provisioned throughput vs external models [MUST KNOW]

- **Pay-per-token USE WHEN:** prototyping, dev/test, sporadic/low volume. **AVOID WHEN:**
  production SLAs, high throughput, fine-tuned weights (can't host them).
- **Provisioned throughput USE WHEN:** production, throughput/latency guarantees,
  **fine-tuned/custom models**, stricter security/compliance. **AVOID WHEN:** spiky low
  volume (pays while idle).
- **External models USE WHEN:** third-party-hosted LLM must be used, centrally governed
  (one credential home, gateway rate limits/fallbacks/traffic-split). **AVOID WHEN:** a
  hosted Databricks model meets the need.
- **KEY TRADE-OFF:** zero-setup shared capacity ↔ reserved isolation ↔ governed proxy.
- **EXAM CLUE:** "fine-tuned" or "guaranteed" ⇒ provisioned throughput. "quick start /
  experiment" ⇒ pay-per-token. "OpenAI/Anthropic through Databricks governance" ⇒
  external models.

## 8. ai_query() batch vs online serving endpoint [MUST KNOW]

- **ai_query batch USE WHEN:** offline scoring of tables — backfills, nightly jobs,
  "classify/summarize N million rows", results to Delta; least code (one SQL statement;
  platform handles parallelism/retries/scale; `failOnError=>false`). Prefer
  `databricks-`-prefixed endpoints; whole dataset in ONE query, no manual mini-batching;
  task-specific AI Functions (`ai_classify`…) when one fits.
- **Online endpoint USE WHEN:** interactive request/response, per-request auth, chatbots,
  APIs.
- **KEY TRADE-OFF:** throughput economics ↔ latency; SQL-set semantics ↔ per-request
  control.
- **EXAM CLUE:** "nightly / entire table / scheduled / historical backlog" ⇒ ai_query.
  "users chat with it" ⇒ endpoint. A Python loop over REST calls is always the wrong
  batch answer.

## 9. Persistent memory / state store [MUST KNOW]

| Need | Store |
|---|---|
| Multi-turn conversational checkpoints, transactional row read/write at chat latency (LangGraph checkpointing) | **Lakebase** (managed Postgres) |
| Per-user cross-session memory, zero infra, UC-governed | **Managed agent memory (Beta)** |
| Append-heavy history: traces, logs, feedback, eval corpora | **Delta tables** |
| Single-request scratch | in-process (nothing persistent) |

- **AVOID:** Delta for per-turn OLTP state (wrong latency class); endpoint process memory
  (lost on restart, not shared across replicas); Vector Search as a state DB (it's a
  search structure); "online tables" (superseded by Lakebase — dated distractor).
- **EXAM CLUE:** "resume conversation exactly / LangGraph checkpoint / transactional" ⇒
  Lakebase. "remember user preferences across sessions, no infrastructure" ⇒ managed
  memory. "analyze conversations weekly" ⇒ Delta.

## 10. Prompt lifecycle: Prompt Registry vs Git vs overwrite-in-place [MUST KNOW]

- **Prompt Registry (versions + aliases) USE WHEN:** promotion across envs, version
  history, instant rollback, audit/lineage, non-engineer edits, change prompts without
  redeploying. Load `prompts:/catalog.schema.name@production`.
- **Git alone AVOID BECAUSE:** no runtime binding — promotion = rebuild+redeploy;
  rollback couples prompt to app release. (Keep Git for code; the two complement.)
- **Any "overwrite" option (JSON on runner, Delta row) AVOID BECAUSE:** destroys history
  ⇒ no rollback.
- **KEY TRADE-OFF:** one more governed system ↔ decoupled prompt lifecycle.
- **EXAM CLUE:** "promote / rollback / history" ⇒ registry aliases. The word "overwrite"
  in an option ⇒ eliminate it.

## 11. UC model registry mechanics [MUST KNOW]

- `mlflow.set_registry_uri("databricks-uc")`; names `catalog.schema.model`; each
  registration = new immutable version; aliases (`@champion`) are mutable pointers;
  load `models:/catalog.schema.model@champion`.
- Register: USE CATALOG + USE SCHEMA + CREATE MODEL. Consume: EXECUTE (+ USE×2).
- Environments = separate catalogs (dev./staging./prod.), NOT stages — "transition to
  Production stage" is the legacy-workspace-registry distractor.
- **EXAM CLUE:** "deployment picks up approved version without code change" ⇒ alias.

## 12. Endpoint access & auth mechanism chooser [MUST KNOW]

| Situation | Mechanism |
|---|---|
| Human/service calls an endpoint | Endpoint ACL: CAN QUERY (callers), CAN MANAGE (operators); OAuth/SP tokens, not PATs |
| Deployed agent must reach index/LLM-endpoint/function/Genie it uses | `resources=[Databricks...]` at **log time** → automatic short-lived creds |
| Agent must access data AS the querying user (per-user UC enforcement) | `AuthPolicy(system_auth_policy, user_auth_policy)` + `ModelServingUserCredentials` inside `predict()`; token downscoped to declared api_scopes |
| App backend calls Databricks resources as itself | App's dedicated SP (auto-injected OAuth client creds); grant SP per resource |
| App must act as the signed-in user | On-behalf-of: `x-forwarded-access-token` + declared scopes + user consent |
| Model/agent needs a third-party API key | Databricks Secrets (env var from secret scope) |
| External MCP server credential | UC HTTP connection (Databricks stores/refreshes; agent never sees it) |

- **EXAM CLUE:** deployed-agent 403 on its own index ⇒ missing `resources=` at logging.
  "per-user permissions" ⇒ on-behalf-of (either flavor). Any PAT/hardcoded key option ⇒
  wrong.

## 13. MCP: managed vs external vs custom [MUST KNOW]

- **Managed USE WHEN:** capability is Vector Search retrieval, UC function execution, or
  Genie NL-to-SQL — zero setup, UC permissions. **Always first choice when it exists.**
- **External USE WHEN:** a third-party MCP server exists for the SaaS/API; credential in
  the UC HTTP connection.
- **Custom (on Databricks Apps) USE WHEN:** no managed/external server covers it
  (internal/legacy systems); streamable-HTTP transport required.
- **KEY TRADE-OFF:** leverage ↔ control ↔ permanent ownership cost.
- **EXAM CLUE:** "minimize maintenance" ⇒ managed(+external). Custom-wrapping an
  existing capability, browser automation, or caching to tables ⇒ wrong. Key placement:
  Secrets / UC connection, never code.

## 14. Choosing the interactive UI (Apps vs Slack/Teams vs external vs Playground) [MUST KNOW]

- **Databricks Apps:** custom UI + workspace governance + SSO + per-user identity +
  backend-held credentials. **Slack/Teams bot:** meet users in chat; bot backend calls
  the same endpoint. **External portal:** brand/reach; its backend uses an SP — browser
  never calls the endpoint directly. **AI Playground / endpoint UI:** quick internal
  testing. **Review App:** SME labeling, not a product UI.
- **THE LAYER RULE:** the agent always lives on **Model Serving**; the UI is a separate
  layer in front. "Deploy the agent as an App *instead of* an endpoint" (exam-era) =
  layer confusion = wrong.
- **EXAM CLUE:** "no long-lived tokens in the browser" + "per-user permissions" ⇒ App
  backend + on-behalf-of user identity (official Q8).

## 15. CI/CD gates & index update strategy [SHOULD KNOW]

- Pipeline: component tests (pure logic, stubbed retriever) → `mlflow.genai.evaluate()`
  eval gate on a curated dataset → promote by **alias repoint** (model + prompt) →
  smoke test → monitor with the SAME scorers in production.
- Index updates: routine data changes → sync (continuous/triggered). Re-chunking or
  **embedding-model change → build new index, validate, swap references, drop old** —
  never mutate in place (mixed vector spaces).
- Rollback story required for every artifact: model alias, prompt alias, index swap-back.
- **EXAM CLUE:** "changed embedding model" ⇒ full re-embed into a NEW index. "promotion
  gated on quality" ⇒ automated eval in the pipeline, not manual review alone.
