# Domain 3 Cheatsheet — Application Development (30%)

**Embedding model (official Q4):** filter models by ctx ≥ max chunk tokens (else silent
truncation), then pick the SMALLEST survivor — unless quality is explicitly prioritized.
Dims/model size cost storage + query latency forever; they never change record count
(count = chunking: size ↑, overlap ↓ ⇒ count ↓).

**Model selection:** constraints ELIMINATE (license, context, modality, latency SLO,
"data can't leave" ⇒ open weights), then objectives RANK — smallest/cheapest model that
clears the quality bar. Task category: pick the MOST SPECIFIC (summarize / classify /
extract / QA — "text generation" umbrella = distractor, Q5). Metrics table: drop every
constraint violator first; best-metric-but-violates = bait. Model card = task, ctx,
params, LICENSE, benchmarks, limits.

**Framework tiers:** one call, nothing to swap → plain SDK · fixed steps → LCEL chain
(`prompt | llm | parser`) · model chooses tools/steps → agent · named pattern + least
code → Agent Bricks. Components: PromptTemplate / Retriever / Tool / structured output.
databricks-langchain: `ChatDatabricks`, `DatabricksEmbeddings`, `DatabricksVectorSearch`,
`UCFunctionToolkit`, `GenieAgent`. Trace: `mlflow.langchain.autolog()` (covers LangGraph).

**Prompts:** system = behavior/format/refusals; user = data. Fix ladder (cheapest
first): instruction → few-shot (format gaps) → augment context (missing facts — inject
fields/terms/intent, or RAG) → structured output → decoding params → bigger model →
fine-tune (style/domain only, NEVER volatile facts). Facts that change are retrieved,
not instructed.

**Qualitative assessment:** relevance · groundedness (fluent+confident+unsupported =
hallucination) · correctness · completeness · format/tone · SAFETY (harm, PII, leaks).
Fluency proves nothing.

**Guardrails — layers, not prompts:** "guarantee/never" ⇒ platform-enforced. Gateway
PII: Mask = redact-and-serve, Block = reject, output guardrails NOT for streaming/
embeddings. Injection is CONTAINED (least-privilege tools, UC EXECUTE, validate
input/output, secrets out of prompts), not prevented by nicer prompts. Structured output
= a guardrail. Rate limits (QPM/TPM) cap abuse/cost.

**Agent lifecycle:** author ANY framework → wrap **ResponsesAgent**
(`predict`/`predict_stream`; ChatModel deprecated, ChatAgent previous) → trace →
`mlflow.genai.evaluate(data, predict_fn, scorers)` → `log_model(python_model="agent.py",
resources=[...])` → register UC → **`agents.deploy`** (endpoint + Review App + inference
tables + tracing). 403 in serving = missing resource declaration. PAT anywhere = wrong.
Per-user data = AuthPolicy + ModelServingUserCredentials (in `predict`, not `__init__`).

**Eval vs monitoring:** curated data + ground truth + ship/no-ship gate = EVALUATION
(`mlflow.genai.evaluate`; Correctness/RetrievalSufficiency need expectations ⇒ eval-only).
Live traffic + sampled + drift/alert = MONITORING (`scorer.register().start(
ScorerSamplingConfig(sample_rate=...))`; sample_rate = judge-cost lever). Same scorers
both phases; prod failures merge back into the eval dataset.

**Multi-agent:** one domain + a few lookups = SINGLE agent with tools (lookups are
tools, not agents). Supervisor only for distinct domains/permissions or composing
existing endpoints — "least maintenance" ⇒ Agent Bricks Multi-Agent Supervisor (≤50
subagents, users need permission on EACH). Numbers in governed tables → **Genie**
(Conversation API: start-conversation → POLL message → fetch query-result; async;
OAuth U2M/M2M); vector-searching exported tables = always wrong (Q2). Docs → RAG/KA.

**Reflex rules:** "least code/maintenance" → managed · "guarantee" → platform layer ·
"PAT/token in code" → never · stale API names (`ChatModel`, `mlflow.evaluate(
model_type="databricks-agent")`, `@metric`) → wrong · biggest model/most dims → almost
never · keyed/volatile fact → lookup, not RAG, not fine-tune.
