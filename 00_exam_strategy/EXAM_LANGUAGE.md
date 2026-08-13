# EXAM LANGUAGE — phrase decoder

The exam communicates the intended answer through stock phrases. Each entry below
decodes a phrase into its architectural implication, the options it eliminates, and
the trap planted next to it. Phrases marked ★ appear verbatim (or nearly) in the 10
official samples.

Format: **PHRASE** → what it implies → what it kills.

---

## Cost / effort / operations

**"Least operational overhead" / "minimize maintenance" ★ (Q9)**
→ The managed Databricks capability: managed MCP server over a custom wrapper, Agent Bricks over custom agent code, Delta Sync over Direct Vector Access, managed embeddings over self-managed, Gateway config over app code, serverless `ai_query` over provisioned pipelines.
→ Kills: "build/host/wrap your own X", browser automation, anything you'd have to patch and babysit.

**"Minimal code" / "least amount of lines of code" ★ (Q3)**
→ The built-in one-call/one-parameter path: pytesseract for OCR, `query_type="HYBRID"`, the `reranker` argument, AI Functions in SQL, Agent Bricks UI.
→ Kills: hand-rolled frameworks, multi-component custom pipelines that "also work".

**"Most cost-effective"**
→ Smallest model that passes eval · pay-per-token for sporadic loads, provisioned throughput for steady-high · storage-optimized for huge low-QPS indexes · triggered sync · serverless batch (`ai_query`) · consolidated indexes (≤50/endpoint) · judge `sample_rate` down.
→ Kills: frontier model "to be safe", continuous sync for nightly data, one endpoint per index, sample_rate 1.0 on expensive judges.

**"Upfront development cost is acceptable" ★ (Q6)**
→ Levers whose cost lands BEFORE serving: fine-tune a custom embedding model, invest in curation/labeling. The scenario is telling you where it will pay — spend there, not at query time.
→ Kills: query-time spenders (hybrid, reranking) when latency is also constrained.

## Performance / scale

**"Lowest latency" / "latency is their most critical metric" ★ (Q6)**
→ Standard vector search endpoint (never storage-optimized: +~250 ms) · hybrid + reranker OFF · smallest adequate model · provisioned throughput / route optimization on serving · accuracy only via upfront-cost levers.
→ Kills: storage-optimized, reranking, hybrid, oversized models — every per-query spender.

**"High QPS"**
→ Standard endpoint (storage-optimized has no high-QPS mode) · provisioned throughput (pay-per-token shared tier ≈2 QPS) · route optimization for custom endpoints · SP OAuth (up to ~100 ms faster than PATs on vector search).
→ Kills: pay-per-token at production QPS, storage-optimized, PAT auth.

**"Large corpus" / "hundreds of millions / ~1B vectors"**
→ Do the arithmetic BEFORE choosing: ≤~320M @768d still fits STANDARD. Genuinely ~1B, latency-tolerant, cost-driven → storage-optimized (64M/VSU, triggered-only). Also: reduce count via chunking before scaling the endpoint.
→ Kills: reflexively picking storage-optimized because the number sounds big — the official Q6 trap.

**"Quality more important than latency"**
→ Spend the query-time budget: larger model, hybrid ON, reranking ON, richer retrieval context, more results reranked.
→ Kills: penny-pinching options that under-serve the stated quality bar.

**"Latency more important than quality"**
→ Inverse: smallest adequate model, no rerank, no hybrid, standard endpoint, trimmed context.
→ Kills: every "and also add a reranker" option.

## Data freshness / workload shape

**"Frequently updated" / "changes every few seconds"**
→ Continuous sync ⇒ standard endpoint; or a structured lookup read at query time. Volatile facts NEVER go into fine-tuning or static prompts.
→ Kills: storage-optimized (triggered-only), fine-tuning, hardcoded prompt facts.

**"Updated nightly / weekly" ★ (Q6-variant framing)**
→ Triggered sync (scheduled job step) — storage-optimized becomes viable; continuous sync is wasted cost.
→ Kills: continuous sync "for freshness" the data doesn't have.

**"Batch workload" / "score the entire table" / "5M rows nightly"**
→ `ai_query` / task-specific AI Functions in SQL, whole table in ONE query, serverless, `failOnError=false`, prefer `databricks-*` hosted endpoints.
→ Kills: real-time endpoint call loops, manual mini-batching, standing provisioned capacity for a nightly job.

**"One bad row must not fail the job"**
→ `failOnError => false` (per-row response + errorMessage struct).
→ Kills: default-config `ai_query`, try/except loops around per-row REST calls.

## Security / identity

**"User permissions must be preserved" / "respect per-user access" ★ (Q8)**
→ On-behalf-of-user identity end to end: agents — `AuthPolicy` + `ModelServingUserCredentials` (inside `predict`); Apps — `x-forwarded-access-token` + declared scopes + consent; managed MCP/Genie OBO. UC enforces per-identity.
→ Kills: app/SP identity alone (over-exposes), shared credentials, "the endpoint checks auth" hand-waving.

**"Per-user authentication" / "corporate identity login / SSO"**
→ Databricks App fronted by SSO/OAuth; backend holds all credentials; user identity flows via OBO.
→ Kills: custom login forms, shared tokens, anonymous public endpoints.

