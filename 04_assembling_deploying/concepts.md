# Domain 4 Concepts — Assembling & Deploying

Teaching pattern per topic: CONCEPT → INTUITION → REAL SYSTEM EXAMPLE → DATABRICKS
IMPLEMENTATION → TRADE-OFF → EXAM SCENARIO → WHY OTHER ANSWERS ARE WRONG.
Depth markers: [MUST KNOW] / [SHOULD KNOW] / [NICE TO KNOW] / [OUT OF SCOPE].

Contents:
§1 MLflow pyfunc · §2 RAG packaging · §3 UC model registry · §4 Foundation Model APIs ·
§5 Serving security & auth · §6 Mosaic AI Vector Search (critical section) ·
§7 Batch inference with ai_query() · §8 Persistent memory & state · §9 CI/CD ·
§10 Prompt Registry · §11 MCP · §12 Databricks Apps & UI selection

---

## §1 MLflow pyfunc — packaging a chain with pre/post-processing [SHOULD KNOW, recognition level]

**CONCEPT.** `mlflow.pyfunc` is MLflow's universal "python function" model flavor: any
object that implements `predict(input) -> output` can be logged, versioned, and served
behind the same interface, regardless of what libraries run inside it. For GenAI, a pyfunc
wraps the *whole chain* — input cleanup, retrieval, prompt assembly, the LLM call, and
output post-processing — as one deployable unit.

**INTUITION.** A serving endpoint doesn't want to know that your app is "LangChain plus a
regex plus a JSON repair step." It wants one callable with a declared input and output
schema. pyfunc is the envelope: everything your request touches between HTTP-in and
HTTP-out lives inside `predict()`, so it is versioned and rolled back *together*. If your
post-processing lived outside the model, a model rollback would not roll it back.

**REAL SYSTEM EXAMPLE.** An enterprise contract-Q&A assistant: `predict()` receives
`{"messages": [...]}`, strips PII patterns from the question (pre-processing), retrieves
clauses from a vector index, calls a foundation-model endpoint, then validates that the
answer cites a clause id and reformats to the API contract (post-processing). All four
steps ship as one model version.

