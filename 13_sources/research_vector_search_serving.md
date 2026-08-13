# Research: Vector Search, Model Serving, ai_query, Agent Memory

Researched: 2026-08-07, against current docs.databricks.com (AWS variant unless noted).
Cert context: Databricks Certified Generative AI Engineer Associate (March 2026 exam version).

Tagging: **[VERIFIED-DOC]** = fetched directly from docs.databricks.com / api-docs.databricks.com. **[SECONDARY]** = blog, search snippet, or third-party.

---

## 1. Mosaic AI Vector Search (now branded "Databricks AI Search")

### 1.1 Naming and architecture

- The product page is now titled **"Databricks AI Search"** — "formerly Databricks Vector Search" (older exam-era materials say "Mosaic AI Vector Search"; same product). [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/vector-search
- Two components: **endpoints** (serve indexes, handle queries via REST API/SDK) and **indexes** (created from Delta tables, optimized for real-time approximate-nearest-neighbor search). [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/vector-search
- ANN algorithm: **HNSW (Hierarchical Navigable Small World)** with **L2 distance**. Hybrid search combines vector similarity with **Okapi BM25** keyword matching via **Reciprocal Rank Fusion (RRF)** (RRF parameter 60). [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/vector-search
- Requirements: Unity Catalog-enabled workspace, serverless compute enabled, CREATE TABLE privilege on target schema; **Change Data Feed enabled on source table (standard endpoints only)**. Reserved column name `_id`. [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/vector-search and https://docs.databricks.com/aws/en/vector-search/create-vector-search

### 1.2 Index types

- **Delta Sync Index** — auto-syncs with a source Delta table. Two embedding options:
  - **Databricks-managed embeddings**: you supply a text column + embedding model endpoint; Databricks computes embeddings (optionally persisted to a table). [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/vector-search
  - **Self-managed embeddings**: you precompute embeddings into the Delta table (`array<float>` column); sync still automatic. Cannot later convert to managed embeddings. [VERIFIED-DOC] same page
- **Direct Vector Access Index** — you read/write vectors + metadata directly via API; **no automatic sync**; you manage updates yourself. [VERIFIED-DOC] same page
- **Full-Text Search index (Beta)** — on storage-optimized endpoints only: keyword-based search using **BM25 scoring, no embeddings required**. [VERIFIED-DOC] same page
- Managed-embedding model choice: default works for most; for production on standard endpoints Databricks recommends **`databricks-qwen3-embedding-0-6b` with provisioned throughput**. Precomputed embeddings must be `array[float]`; on storage-optimized endpoints the **embedding dimension must be evenly divisible by 16**. [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/create-vector-search

### 1.3 Sync modes

- **Continuous sync**: near-real-time ("seconds of latency"), higher cost (provisioned compute stays up). **Standard endpoints only.** [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/create-vector-search
- **Triggered sync**: manual/scheduled via UI, SDK, or REST; incremental on standard endpoints. **Storage-optimized endpoints support triggered only**; each sync "partially rebuilds the index" but embeddings for unchanged rows are reused. [VERIFIED-DOC] same page

### 1.4 STANDARD vs STORAGE-OPTIMIZED endpoints — current documented numbers

| Dimension | Standard | Storage-optimized |
|---|---|---|
| Max capacity per endpoint | ~**320M** vectors @768-dim (~160M @1536, ~80M @3072) | ~**1B** vectors @768-dim |
| 1 vector search unit (VSU) covers | up to **2M** vectors @768-dim | up to **64M** vectors @768-dim (32x density) |
| Query latency | lower | ~**250 ms** added latency |
| Indexing speed | baseline | **10–20x faster** |
| High-QPS support | yes | no |
| Continuous sync | yes | no (triggered only) |

[VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/vector-search (capacity, latency, indexing, QPS, sync) and https://docs.databricks.com/aws/en/vector-search/vector-search-cost-management (VSU coverage: "One vector search unit covers up to 2 million vectors of dimension 768" standard / "up to 64 million" storage-optimized).

- **When to choose**: standard when latency is critical and index is well under 320M vectors; storage-optimized for ~10M+ vectors when some extra latency is tolerable — up to ~7x cheaper per vector. [SECONDARY — search summary over docs/blog] https://docs.databricks.com/aws/en/vector-search/vector-search-cost-management, https://www.databricks.com/blog/announcing-storage-optimized-endpoints-vector-search
- Other current limits (overview page): max embedding dimension **4096**; **50 indexes per endpoint**; max results **10,000 (ANN)** / **200 (hybrid & full-text)**; row size max **100KB**; embedding-source column max **32,764 bytes**; query text max **32,764 characters**. [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/vector-search
- Endpoint auth for queries: service principal tokens recommended for production ("up to 100 msec faster") vs PATs. [VERIFIED-DOC] same page

### 1.5 Cost model

- Billing unit for both endpoint types: **vector search units (VSUs)**; base price + automatic scaling with total index size; minimum endpoint size 1 VSU; billing starts at index creation and stops 24h after last index deletion; "endpoints scale down automatically when an index is deleted" (cost page). [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/vector-search-cost-management
  - Caveat: the storage-optimized launch blog stressed that **standard endpoints historically did NOT scale down automatically** while storage-optimized do — if an exam question probes the difference, storage-optimized = auto scale-down is the safe framing. [SECONDARY] https://www.databricks.com/blog/announcing-storage-optimized-endpoints-vector-search
- Cost guidance: consolidate small indexes onto one endpoint (up to 50 indexes/endpoint) rather than one endpoint per index. [VERIFIED-DOC] same cost page
- QPS: high-throughput workloads can configure a target QPS, but "throughput scaling is best-effort and not guaranteed." CPU embedding endpoints only for small datasets; larger workloads need GPU/provisioned-throughput embedding endpoints. [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/create-vector-search

### 1.6 Hybrid search

- Enabled with **one parameter**: `query_type="HYBRID"` on `similarity_search()` (values: `"ann"` default, `"hybrid"`, `"FULL_TEXT"` beta). Combines semantic (vector) + keyword (BM25) results via **Reciprocal Rank Fusion**. Improves recall and handles exact-term queries (error codes, SKUs, names). [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/vector-search-retrieval-quality and https://docs.databricks.com/aws/en/vector-search/query-vector-search
- Hybrid search is GA. [SECONDARY] https://www.databricks.com/blog/announcing-hybrid-search-general-availability-mosaic-ai-vector-search
- Hybrid/full-text max `num_results` is 200 (vs 10,000 for pure ANN). [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/vector-search

### 1.7 Reranking (built-in — NEW, likely absent from older tutorials)

- Databricks now ships a **proprietary built-in reranker**, model name **`databricks_reranker`**, passed via a `reranker` argument to `similarity_search`:
  ```python
  index.similarity_search(query_text=..., num_results=10,
      columns=["id", "text", "parent_doc_summary"],
      reranker={"model": "databricks_reranker",
                "parameters": {"columns_to_rerank": ["text", "parent_doc_summary"]}})
  ```
  [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/vector-search-retrieval-quality
- Behavior/perf: automatically **overfetches ~50 documents** and reranks them; can rerank on any combination of text + metadata columns; reranks 50 results in **<1 s** (~250 ms for short chunks); ~**15% quality improvement**; suited to RAG agents (LLM latency dominates) at low-to-moderate QPS (~5 QPS baseline); NOT for <100 ms search-bar use cases — for those, deploy a lightweight cross-encoder (e.g. `cross-encoder/ms-marco-TinyBERT-L-2-v2`) on custom Model Serving. [VERIFIED-DOC] same page; overfetch also in [SECONDARY] https://www.databricks.com/blog/reranking-mosaic-ai-vector-search-faster-smarter-retrieval-rag-agents
- Works with `VectorSearchRetrieverTool` (LangChain integration) with no code changes. [SECONDARY] same blog

### 1.8 Metadata filtering & query API

- Docs call metadata filtering "your biggest lever for retrieval quality" (can cut search space 90%+). [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/vector-search-retrieval-quality
- `similarity_search()` core params: `query_text` OR `query_vector`, `columns`, `filters`, `num_results`, `query_type`. [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/query-vector-search
- **Filter syntax differs by endpoint type**:
  - Standard: dict-based — `{"title": ["Ares","Athena"]}` (IN), `{"price <": 200}`, `{"title NOT": "Hercules"}`; operators NOT, `<`, `<=`, `>`, `>=`, OR, LIKE (LIKE matches whitespace-separated tokens).
  - Storage-optimized: **SQL-like string** — `'title IN ("Ares","Athena")'`, `'price < 200'`, `'title != "Hercules"'`; LIKE supports `%` wildcards.
  [VERIFIED-DOC] same page
- Query surfaces: Python SDK (`databricks-vectorsearch`), REST `POST /api/2.0/vector-search/indexes/{index_name}/query`, and SQL **`vector_search()`** function; SDK auto-paginates past 1,000 results, REST uses `next_page_token`. [VERIFIED-DOC] same page
- Other retrieval-quality guidance (exam-adjacent): chunk-size starting points 256/512/1024 bytes; `ai_parse_document` for PDF parsing; test `gte-large-en-v1.5` vs `text-embedding-3-large` before considering fine-tuning (fine-tune only as last resort). [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/vector-search-retrieval-quality

---

## 2. Model Serving + Foundation Model APIs

### 2.1 Endpoint/deployment types

- Model Serving (serverless, autoscaling, "highly available and low-latency") serves: **custom models** (MLflow-packaged Python models incl. agents, scikit-learn/XGBoost/PyTorch/HF), **Databricks-hosted foundation models** via Foundation Model APIs (**pay-per-token** or **provisioned throughput**), and **external models** (third-party hosted LLMs, e.g. OpenAI/Anthropic, governed centrally through Databricks). [VERIFIED-DOC] https://docs.databricks.com/aws/en/machine-learning/model-serving/
- **Pay-per-token**: preconfigured per-model endpoints in every workspace; easiest way to start. **Provisioned throughput**: "recommended for all production workloads, especially those that require high throughput, performance guarantees, fine-tuned models, or have additional security requirements"; supports all models of a supported architecture family incl. fine-tuned/custom pre-trained. Both accept the same REST request format. [VERIFIED-DOC] https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/ and .../deploy-prov-throughput-foundation-model-apis

### 2.2 Currently offered Databricks-hosted foundation models (Aug 2026, pay-per-token)

From the supported-models page ("Databricks-hosted foundation models available in Foundation Model APIs") — [VERIFIED-DOC] https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/supported-models:

- **OpenAI**: GPT-5.6 (Sol/Terra/Luna), GPT-5.5 Pro & 5.5, GPT-5.4 / mini / nano, GPT-5.3 Codex, GPT-5.2, 5.1, 5, 5 mini/nano; open-weight **GPT OSS 120B / 20B**.
- **Google**: Gemini 3.6 Flash, 3.5 Flash / Flash Lite, 3.1 Pro Preview / Flash Lite / Flash Image, 3 Flash, 3 Pro Image; Gemini 2.5 Pro & Flash (**retiring Oct 2, 2026**); Gemma 3 12B.
- **Meta**: Llama 4 Maverick, Llama 3.3 70B Instruct, Llama 3.1 8B; **Llama 3.1 405B retiring from pay-per-token Feb 15, 2026** (older tutorials cite 405B heavily — now gone/going).
- **Anthropic**: Claude Opus 5 / 4.8 / 4.7 / 4.6 / 4.5 / 4.1, Claude Sonnet 5 / 4.6 / 4.5 (Sonnet 4 deprecated), Claude Haiku 4.5, Claude Fable 5.
- **Others**: Alibaba Qwen3.5 122B A10B & Qwen3-Next 80B A3B (public preview), Zhipu GLM 5.2, Thinking Machine Labs Inkling (preview).
- **Embeddings**: **GTE Large (En)**, **BGE Large (En)**, Alibaba **Qwen3-Embedding-0.6B** (public preview).
- Provisioned throughput additionally covers fine-tuned/custom variants of supported architecture families (no separate list). [VERIFIED-DOC] same page + FMAPI overview.

### 2.3 AI Gateway — current feature list

Index page (note: page branding observed as "Unity AI Gateway"; exam-era name is **Mosaic AI Gateway** — treat as same feature set): [VERIFIED-DOC] https://docs.databricks.com/aws/en/ai-gateway/

- **Usage tracking** — requests, token usage, latency in **system tables**: `system.serving.endpoint_usage` (per-request token counts) and `system.serving.served_entities` (endpoint/model metadata); account admins can query. [VERIFIED-DOC] https://docs.databricks.com/aws/en/ai-gateway/configure-ai-gateway-endpoints
- **Inference tables (payload logging)** — request/response pairs auto-logged to a **Unity Catalog Delta table**; populated **within ~1 hour** of the query; **1 MiB** max payload; streaming responses logged with chunks aggregated. [VERIFIED-DOC] same page
- **Guardrails** — **Safety filtering** toggle (blocks unsafe/harmful content) and **PII detection** with modes **None / Block / Mask**, on input (requests) and output (responses); "Output guardrails are not supported for embeddings models or for streaming." [VERIFIED-DOC] same page
- **Rate limiting** — units **QPM (queries/min) or TPM (tokens/min)**; scopes: endpoint-level global, per-user default, specific users, **service principals**, and **user groups**; max **20 rate limits** per endpoint, max **5 group** limits; TPM not available for custom models/agents. [VERIFIED-DOC] same page
- **Fallbacks** — **external model endpoints only**; up to **2 fallbacks**; triggered on **429 or 5xx**, request falls to the next served entity in order. [VERIFIED-DOC] same page
- **Traffic splitting** — percentage routing across multiple served entities (external models); a fallback-only model can be set to **0% traffic**. [VERIFIED-DOC] same page
- Also listed on the index page: budget/spend monitoring with per-user thresholds and hard caps, and service policies as a "one control plane" concept. [VERIFIED-DOC] https://docs.databricks.com/aws/en/ai-gateway/
- Support matrix (from config page): usage tracking / inference tables / guardrails / QPM limits → all four endpoint types (external, pay-per-token, provisioned throughput, custom); TPM limits → not custom models; fallbacks + traffic splitting → external models only. [VERIFIED-DOC] https://docs.databricks.com/aws/en/ai-gateway/configure-ai-gateway-endpoints

### 2.4 Endpoint auth + agents

- Querying endpoints: OAuth machine-to-machine / service-principal tokens recommended for production; PATs supported but discouraged. (Vector search page quantifies: service-principal tokens "up to 100 msec faster" than PATs.) [VERIFIED-DOC] https://docs.databricks.com/aws/en/vector-search/vector-search; general auth: https://docs.databricks.com/aws/en/dev-tools/auth
- **Automatic authentication passthrough for agents**: declare dependent Databricks resources at **logging time** via the `resources` parameter of `mlflow.pyfunc.log_model()` — e.g. `DatabricksVectorSearchIndex`, `DatabricksServingEndpoint`, `DatabricksFunction`; deployment then provisions short-lived credentials so the deployed agent can access those resources. Auth errors in a deployed agent → check the logged `resources`. [VERIFIED-DOC] https://learn.microsoft.com/en-us/azure/databricks/generative-ai/agent-framework/log-agent (Azure mirror of docs) and https://docs.databricks.com/aws/en/generative-ai/agent-framework/debug-agent
- **On-behalf-of-user authentication** for agents also exists (agent acts with the end-user's identity). [SECONDARY — search result title] https://learn.microsoft.com/en-us/azure/databricks/generative-ai/agent-framework/authenticate-on-behalf-of-user

### 2.5 Route optimization

- Purpose: faster network path → "higher queries per second (QPS)... more stable and lower latencies." Supported for **custom model serving endpoints and feature serving endpoints — NOT Foundation Model APIs or external models**. Must be enabled **at endpoint creation** (`route_optimized: true`); cannot retrofit an existing endpoint. **Only Databricks OAuth tokens work — PATs are NOT supported** on route-optimized endpoints, and they use different URLs. [VERIFIED-DOC] https://docs.databricks.com/aws/en/machine-learning/model-serving/route-optimization

---

## 3. ai_query() and batch inference

- Syntax: `ai_query(endpoint, request[, returnType][, failOnError][, modelParameters][, responseFormat][, files])`. [VERIFIED-DOC] https://docs.databricks.com/aws/en/sql/language-manual/functions/ai_query
  - `endpoint` — foundation-model, external-model, or custom serving endpoint name; caller needs **CAN QUERY** permission.
  - `returnType` (DBR 15.2+) — expected response schema, `from_json()`-style; auto-inferred for endpoints with model schemas.
  - `failOnError` (DBR 15.3+, default true) — `false` returns a STRUCT with `response` + `errorMessage` instead of failing the query (recommended for batch so one bad row doesn't kill the job).
  - `modelParameters` (DBR 15.3+) — STRUCT of temperature/max_tokens etc.
  - `responseFormat` (DBR 15.4+) — structured output: `"type": "text" | "json_object" | "json_schema"` (schema-compliant JSON).
  - `files` — multimodal image input (JPEG/PNG only).
  - Requires serverless or DBR 18.2+ in supported Model Serving regions. [VERIFIED-DOC] same page
- Supported endpoint types: Foundation Model APIs (incl. pay-per-token), external models, custom model endpoints. [VERIFIED-DOC] same page
- **Batch inference recommendation**: use **AI Functions** — task-specific functions (`ai_translate`, `ai_classify`, `ai_parse_document`, ...) to start, `ai_query` for custom prompts/model choice. "Submit your full dataset in a single query" — AI Functions auto-handle **parallelization, retries, and scaling**; manual mini-batching reduces throughput. For batch, prefer **Databricks-hosted `databricks-`-prefixed foundation model endpoints** rather than your own provisioned throughput endpoint — they are fully managed/provisionless and best for batch. Integrates with Lakeflow pipelines, Databricks Workflows, Structured Streaming. [VERIFIED-DOC] https://docs.databricks.com/aws/en/large-language-models/ai-query-batch-inference and https://docs.databricks.com/aws/en/machine-learning/model-inference/ (AI Functions marked Public Preview on that page)
- **Serverless batch inference**: batch runs entirely in Databricks SQL without pre-provisioned compute; when you use a Databricks-hosted foundation model for batch, Databricks configures autoscaling capacity (provisioned-throughput-style) on your behalf. [SECONDARY — search summary citing docs/blog] https://docs.databricks.com/gcp/en/large-language-models/ai-query-batch-inference, https://docs.databricks.com/aws/en/large-language-models/ai-functions

---

## 4. Agent memory / Lakebase

- Docs now present **two agent-memory approaches** on the "AI agent memory" page: [VERIFIED-DOC] https://docs.databricks.com/aws/en/generative-ai/agent-framework/stateful-agents
  1. **Managed agent memory (Beta)** — Databricks-run, framework-agnostic, per-user cross-session memory, Unity Catalog-governed.
  2. **Self-managed memory on Lakebase** — you control the store; for custom agents (LangGraph, OpenAI Agents SDK) with direct SQL access to conversational state.
  - Memory taxonomy used: *episodic* (conversation logs/feedback) vs *semantic* (extracted facts/rules).
- **Managed agent memory (Beta)** details: memory stores are **Unity Catalog securables** (privileges `CREATE MEMORY STORE`, `READ MEMORY STORE`, `WRITE MEMORY STORE`); entries identified by **scope** (user/group isolation; `user_client` scope auto-binds end-user ID) + hierarchical **path**; long-term persistence via REST APIs; **short-term session memory via binding a memory store to conversations with the OpenAI-compatible client in the `databricks-openai` SDK**. [VERIFIED-DOC] https://docs.databricks.com/aws/en/agents/agent-memory/managed-memory
- **Lakebase** = Databricks' **fully managed Postgres OLTP database**; recommended pattern for conversation state/history is **LangGraph's built-in checkpointing backed by Lakebase** with thread IDs for durable multi-turn state. [VERIFIED-DOC] https://docs.databricks.com/aws/en/oltp/projects/use-cases (use cases) + search-confirmed docs; [SECONDARY] https://medium.com/@AI-on-Databricks/build-a-cybersecurity-ai-agent-with-postgres-lakebase-on-databricks-03f206a83edb
- Exam framing (March 2026 version): older materials answered "online tables / Delta" for state; current docs answer **Lakebase Postgres** for self-managed conversational state and **managed memory stores (UC)** for long-term memory.

---

## 5. Changed since older tutorials (delta log for stale prep material)

1. **Rebrand**: "Mosaic AI Vector Search" → **"Databricks AI Search"** docs branding; AI Gateway page observed as "Unity AI Gateway" (was "Mosaic AI Gateway"). Feature sets unchanged; exams may use the Mosaic names.
2. **Storage-optimized endpoints** are the big newer thing (didn't exist in early tutorials): 32x VSU density (64M vs 2M vectors/VSU @768d), ~1B-vector capacity, 10–20x faster indexing, ~250 ms extra latency, triggered sync only, SQL-string filter syntax, no high-QPS mode.
3. **Standard endpoint capacity** now documented as ~320M vectors @768-dim (older materials often quote "up to 100M" or per-unit 2M only).
4. **Built-in reranker (`databricks_reranker`)** via a `reranker` param on `similarity_search` — did not exist in 2024/2025 tutorials (answer then was "deploy your own cross-encoder"). That is still the documented fallback for <100 ms budgets.
5. **Full-text (BM25-only) index type (Beta)** and `query_type="FULL_TEXT"` are new; hybrid search is GA.
6. **Filter syntax split** by endpoint type (dict on standard vs SQL string on storage-optimized) is newer; old tutorials show only the dict form.
7. **Llama 3.1 405B retired from pay-per-token (Feb 15, 2026)**; DBRX no longer on the supported-models page; catalog now dominated by GPT-5.x, Gemini 3.x, Claude 4.x/5, Llama 4, GPT-OSS; new Qwen3 embedding model alongside GTE/BGE.
8. **Recommended managed-embedding model** for production standard endpoints is now `databricks-qwen3-embedding-0-6b` (older: GTE-large default only).
9. **Batch inference**: recommendation shifted to serverless AI Functions / `ai_query` over a whole table in ONE query with `databricks-` prefixed endpoints — explicitly NOT hand-provisioned throughput endpoints and NOT manual micro-batching (older guidance suggested provisioned throughput for batch).
10. **Agent memory**: new managed memory stores (UC securables, Beta) + **Lakebase Postgres** replace older "online tables"/DIY answers for conversational state; LangGraph checkpointing on Lakebase is the documented self-managed pattern.
11. **AI Gateway inference tables** now UC Delta tables with ~1h population and 1 MiB payload cap; usage tracking lives in `system.serving.endpoint_usage` / `system.serving.served_entities`.

---

## Source index

docs.databricks.com (all fetched 2026-08-07):
- https://docs.databricks.com/aws/en/vector-search/vector-search
- https://docs.databricks.com/aws/en/vector-search/create-vector-search
- https://docs.databricks.com/aws/en/vector-search/vector-search-cost-management
- https://docs.databricks.com/aws/en/vector-search/vector-search-retrieval-quality
- https://docs.databricks.com/aws/en/vector-search/query-vector-search
- https://docs.databricks.com/aws/en/machine-learning/model-serving/
- https://docs.databricks.com/aws/en/machine-learning/model-serving/route-optimization
- https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/
- https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/supported-models
- https://docs.databricks.com/aws/en/ai-gateway/
- https://docs.databricks.com/aws/en/ai-gateway/configure-ai-gateway-endpoints
- https://docs.databricks.com/aws/en/sql/language-manual/functions/ai_query
- https://docs.databricks.com/aws/en/large-language-models/ai-query-batch-inference
- https://docs.databricks.com/aws/en/machine-learning/model-inference/
- https://docs.databricks.com/aws/en/agents/agent-memory/managed-memory
- https://docs.databricks.com/aws/en/generative-ai/agent-framework/stateful-agents
- https://docs.databricks.com/aws/en/generative-ai/agent-framework/debug-agent

Secondary:
- https://www.databricks.com/blog/announcing-storage-optimized-endpoints-vector-search
- https://www.databricks.com/blog/announcing-hybrid-search-general-availability-mosaic-ai-vector-search
- https://www.databricks.com/blog/reranking-mosaic-ai-vector-search-faster-smarter-retrieval-rag-agents
- https://learn.microsoft.com/en-us/azure/databricks/generative-ai/agent-framework/log-agent
- https://learn.microsoft.com/en-us/azure/databricks/generative-ai/agent-framework/authenticate-on-behalf-of-user