**"Without exposing long-lived tokens / credentials" ★ (Q8)**
→ Browser/client never holds a credential. UI → authenticated backend → endpoint; short-lived OAuth throughout (auto-injected app SP creds, forwarded downscoped user tokens, log_model `resources` passthrough).
→ Kills instantly: PAT in JavaScript, API key embedded in the client or a "public endpoint", keys in env-hardcoded agent code. Every security question plants exactly one of these.

**"Where should the API key be stored" ★ (Q9)**
→ Databricks Secrets (exam-sample phrasing) / UC HTTP connection for external MCP (current docs) — rotatable, access-controlled, out of code/repo/logs.
→ Kills: hardcoded, env-var-in-code, checked into Git, client-side.

**"Governed / audited / access-controlled"**
→ The Unity Catalog-backed option: models, prompts, eval datasets, traces (UC Delta/OTel), memory stores — ACLs + lineage + audit.
→ Kills: workspace-local, file-based, or external stores with no ACL story.

## Lifecycle / release engineering

**"Rollback required" / "version history" / "promote across environments" ★ (Q7)**
→ Immutable versions + mutable aliases: MLflow Prompt Registry for prompts (`prompts:/cat.sch.name@production`), UC registry for models (`models:/cat.sch.model@Champion`). Promotion/rollback = repoint alias; apps load by alias so no redeploy.
→ Kills: ANY option containing "overwrite" (no history = no rollback), Git-only flows (no runtime indirection — redeploy required), CI-runner file copies.

**"Without code changes / without redeploying"**
→ Alias indirection (prompts/models) — or, for behavior toggles, endpoint-level Gateway config.
→ Kills: rebuild-and-redeploy pipelines, hardcoded versions.

**"Production ready"**
→ The full checklist option: UC-registered + signature/deps/input example + `resources` declared + SP OAuth/provisioned throughput + Gateway (guardrails, limits, inference tables) + eval gate + monitoring.
→ Kills: notebook-served models, PATs, unversioned prompts, "works locally".

**"CI/CD for the RAG app"**
→ Component tests + `mlflow.genai.evaluate()` as the merge/promotion gate + triggered index sync in a job step + alias-based promotion.
→ Kills: manual promotion, eyeballing outputs, prod-only testing.

## Evaluation / feedback

**"Ground truth unavailable" / "no labeled data" ★ (analysis of judges)**
→ Judges that run without expectations: RelevanceToQuery, RetrievalRelevance, RetrievalGroundedness, Safety, Guidelines. Bootstrapping labels → Review App labeling sessions / expectations from SMEs.
→ Kills: Correctness, RetrievalSufficiency, ToolCallCorrectness (all REQUIRE expectations) — an option running these without labels is auto-wrong.

**"SME ratings are inconsistent" ★ (Q10)**
→ Under-specified measurement instrument: define rubrics, calibrate raters on shared examples, THEN feed aligned labels to `mlflow.genai.evaluate()`; later, align an LLM judge to the calibrated labels to scale.
→ Kills: averaging scores, keeping only unanimous cases, replacing humans with an uncalibrated LLM judge.

**"Monitor quality in production" / "on live traffic"**
→ Production monitoring: registered scorers + `ScorerSamplingConfig(sample_rate)` on traces; inference tables for payloads; alerts on drift. (Pre-deploy wording → `mlflow.genai.evaluate` gate instead.)
→ Kills: rerunning offline eval jobs against prod, class-based Scorer subclasses (unsupported in monitoring).

**"Track token usage / chargeback per team"**
→ Gateway usage tracking: `system.serving.endpoint_usage` (+`usage_context` attribution), `system.billing.usage` with tags.
→ Kills: inference tables (payloads, not billing), app-side counters.

## Retrieval-specific tells

**"Reduce the record count" ★ (Q1)**
→ Chunking only: chunk size ↑, overlap ↓. Records = chunks.
→ Kills: smaller embedding model (that's SIZE/bytes), more overlap, smaller chunks.

**"Fails on exact part numbers / error codes / SKUs"**
→ Hybrid search (`query_type="HYBRID"`, BM25 catches exact tokens) — given latency headroom; before any fine-tuning.
→ Kills: "fine-tune the embedding model first", bigger LLM.

**"Answers must cite sources"**
→ Knowledge Assistant (built-in citations) or a RAG chain that returns retrieval metadata.
→ Kills: bare LLM, fine-tuning ("the model will remember").

**"A specific value keyed by an ID" ★ (Q2)**
→ Structured lookup (feature/lookup table or tool keyed by the ID the app already receives).
→ Kills: more vector-store documents, fine-tuning on the values, prompt heuristics ("add 14 days").

**"Scanned documents / images / no text layer" ★ (Q3)**
→ OCR: pytesseract (or `ai_parse_document` on-platform).
→ Kills: pypdf (needs a text layer), BeautifulSoup (markup), scrapy (crawling).

**"Natural-language questions over structured data / tables"**
→ Genie space (curated tables, instructions, example SQL) — via Conversation API, GenieAgent, or managed MCP.
→ Kills: RAG over CSV exports, fine-tuning on rows.

---

## How to use this file

On any practice question: find the stem's stock phrase, recite the implication
BEFORE reading options, then use the "kills" line as your elimination list. On the
real exam the phrasing will vary slightly — decode the *constraint class* (cost?
latency? identity? freshness? rollback?), and the mapping above holds.