**DATABRICKS IMPLEMENTATION.** Two authoring shapes you must *recognize* (the exam shows
code and asks what it does or what's missing — it does not ask you to write it):

```python
import mlflow
from mlflow.models import infer_signature

class ContractQAModel(mlflow.pyfunc.PythonModel):
    def load_context(self, context):
        # runs ONCE at serving-container start: load clients, artifacts, chains
        self.retriever = build_retriever()

    def predict(self, context, model_input, params=None):
        question = preprocess(model_input)          # pre-processing
        docs = self.retriever.invoke(question)      # retrieval
        answer = call_llm(question, docs)           # generation
        return postprocess(answer)                  # post-processing

signature = infer_signature(example_input, example_output)

with mlflow.start_run():
    mlflow.pyfunc.log_model(
        name="contract_qa",
        python_model=ContractQAModel(),          # or python_model="agent.py"  (models-from-code)
        signature=signature,
        input_example=example_input,
        pip_requirements=["mlflow", "databricks-langchain", "databricks-vectorsearch"],
        resources=[...],                         # §5 — auth passthrough
        registered_model_name="prod.genai.contract_qa",
    )
```

The pieces and what each is *for*:

| Element | Purpose | Fails without it |
|---|---|---|
| `PythonModel.predict()` | The single entrypoint the endpoint calls | Nothing to serve |
| `load_context()` | One-time expensive init (clients, weights, chains) | Re-initializing per request → latency |
| `signature` | Declared input/output schema; validated at serving | Schema mismatches surface at query time, agents/endpoints can't validate requests |
| `input_example` | Concrete sample request; used to infer/verify signature and to smoke-test serving | No documented request shape; harder validation |
| `pip_requirements` / `conda_env` | Environment reproduction in the serving container | `ImportError` in the container — works-in-notebook-fails-in-serving |
| `resources=` | Databricks resources the model calls (index, endpoint, function) → automatic short-lived credentials | 401/403s from inside the deployed model (§5) |

Models-from-code (`python_model="agent.py"`) is the current recommendation for agents:
the file is logged as-is instead of pickling an object — no serialization fragility.
Docs: https://docs.databricks.com/aws/en/generative-ai/agent-framework/log-agent and
https://mlflow.org/docs/latest/python_api/mlflow.pyfunc.html

**TRADE-OFF.** pyfunc is maximally flexible but *opaque*: MLflow can't introspect a chain
the way a native flavor (e.g. `mlflow.langchain`) can. The exam cares about the reverse
direction: when your app has custom pre/post-processing that no native flavor models,
**pyfunc is the answer** because arbitrary Python belongs in `predict()`.

**EXAM SCENARIO.** "A team's RAG chain must lowercase and redact input, call a retriever,
then coerce output to a strict JSON contract before returning. Which packaging approach?"
→ Custom pyfunc (`mlflow.pyfunc.PythonModel` with the logic in `predict()`).

**WHY OTHER ANSWERS ARE WRONG.**
- *"Log only the LLM call; run pre/post-processing in the client"* — the transformation
  logic escapes versioning/rollback and every client must reimplement it.
- *"Use the sklearn flavor"* — flavors match the library actually used; sklearn models
  aren't LLM chains.
- *"Do post-processing in a SQL view over the inference table"* — inference tables are
  logs written ~1h later, not part of the request path.
- *"Put init code in `predict()`"* — re-runs per request; that's what `load_context()` is for.

---

## §2 Packaging a RAG application — the element checklist [MUST KNOW]

**CONCEPT.** A RAG app is only reproducible if the logged model captures *every*
component the answer depends on: the model **flavor**, the **embedding model** reference,
the **retriever** (index + configuration), the **dependencies**, an **input example**, and
a **signature**. Objective 4.4 tests literally this list.

**INTUITION.** RAG has two models (embedder + generator) and one external data system
(the index). Forget any one and you get silent skew: an app embedding queries with a
*different* model than the one that embedded the documents produces garbage similarity
scores with no error message. Packaging is how you pin all of it.

**REAL SYSTEM EXAMPLE.** A support-docs assistant logged with `text-embedding` model A but
queried at serving time through a default embedder B: retrieval quality collapses only in
production. The fix is structural — the embedding endpoint name rides inside the logged
model config, not in someone's notebook memory.

**DATABRICKS IMPLEMENTATION.** The six exam-named elements, mapped:

| Element | In practice |
|---|---|
| Flavor | `mlflow.pyfunc` (custom chains/agents) or a native flavor like `mlflow.langchain` |
| Embedding model | The endpoint/model used at *query* time — must match the one that built the index (for managed-embedding Delta Sync indexes, the index itself pins it) |
| Retriever | Vector Search index name + search params (`num_results`, filters, query_type); declared via `resources=[DatabricksVectorSearchIndex(...)]` and often `mlflow.models.set_retriever_schema` for eval/tracing |
| Dependencies | `pip_requirements` — `databricks-vectorsearch`, `databricks-langchain`, exact versions |
| Input example | A representative request dict — chat apps use the messages shape |
| Signature | Input/output schema; agents using standard schemas (ResponsesAgent) get it inferred automatically |

**TRADE-OFF.** Managed-embedding Delta Sync indexes remove the "matching embedder" burden
(Databricks embeds both documents and queries with the pinned model) at the cost of model
choice flexibility; self-managed embeddings return that control and the skew risk (§6.3).

**EXAM SCENARIO.** "Which THREE must be logged so the RAG chain runs identically when
served?" → dependencies, signature/input example, retriever+embedding references.

**WHY OTHER ANSWERS ARE WRONG.** Distractors offer things that are *operationally* nearby
but not packaging elements: the eval dataset, the inference table, the endpoint name that
will *serve* this model (chosen at deploy, not log, time), or the raw source documents
(the index references them; the model doesn't carry the corpus).

---

## §3 Unity Catalog model registry — versions, aliases, lifecycle [MUST KNOW]

**CONCEPT.** Models register into Unity Catalog under three-level names
(`catalog.schema.model`). Every registration creates an immutable **version**; mutable
**aliases** (`@champion`, `@production`) point at versions. Access is governed by UC
privileges, and lineage connects data → model → endpoint.

**INTUITION.** Same indirection pattern as DNS: consumers bind to a stable name
(`models:/prod.genai.qa@champion`), operators repoint the alias. Promotion and rollback
become *pointer updates*, not deploys. This is the identical mental model as Prompt
Registry aliases (§10) — the exam reuses it twice.

**REAL SYSTEM EXAMPLE.** Blue/green agent rollout: v7 serves as `@champion`; v8 is
registered and validated as `@challenger`; promotion = `set_registered_model_alias(...,
"champion", 8)`. A regression at 2am is undone by pointing `@champion` back at 7 — no
build, no image, no code change.

**DATABRICKS IMPLEMENTATION.**
Docs: https://docs.databricks.com/aws/en/machine-learning/manage-model-lifecycle/

```python
mlflow.set_registry_uri("databricks-uc")                      # point MLflow at UC

# register: either at log time...
mlflow.pyfunc.log_model(..., registered_model_name="prod.genai.contract_qa")
# ...or after the fact
mlflow.register_model("runs:/<run_id>/model", "prod.genai.contract_qa")

client = mlflow.MlflowClient()
client.set_registered_model_alias("prod.genai.contract_qa", "champion", 2)

model = mlflow.pyfunc.load_model("models:/prod.genai.contract_qa@champion")
```

- **Privileges**: register needs `USE CATALOG` + `USE SCHEMA` + `CREATE MODEL`; consume
  needs `EXECUTE` on the model (+ USE on catalog/schema).
- **No stages.** Workspace-registry `Staging`/`Production` stages are the *old* model;
  UC replaces them with aliases + separate catalogs per environment (`dev.`, `staging.`,
  `prod.`). An answer that "transitions the model to the Production stage" is dated.
- Lineage: `mlflow.log_input(dataset, "training")` links data; UC tracks table → model →
  endpoint. [NICE TO KNOW]

**TRADE-OFF.** Alias indirection adds one level of "which version is this actually?"
misdirection — the operational answer is that the alias page/API is the source of truth,
which is exactly why the exam likes it: it is auditable, unlike a hardcoded version.

**EXAM SCENARIO.** "Deployment must always pick up the approved model version without
code changes. What do you use?" → a UC model alias; serving/deploy jobs reference
`models:/name@alias`.

**WHY OTHER ANSWERS ARE WRONG.**
- *Hardcode version numbers in serving config* — every promotion is now a config deploy.
- *Use workspace registry stages* — legacy; UC registry has no stages.
- *Name models `model_v2_final`* — naming isn't versioning; no permissions, no lineage.
- *Track versions in a spreadsheet/Delta table* — not enforceable, not what loads the model.

---

## §4 Foundation Model APIs — pay-per-token vs provisioned throughput vs external models [MUST KNOW]

**CONCEPT.** Mosaic AI Model Serving serves three kinds of LLM entities:
1. **FMAPI pay-per-token** — Databricks-hosted models on shared, preconfigured endpoints
   (`databricks-` prefixed); billed per token; zero setup.
2. **FMAPI provisioned throughput** — dedicated capacity for a Databricks-hosted base or
   **fine-tuned** model; reserved tokens/sec at an hourly rate; performance guarantees.
3. **External models** — proxy endpoints for third-party APIs (OpenAI, Anthropic…), so
   provider access is centralized, governed, rate-limited, and logged through Databricks
   (AI Gateway features like fallbacks/traffic-splitting apply here).

Docs: https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/

**INTUITION.** It's the classic serverless-vs-reserved-capacity split, plus a governance
proxy. Pay-per-token = a shared taxi rank: instant, cheap at low volume, no guarantees.
Provisioned throughput = a hired car: costs money while idle, but it is *yours* — your
fine-tune can ride in it and throughput is contractual. External models = your company's
travel desk for other providers: one place for credentials, spend caps, and logs.

**REAL SYSTEM EXAMPLE.** A team prototypes on `databricks-claude-sonnet` pay-per-token,
ships production on provisioned throughput for guaranteed latency at 50+ QPS, and routes a
legacy workflow that requires GPT through an external model endpoint whose OpenAI key
lives in the endpoint config — never in app code.

**DATABRICKS IMPLEMENTATION / decision rules.**

| Signal in the question | Answer |
|---|---|
| Prototype, dev/test, sporadic or low volume, "get started quickly" | Pay-per-token |
| Production SLA, high/steady throughput, latency guarantees | Provisioned throughput |
| **Fine-tuned or custom-weights model** | Provisioned throughput (pay-per-token can't host your weights) |
| Compliance/security posture needs dedicated capacity | Provisioned throughput |
| Team must use a third-party-hosted model with central governance, one credential store, gateway rate limits | External models |
| Large offline scoring of a table | Neither directly — `ai_query` batch on `databricks-` endpoints (§7) |

All three expose the same OpenAI-compatible request shape, so switching tiers is a config
concern, not an app rewrite. [SHOULD KNOW]

**TRADE-OFF.** Pay-per-token has shared-tier rate limits (~low single-digit QPS class) and
no isolation; provisioned throughput bills while idle — wasteful for spiky low volume.
External models add governance but you still pay the provider and inherit their limits.

**EXAM SCENARIO.** "A fine-tuned Llama must serve production traffic with predictable
latency. Which serving mode?" → provisioned throughput. Both facts point there
independently: fine-tuned weights AND performance guarantees.

**WHY OTHER ANSWERS ARE WRONG.**
- *Pay-per-token* — cannot serve your fine-tuned weights and has no guarantees.
- *External models* — for third-party-hosted models, not your fine-tune.
- *Databricks Apps* — Apps host UIs/backends, not model weights (layer confusion, §12).

---

## §5 Model serving security — endpoint auth, resources=, on-behalf-of-user [MUST KNOW]

**CONCEPT.** Three separate questions, three separate mechanisms:
1. *Who may call the endpoint?* → serving-endpoint permissions (CAN VIEW / CAN QUERY /
   CAN MANAGE), with OAuth/service-principal tokens preferred over PATs.
2. *How does the deployed model reach the Databricks resources **it** calls?* →
   declare them at **log time** via `resources=`; Databricks issues auto-rotated
   short-lived credentials at serving time ("automatic authentication passthrough").
3. *Should the model act as itself or as the querying user?* → on-behalf-of-user via
   `AuthPolicy` (system policy + user policy with downscoped API scopes).

Docs: https://docs.databricks.com/aws/en/generative-ai/agent-framework/agent-authentication-model-serving

**INTUITION.** Think of a deployed agent as a new employee. (1) is the badge reader on the
building door. (2) is the set of internal systems IT pre-provisions on day one — declared
on the hiring form (log time), not begged for at runtime. (3) is delegation: sometimes the
employee must file a request *as the customer* so the customer's own entitlements apply.

**REAL SYSTEM EXAMPLE.** An HR-policy agent retrieves from a Vector Search index and calls
a foundation-model endpoint (system resources — same for every caller), but also queries a
compensation table that each employee may only see their own rows of (user resource —
must be the *caller's* identity or data leaks across users).

**DATABRICKS IMPLEMENTATION.**

```python
from mlflow.models.resources import (
    DatabricksVectorSearchIndex, DatabricksServingEndpoint,
    DatabricksFunction, DatabricksGenieSpace, DatabricksSQLWarehouse)

# (2) system auth — the classic RAG agent declares BOTH its index and its LLM endpoint
mlflow.pyfunc.log_model(..., resources=[
    DatabricksVectorSearchIndex(index_name="prod.rag.docs_index"),
    DatabricksServingEndpoint(endpoint_name="databricks-claude-sonnet"),
])

# (3) on-behalf-of-user
from mlflow.models.auth_policy import AuthPolicy, SystemAuthPolicy, UserAuthPolicy
mlflow.pyfunc.log_model(..., auth_policy=AuthPolicy(
    system_auth_policy=SystemAuthPolicy(resources=[...]),      # agent's own identity
    user_auth_policy=UserAuthPolicy(api_scopes=["serving.serving-endpoints",
                                                "vectorsearch.vector-search-indexes"]),
))
```

- OBO agent code obtains the caller's identity with
  `WorkspaceClient(credentials_strategy=ModelServingUserCredentials())` — **inside
  `predict()`**, never `__init__` (the user is only known per-request). The user token is
  **downscoped** to the declared scopes. [SHOULD KNOW]
- Secrets (external API keys the model needs) go in **Databricks Secrets**, surfaced to
  the endpoint as environment variables from a secret scope — never hardcoded. [MUST KNOW]
- Debug rule: a deployed agent throwing 401/403 on its index/endpoint → the resource was
  not declared in `resources=` at logging time; re-log and redeploy. [MUST KNOW]
- Production callers should be **service principals** with CAN QUERY, using OAuth tokens
  (also measurably faster than PATs on vector search queries). PAT-based patterns are the
  planted wrong answer across this whole exam. [MUST KNOW]

**TRADE-OFF.** System auth (agent identity) is simple and cache-friendly but every user
sees whatever the agent can see — over-exposure risk. OBO gives per-user least privilege
at the cost of per-user credential handling and admin enablement. Rule: shared resources →
system; user-specific data governed per user in UC → OBO.

**EXAM SCENARIO.** "After deployment the agent gets 403 errors querying its Vector Search
index; it worked in the notebook. Most likely cause?" → index not declared in
`resources=` at log time (the notebook used *your* identity; the endpoint has none for
that index).

**WHY OTHER ANSWERS ARE WRONG.**
- *Embed a PAT in the model code/env* — long-lived static secret, no rotation; the trap.
- *Grant the endpoint's users direct index permissions* — callers aren't the ones reading
  the index; the serving identity is.
- *Recreate the endpoint* — nothing about the endpoint object changed; the logged model
  lacks the declaration.
- *Use `AuthPolicy` for everything* — OBO is for per-user resources; needless complexity
  for shared ones and requires admin enablement.

---

## §6 Mosaic AI Vector Search — THE critical section [MUST KNOW]

### 6.1 Architecture: endpoints and indexes

**CONCEPT.** Two objects. An **endpoint** is the compute that serves queries (REST/SDK).
An **index** is the searchable vector structure, created *from a Delta table*, living on
an endpoint (up to **50 indexes per endpoint**). ANN algorithm: HNSW with L2 distance;
hybrid adds Okapi BM25 fused via Reciprocal Rank Fusion.
Docs: https://docs.databricks.com/aws/en/vector-search/vector-search

**INTUITION.** Endpoint : index :: SQL warehouse : table. You scale/pay for the endpoint;
you query the index. Consolidating many small indexes on one endpoint is the cost move,
exactly like sharing a warehouse.

Requirements to remember: UC-enabled workspace, serverless enabled, `CREATE TABLE` on the
target schema, and **Change Data Feed enabled on the source table (standard endpoints)**.
`_id` is a reserved column. [SHOULD KNOW]

### 6.2 Index types: Delta Sync vs Direct Vector Access [MUST KNOW]

| | Delta Sync Index | Direct Vector Access Index |
|---|---|---|
| Source | A Delta table; index auto-syncs with it | None — you write vectors/metadata via API |
| Updates | Managed (continuous or triggered) | Entirely yours, no automatic sync |
| Use when | Corpus lives in Delta (the normal RAG case) | You need programmatic direct writes outside a Delta pipeline |

**Decision rule:** data in a Delta table → Delta Sync, always. Direct Vector Access is
the niche answer for "we must push vectors directly / no Delta source of truth."

### 6.3 Managed vs self-managed embeddings (Delta Sync only) [MUST KNOW]

- **Managed**: you point the index at a *text column* + an embedding model endpoint;
  Databricks computes document embeddings on sync AND query embeddings at search time
  (`query_text=`). One model, pinned, no skew. Production recommendation on standard
  endpoints: `databricks-qwen3-embedding-0-6b` on provisioned throughput. [SHOULD KNOW]
- **Self-managed**: your pipeline precomputes an `array<float>` column; sync still
  automatic, but *you* must embed queries with the **same model** (`query_vector=`).
  Cannot convert to managed later. On storage-optimized endpoints the dimension must be
  divisible by 16. [SHOULD KNOW]

**Trade-off:** managed = least maintenance + skew-proof; self-managed = custom/fine-tuned
embedding models, reuse of embeddings you already compute, at the cost of owning the
query-time consistency contract. "Least ongoing maintenance" ⇒ managed. "Fine-tuned
in-house embedding model" ⇒ self-managed.

### 6.4 Sync modes: continuous vs triggered [MUST KNOW]

- **Continuous** — near-real-time (seconds); provisioned sync compute stays up → costs
  more; **standard endpoints only**.
- **Triggered** — on demand / scheduled; cheaper; the only mode on storage-optimized
  (where each sync partially rebuilds, reusing embeddings of unchanged rows).

**Decision rule:** "index must reflect new documents within seconds/minutes" → continuous
(and therefore a standard endpoint). "Nightly/weekly refresh, cost-sensitive" → triggered.

### 6.5 STANDARD vs STORAGE-OPTIMIZED — the decision matrix [MUST KNOW — memorize the numbers]

Numbers current as of 2026-08 docs (`13_sources/research_vector_search_serving.md`;
re-verify within two weeks of your sitting):

| Dimension | Standard | Storage-optimized |
|---|---|---|
| Max capacity / endpoint | ~**320M** vectors @768-dim (~160M @1536, ~80M @3072) | ~**1B** vectors @768-dim |
| One VSU covers | **2M** vectors @768-dim | **64M** vectors @768-dim (32× denser → up to ~7× cheaper/vector) |
| Query latency | Low | ~**+250 ms** added |
| High-QPS support | Yes | **No** |
| Sync | Continuous **or** triggered | **Triggered only** |
| Indexing speed | Baseline | **10–20× faster** |
| Filter syntax | Python dict | SQL-like string |
| Extras | — | Full-text (BM25-only) index type (beta); dim % 16 rule for self-managed |

**INTUITION.** Storage-optimized is the "data warehouse" of vector search: massive, cheap
per vector, batch-refreshed, slower per query. Standard is the "OLTP" side: fast,
interactive, real-time-syncable, capacity-bounded. The trap the exam sets: candidates see
100M vectors and reflex to storage-optimized — but **100M fits standard** (~320M cap),
so the deciding constraint is *latency/QPS/freshness*, not raw count, until you approach
standard's ceiling.

**Official Q6 re-derived** (retail search, ≤80 QPS, *latency is the most critical metric*,
upfront cost acceptable to gain accuracy *without harming latency*, 100M items → answer C:
fine-tuned custom embedding model + **standard** + hybrid/reranking **off**):
1. Locate each accuracy lever's cost: fine-tuned embeddings → cost lands *upfront*
   (training) and *nothing* at query time; hybrid search → extra per-query work (BM25 +
   fusion); reranker → extra per-query model pass; storage-optimized → +250 ms and weak
   QPS posture.
2. The scenario forbids exactly one currency: query latency. So every lever that spends
   latency is off the table → no hybrid, no reranking, no storage-optimized.
3. 100M @768 < 320M → standard *fits*. High QPS (80) independently requires standard.
4. The scenario explicitly *offers* upfront cost → spend it on the one latency-free
   accuracy lever: a fine-tuned embedding model.

**Decision rule (Q6's general form):** map each lever to WHERE its cost lands —
upfront (fine-tuned embeddings), query time (hybrid, reranker, storage-optimized
latency), freshness (triggered-only sync) — and pick only levers whose cost lands where
the scenario says cost is acceptable.

Corollary scenarios: 900M vectors, nightly refresh, relaxed latency, cost-sensitive →
storage-optimized + triggered (+ hybrid acceptable). Near-real-time updates required →
standard is *forced* regardless of size (continuous sync exists nowhere else).

### 6.6 Creating and querying an index [SHOULD KNOW — recognition]

```python
from databricks.vector_search.client import VectorSearchClient
client = VectorSearchClient()

client.create_endpoint(name="rag-endpoint", endpoint_type="STANDARD")

index = client.create_delta_sync_index(
    endpoint_name="rag-endpoint",
    index_name="prod.rag.docs_index",
    source_table_name="prod.rag.docs_chunked",
    pipeline_type="TRIGGERED",                     # or "CONTINUOUS"
    primary_key="chunk_id",
    embedding_source_column="chunk_text",          # managed embeddings...
    embedding_model_endpoint_name="databricks-gte-large-en",
    # ...or self-managed: embedding_vector_column="embedding", embedding_dimension=768
)

results = index.similarity_search(
    query_text="how do I rotate credentials?",     # query_vector=[...] if self-managed
    columns=["chunk_id", "chunk_text", "doc_type"],
    num_results=5,
    filters={"doc_type": ["policy", "runbook"]},   # dict on STANDARD
    query_type="HYBRID",                           # "ann" default | "hybrid" | full-text (beta)
)
```

Also queryable via REST (`POST .../indexes/{name}/query`) and the SQL `vector_search()`
function. [NICE TO KNOW]

### 6.7 Metadata filtering — the syntax split [MUST KNOW]

Docs call filtering "your biggest lever for retrieval quality" (can cut the search space
90%+ *before* similarity runs — better relevance AND less work).

- **Standard endpoints — dict syntax**: `{"title": ["Ares","Athena"]}` (IN),
  `{"price <": 200}`, `{"title NOT": "Hercules"}`; operators NOT, <, <=, >, >=, OR, LIKE
  (token match).
- **Storage-optimized — SQL string**: `'title IN ("Ares","Athena")'`, `'price < 200'`,
  `'title != "Hercules"'`; LIKE with `%` wildcards.

The exam can key an entire question on recognizing which syntax belongs to which endpoint
type. Dict ⇒ standard; SQL string ⇒ storage-optimized.

### 6.8 Hybrid search [MUST KNOW] and the built-in reranker [SHOULD KNOW]

- **Hybrid** (`query_type="HYBRID"`): semantic ANN + BM25 keyword, fused with RRF. One
  parameter, GA. Fixes the classic semantic failure: exact tokens — SKUs, error codes,
  part numbers ("XR-2200-B"), names. Cost: extra query-time work; result cap 200 (vs
  10,000 pure ANN). Signal: "misses exact part numbers / IDs but semantic queries are
  fine" → hybrid, *before* reaching for fine-tuning.
- **Built-in reranker** (`reranker={"model": "databricks_reranker", "parameters":
  {"columns_to_rerank": [...]}}` on `similarity_search`): automatically overfetches ~50
  candidates and re-scores them with a cross-encoder-quality model; ~15% quality lift;
  <1 s for 50 results (~250 ms short chunks). Right fit: RAG agents (LLM latency dominates
  anyway) at low/moderate QPS. Wrong fit: <100 ms search-bar experiences — there the
  documented answer is a lightweight cross-encoder on custom Model Serving.
  Docs: https://docs.databricks.com/aws/en/vector-search/vector-search-retrieval-quality

**Quality-lever ordering the docs endorse:** metadata filtering → hybrid → reranker →
(last resort) fine-tuned embeddings — *except* when the scenario forbids query-time
latency, which inverts the list (Q6). [MUST KNOW]

### 6.9 Cost model [NICE TO KNOW]

Billing in **vector search units (VSUs)**: base + autoscaling with index size; min 1 VSU;
billing runs from index creation until 24h after the last index is deleted. Consolidate
small indexes (≤50) onto one endpoint. Storage-optimized's 32× VSU density is where its
"up to ~7× cheaper per vector" comes from.

---

## §7 Batch inference with ai_query() [MUST KNOW]

**CONCEPT.** `ai_query()` is a Databricks SQL function that applies any serving endpoint
(FMAPI, external, or custom) to every row of a query — LLM inference as a set operation.

```sql
SELECT request_id,
       ai_query(
         'databricks-claude-sonnet',
         CONCAT('Summarize this ticket in one sentence: ', ticket_text),
         failOnError => false,                      -- STRUCT(response, errorMessage); one bad row won't kill the job
         responseFormat => '{"type":"json_object"}' -- structured output
       ) AS summary
FROM support.tickets.q3;
```

Parameters worth recognizing: `returnType` (expected schema), `modelParameters`
(temperature, max_tokens), `files` (image input). Caller needs **CAN QUERY** on the
endpoint. Docs: https://docs.databricks.com/aws/en/sql/language-manual/functions/ai_query

**INTUITION.** Looping a REST endpoint over 10M rows from a notebook is using a scalpel to
mow a lawn: you hand-build batching, retries, rate limiting, and checkpointing. `ai_query`
inverts control — the platform parallelizes, retries, and scales; you write one SQL
statement over the whole table.

**REAL SYSTEM EXAMPLE.** Nightly classification of the day's support tickets into a Delta
table feeding a dashboard: a scheduled Workflows job runs one `INSERT ... SELECT
ai_query(...)` statement. No serving app, no client code, no idle endpoint.

**DATABRICKS IMPLEMENTATION — current guidance.** [MUST KNOW]
- Submit the **full dataset in a single query**; do NOT hand-chop into mini-batches
  (reduces throughput — the platform batches better than you).
- For batch, prefer **Databricks-hosted `databricks-`-prefixed foundation model
  endpoints** — serverless batch capacity is managed for you.
- Task-specific **AI Functions** (`ai_classify`, `ai_translate`, `ai_extract`,
  `ai_parse_document`, …) beat raw `ai_query` when one matches the task.
- `failOnError => false` is the batch-robustness idiom.
- Integrates with Workflows / Lakeflow / Structured Streaming for scheduling.
  Docs: https://docs.databricks.com/aws/en/large-language-models/ai-query-batch-inference

**TRADE-OFF / decision rule.** *Offline, high-volume, latency-insensitive, results land in
a table* → `ai_query` batch. *Online, interactive, request/response, per-request auth* →
a serving endpoint. The give-away words: "nightly", "backfill", "entire table",
"scheduled job" vs "chatbot", "interactive", "real-time".

**EXAM SCENARIO.** "Classify 5M historical documents into a Delta table nightly with the
least engineering effort." → `ai_query()` (or `ai_classify`) in a scheduled SQL job.

**WHY OTHER ANSWERS ARE WRONG.**
- *Provision a throughput endpoint and loop over rows in Python* — reimplements retry/
  scale logic the SQL path gives free; idle cost between runs; current docs steer batch to
  serverless AI Functions instead.
- *Deploy a Databricks App* — Apps are user interfaces, not batch engines.
- *Pandas UDF calling the REST API* — rate-limit storms, no managed retries.
- *Real-time endpoint with autoscaling* — pays online-serving overhead for work with no
  latency requirement.

---

## §8 Persistent memory & structured state [MUST KNOW]

**CONCEPT.** Agents need state that outlives a single request: conversation history
(short-term/session), long-term user memory (facts, preferences), and analytical
records (traces, logs). Different access patterns → different stores.

**INTUITION.** The deciding axis is *access pattern*, same as classic app architecture:
row-level transactional read/write at interactive latency = OLTP (Postgres); append-heavy
analytical history = lakehouse (Delta); "don't build it at all" = the managed service.
An LLM in the loop changes nothing about storage physics.

**REAL SYSTEM EXAMPLE.** A multi-turn troubleshooting agent: each turn must load the
exact conversation checkpoint in tens of ms (OLTP), remember that this customer runs
Kubernetes across sessions (long-term memory), and log every trace for weekly quality
review (analytics).

**DATABRICKS IMPLEMENTATION — the four options.**
Docs: https://docs.databricks.com/aws/en/generative-ai/agent-framework/stateful-agents

| Store | What it is | Use for |
|---|---|---|
| **Lakebase** | Fully managed **Postgres** (OLTP) | Self-managed conversational state; the documented pattern is **LangGraph's built-in checkpointing backed by Lakebase**, thread IDs keying durable multi-turn state; any custom agent needing transactional SQL state |
| **Managed agent memory (Beta)** | Databricks-run memory service; stores are **UC securables** (`CREATE/READ/WRITE MEMORY STORE`), scope+path addressing, `user_client` scope auto-binds end-user id | Per-user cross-session memory with zero infrastructure; framework-agnostic |
| **Delta tables** | Lakehouse storage | Analytical/append history: logs, traces, feedback, eval corpora — NOT low-latency per-turn read/write |
| **In-memory / request context** | Nothing persisted | Single-request scratch state only |

Memory taxonomy the docs use: *episodic* (conversation logs, feedback) vs *semantic*
(extracted facts/rules). [NICE TO KNOW]

**Stale-answer alert:** older material says "online tables" for low-latency state —
superseded by **Lakebase**. An "online tables" option on the current exam is the dated
distractor. [MUST KNOW]

**TRADE-OFF.** Lakebase = full control + SQL, you own schema/lifecycle. Managed memory =
no ops + UC governance, but Beta and opinionated. Delta = cheap, governed, perfect for
analytics, wrong latency class for per-turn checkpoints.

**EXAM SCENARIO.** "A LangGraph agent must resume any conversation exactly where it left
off across sessions and pod restarts. Which datastore?" → Lakebase (LangGraph
checkpointer on managed Postgres).

**WHY OTHER ANSWERS ARE WRONG.**
- *Delta table per conversation turn* — lakehouse write/read path is not interactive
  OLTP; no transactional row updates at chat latency.
- *Vector Search index* — retrieval over embeddings, not keyed state (it's a search
  structure, not a database of record).
- *Keep state in the endpoint's process memory* — lost on restart/scale-out; serving
  replicas don't share memory.
- *Inference tables* — asynchronous logs (~1h delay), read-only exhaust, not app state.

---

## §9 CI/CD for GenAI apps [SHOULD KNOW]

**CONCEPT.** Same discipline as software CI/CD, applied to four artifact types that
version independently: **code** (Git), **models/agents** (UC registry versions+aliases),
**prompts** (Prompt Registry versions+aliases), **indexes** (rebuilt/synced from data).
Promotion dev → staging → prod is gated by **automated evaluation**, and rollback must be
possible *per artifact type* without redeploying the others.

**INTUITION.** GenAI regressions are usually not code bugs — they're a prompt edit, a
model swap, or index drift. If all four artifacts only version together through app
releases, every prompt tweak becomes a deploy and every rollback is a full rollback.
Decoupled versioning with alias indirection is what makes small, safe moves possible.

**REAL SYSTEM EXAMPLE.** A bank's assistant pipeline: PR merges trigger unit tests on
chain components (parsers, retriever wrappers with a stubbed index), then
`mlflow.genai.evaluate()` runs a curated eval set against the staging candidate; if
Correctness/Safety scores clear thresholds, the job repoints `@staging` → smoke tests →
repoints `@production`. A bad Friday prompt is rolled back by alias in one minute.

**DATABRICKS IMPLEMENTATION — the exam-named pieces.**
- **Component testing**: pure-function tests for pre/post-processing; retriever tests
  against a small fixture index; contract tests on the signature/input example.
- **Prompt testing**: evaluate a *prompt version* against an eval dataset before its
  alias moves (§10); prompts promote independently of code.
- **Automated eval gates**: `mlflow.genai.evaluate(data, predict_fn, scorers=[...])` in
  the pipeline; promotion blocked unless scores pass. (Same scorers later reused for
  production monitoring — one quality bar across the lifecycle.)
- **Index update strategies**: continuous sync (freshness), scheduled triggered sync
  (controlled cost), or **rebuild-then-swap** — build `index_v2`, validate retrieval
  quality, repoint the app's retriever config/alias, drop v1 — when re-chunking or
  changing embedding models (an embedding-model change ALWAYS means re-embedding
  everything; you cannot mix models inside one index).
- **Environments**: separate UC catalogs `dev.` / `staging.` / `prod.`; the same
  asset name moves through catalogs; aliases select versions inside each.
- **Rollback**: repoint alias (model or prompt) — never overwrite; overwriting destroys
  history and is the marker of a wrong answer.

**TRADE-OFF.** Full gating adds latency to every change; the exam's position is that eval
gates are non-negotiable for prod promotion, while dev iteration stays fast.

**EXAM SCENARIO.** "Which is the best strategy to update a production RAG app's index
after switching embedding models?" → build a new index with the new model, validate,
then cut the app over; don't mutate the live index in place (queries would mix
incompatible vector spaces).

**WHY OTHER ANSWERS ARE WRONG.** In-place mutation (mixed embedding spaces), manual
promotion without eval gates ("looked fine in the notebook"), version-everything-in-Git
(no runtime indirection for models/prompts; §10), or skipping component tests because
"the LLM judge will catch it" (judges measure quality, not code correctness).

---

## §10 Prompt versioning — MLflow Prompt Registry [MUST KNOW — official Q7]

**CONCEPT.** The Prompt Registry stores prompts in **Unity Catalog**
(`catalog.schema.prompt_name`) as **immutable versions** with commit messages, plus
**mutable aliases** (`@staging`, `@production`). Apps load by alias at runtime; promotion
and rollback are alias repoints — zero code deploys.

**INTUITION.** Same DNS pattern as §3, applied to prose. The reason Git alone fails is
*runtime binding*: a Git file is compiled into an artifact at build time, so changing the
prompt means rebuilding and redeploying the app. An alias is resolved at *load* time, so
the prompt lifecycle decouples from the app lifecycle — and a PM can promote a prompt
without touching a pipeline.

**REAL SYSTEM EXAMPLE.** Support-bot tone rewrite ships Monday via
`set_prompt_alias(..., "production", 4)`. Tuesday's dashboards show refusal rates up;
rollback is `set_prompt_alias(..., "production", 3)` — live in seconds, no build, full
history intact, lineage showing which eval runs each version passed.

**DATABRICKS IMPLEMENTATION.**
Docs: https://docs.databricks.com/aws/en/mlflow3/genai/prompt-version-mgmt/prompt-registry/

```python
import mlflow.genai

mlflow.genai.register_prompt(
    name="prod.genai.support_tone",
    template="You are a support agent. Answer {{question}} using only {{context}}.",
    commit_message="v4: firmer refusal policy")

prompt = mlflow.genai.load_prompt("prompts:/prod.genai.support_tone@production")
text = prompt.format(question=q, context=ctx)          # {{var}} double-brace templates

mlflow.genai.set_prompt_alias("prod.genai.support_tone", "production", 4)  # promote
mlflow.genai.set_prompt_alias("prod.genai.support_tone", "production", 3)  # rollback
```

URI scheme: `prompts:/catalog.schema.name/2` (pinned version) vs
`prompts:/catalog.schema.name@production` (alias — what deployed apps should use).
`to_single_brace_format()` bridges to LangChain. Needs `mlflow[databricks]>=3.1`;
UC privileges on the schema. [SHOULD KNOW]

**Why registry over Git-alone (the exam's actual question):** Git versions files but has
no runtime indirection (promotion = redeploy; rollback couples prompt to app release), no
UC access control/audit on the prompt as an entity, no lineage to eval runs and traces,
and no non-engineer editing surface. Registry adds all four *on top of* Git-like
versioning + commit messages. Git for code, registry for prompts — they complement.

**TRADE-OFF.** One more system to govern; tiny runtime dependency on the registry at
load. The exam never weighs these against Git — "promotion/rollback/history" language
always lands on the registry.

**EXAM SCENARIO (Q7 pattern).** "dev→staging→prod promotion with gates, version history,
instant rollback" → MLflow prompt versions promoted via aliases.

**WHY OTHER ANSWERS ARE WRONG.**
- *Git branches per environment* — versions files, but promotion requires redeploy; no
  runtime alias.
- *JSON file on the CI runner, overwritten each release* — "overwrite" = history
  destroyed = no rollback. Auto-lose.
- *Overwrite a Delta table row* — same overwrite flaw; time travel is not a managed
  promotion workflow.
- *Env vars per environment* — no history, no audit, redeploy to change.

---

## §11 MCP — managed, external, custom [MUST KNOW — official Q9]

**CONCEPT.** MCP (Model Context Protocol) is an open standard connecting agents to tools/
resources over a uniform interface. Databricks offers three tiers:
1. **Managed MCP servers** — Databricks-hosted, zero setup, UC-enforced permissions.
   Exam-era trio: **Vector Search** (`/api/2.0/mcp/vector-search/{catalog}/{schema}`),
   **UC functions** (`/api/2.0/mcp/functions/{catalog}/{schema}`), **Genie**
   (`/api/2.0/mcp/genie/{space_id}`).
2. **External MCP servers** — third-party/remote servers (Slack, Drive, any API) reached
   through **UC HTTP connections**: Databricks stores the credential, handles
   OAuth/token refresh; "the agent never sees them."
3. **Custom MCP servers** — your own server hosted as a **Databricks App**
   (streamable-HTTP transport required; stdio-only servers won't work), governed by
   Apps permissions + OAuth.

Docs: https://docs.databricks.com/aws/en/generative-ai/mcp/ (+ managed-mcp,
external-mcp, custom-mcp subpages)

**INTUITION.** MCP is USB-C for tools: the agent speaks one protocol; servers adapt the
devices. The tier ladder is a build-vs-buy ladder, and the exam's grading function is
**maintenance minimization**: every managed server you use is code you don't own; every
custom server is code you patch forever. So: managed if it exists → external if a
third-party server exists → custom only when nothing covers the capability.

**REAL SYSTEM EXAMPLE.** A research agent needs (a) UC-governed document retrieval →
managed Vector Search MCP server, (b) Slack messages → external Slack MCP server via a
UC HTTP connection holding the token, (c) a 2009 internal SOAP inventory service →
custom MCP wrapper on Databricks Apps, because nothing else will ever exist for it.

**DATABRICKS IMPLEMENTATION.**
- Client: `databricks-mcp` (`DatabricksMCPClient`) handles auth and `list_tools()`;
  `get_databricks_resources(server_url)` returns the resource objects to pass to
  `resources=` when the agent deploys to Model Serving — MCP composes with §5's auth
  passthrough. [SHOULD KNOW]
- Managed servers use on-behalf-of-user auth with per-server OAuth scopes; UC permissions
  still gate what the identity can reach. [SHOULD KNOW]
- Custom-on-Apps details: deploy via CLI, server at `https://<app-url>/mcp`, app name
  starting `mcp-` for Playground discovery. [NICE TO KNOW]
- Credentials for anything external live in **UC HTTP connections** (external MCP) or
  **Databricks Secrets** (keys your own code references) — never in agent code, config
  files, or prompts. [MUST KNOW]

**TRADE-OFF.** Managed = no control over the tool surface, maximum leverage. External =
third-party dependency, centralized creds. Custom = full control, permanent ownership
cost. The exam prices ownership cost as the thing to minimize.

**EXAM SCENARIO (Q9 pattern).** "Needs a data source Databricks offers as a managed MCP
server + a third-party API with an available external MCP server needing a key; minimize
maintenance; pick two." → configure the managed server by type/identifier + deploy the
external server with its key in Databricks Secrets, referenced from MCP config.

**WHY OTHER ANSWERS ARE WRONG.**
- *Write a custom wrapper server for a capability a managed server covers* — rebuilding
  what exists; the maintenance burden the scenario forbade.
- *Browser automation to "navigate" to the resource* — fragile screen-scraping where a
  purpose-built server exists.
- *Cache the external data into UC tables* — staleness + it isn't tool access at all.
- *Hardcode the API key in the agent's environment/config* — the standing credential trap.

---

## §12 Databricks Apps & choosing the interactive UI [MUST KNOW — official Q8]

**CONCEPT.** Databricks Apps is serverless hosting for user-facing apps (Streamlit, Dash,
Gradio; Node frameworks) inside the workspace. Two identities per app:
- **App identity** — every app gets a **dedicated service principal**; OAuth client
  credentials auto-injected as `DATABRICKS_CLIENT_ID` / `DATABRICKS_CLIENT_SECRET`; the
  SDK picks them up. The SP needs explicit grants on each resource (CAN QUERY on the
  endpoint, SELECT on tables…).
- **User identity (on-behalf-of)** — Databricks forwards the signed-in user's downscoped
  OAuth token in the **`x-forwarded-access-token`** header; the app declares OAuth
  scopes; users see a consent prompt.

Docs: https://docs.databricks.com/aws/en/dev-tools/databricks-apps/auth

**INTUITION — app and endpoint are different LAYERS, not rivals.** The serving endpoint
is the kitchen; the App is the dining room. "Apps vs Model Serving" is a category error
the exam loves: the agent lives on Model Serving; the App is the UI in front of it. The
browser never holds a credential — it holds a session with the app; the app's *backend*
holds (short-lived, injected) credentials and calls the endpoint. Choose the *user*
identity when what the user may see differs per user; choose the *app* identity when
every user legitimately sees the same thing.

**REAL SYSTEM EXAMPLE.** Internal support-agent Q&A portal: engineer signs in with Okta
SSO → App backend receives `x-forwarded-access-token` → calls the agent endpoint
on-behalf-of the user → the agent's retrieval respects that user's UC grants → answers
differ by user, and no token ever reaches browser JavaScript.

**DATABRICKS IMPLEMENTATION.**
- App declares needed resources (warehouse, serving endpoint, secret…) in its config;
  the SP is granted at deploy. [SHOULD KNOW]
- Calling the agent endpoint: `WorkspaceClient()` with injected creds (app identity) or
  the forwarded user token (OBO + `model-serving` scope). Never embed tokens; never
  print/log them. [MUST KNOW]
- Why no PATs, structurally: apps already receive short-lived SP credentials and per-user
  downscoped tokens; a PAT is long-lived, non-downscoped, and would sit in code or the
  browser — outside rotation and consent. [MUST KNOW]

**Choosing the UI surface** (objective 4.14):

| Requirement signals | Choice |
|---|---|
| Custom UI, workspace-governed, SSO, per-user permissions, call endpoints w/o exposing tokens | **Databricks Apps** |
| "Meet users where they are" in chat tools | Slack/Teams integration — a bot backend calls the same serving endpoint |
| Existing corporate portal/website | External UI calling the endpoint via a **backend** service principal (never browser-direct) |
| Quick internal try-out, no build | AI Playground / the endpoint's built-in query UI |
| SME feedback specifically | Review App (comes with `agents.deploy()`) — a labeling surface, not a product UI |

In every variant the model stays on Model Serving; only the front layer changes.

**TRADE-OFF.** Apps bill for provisioned compute while running and are workspace-bound;
Slack/Teams gives reach but no custom layout and its own bot-auth plumbing; external UIs
give brand freedom but you own SSO and the secure backend hop.

**EXAM SCENARIO (Q8 pattern).** "Corporate-identity login, call the agent endpoint with
no long-lived tokens in the browser, answers must respect per-user permissions." → App
backend calls the endpoint; user identity via the app's authenticated (on-behalf-of)
context.

**WHY OTHER ANSWERS ARE WRONG.**
- *PAT in JavaScript* — a long-lived secret shipped to every browser.
- *Public endpoint + embedded API key* — same leak, plus no per-user identity at all.
- *Files in a public bucket* — removes identity checks entirely.
- *App-SP-only identity when per-user permissions are required* — every user would see
  the union of the app's access; OBO exists exactly for this.

---

## Cross-cutting recap — the five reusable rules of Domain 4

1. **Cost-location rule (Q6):** map every accuracy/scale lever to where its cost lands
   (upfront / query-time / freshness); spend only where the scenario permits.
2. **Alias rule (Q7 + §3):** immutable versions + mutable aliases = promotion and
   rollback without redeploys — for models AND prompts. "Overwrite" = wrong.
3. **Credential rule (Q8):** no PATs, no keys in code/browser/config. `resources=` at log
   time, `AuthPolicy` for per-user, app SPs + `x-forwarded-access-token` in Apps,
   Secrets/UC connections for external keys.
4. **Managed-first rule (Q9):** managed capability exists → use it; custom only when
   nothing covers the need.
5. **Layer rule (§12):** UI (Apps/Slack/portal) and inference (Model Serving) are
   different layers; batch (`ai_query`) and online (endpoint) are different modes. Never
   let an option collapse layers.
