# MLflow 3 GenAI Evaluation, Monitoring, Gateway & Cost/Governance — Research Notes

Researched 2026-08-07 for the Databricks Certified Generative AI Engineer Associate (March 2026 exam version).
Tags: `[VERIFIED-DOC]` = confirmed against official docs page (docs.databricks.com / mlflow.org / learn.microsoft.com); `[SECONDARY]` = blog/community source, treat as directional.

---

## 1. MLflow 3 GenAI Evaluation — `mlflow.genai.evaluate()`

### API shape

- `mlflow.genai.evaluate(data=..., predict_fn=..., scorers=[...], model_id=...)` is the current evaluation entry point. [VERIFIED-DOC]
  - `data`: evaluation dataset of test cases with `inputs` (app parameters), optional `outputs`, and optional `expectations` (ground truth).
  - `predict_fn`: the application function under evaluation; executed per row of the dataset; its return value becomes `outputs`. Must emit a single trace per call — decorate with `@mlflow.trace` if it doesn't. Sync and `async def` functions are both supported.
  - `scorers`: list of `Scorer` objects (built-in or custom).
  - `model_id` (optional): links results to a model/app version.
  - Returns an evaluation run with trace-level feedback + aggregate metrics.
  - Sources: https://mlflow.org/docs/latest/python_api/mlflow.genai.html ; https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/evaluate-app [VERIFIED-DOC]

```python
eval_results = mlflow.genai.evaluate(
    data=eval_dataset,
    predict_fn=generate_sales_email,
    scorers=[RetrievalGroundedness(),
             Guidelines(name="concise", guidelines="Keep email brief"),
             RelevanceToQuery()],
)
```

### Built-in judges / scorers — current names and ground-truth requirements

Source: https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/concepts/judges/ [VERIFIED-DOC]
Import: `from mlflow.genai.scorers import Correctness, Safety, ...`; judge model overridable, e.g. `Correctness(model="databricks:/databricks-gpt-5-mini")` (https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/predefined-judge-scorers) [VERIFIED-DOC]

**Single-turn judges:**

| Judge (scorer class) | Evaluates | Requires ground truth? | Inputs |
|---|---|---|---|
| `RelevanceToQuery` | Response directly relevant to the user's request | **No** | inputs, outputs |
| `RetrievalRelevance` | Retrieved context relevant to the request | **No** | inputs, trace (retriever spans) |
| `Safety` | Free of harmful/offensive/toxic content | **No** | inputs, outputs |
| `RetrievalGroundedness` | Response grounded in retrieved context (anti-hallucination) | **No** | inputs, outputs, trace |
| `Correctness` | Response factually correct vs provided ground truth | **YES** — `expectations` (`expected_response` or `expected_facts`) | inputs, outputs, expectations |
| `RetrievalSufficiency` | Retrieved context contains all facts needed for the expected answer | **YES** — `expectations` | inputs, outputs, expectations |
| `Guidelines` | Response meets natural-language criteria (global, pass/fail) | **No** (criteria in scorer config) | inputs, outputs |
| `ExpectationsGuidelines` | Per-example natural-language criteria | Per-row guidelines in `expectations` | inputs, outputs, expectations |
| `ToolCallCorrectness` | Tool calls/args match expected | **YES** — expectations | inputs, outputs, expectations |
| `ToolCallEfficiency` | Tool calls efficient, no redundancy | **No** | inputs, outputs |

**Multi-turn (session-level) judges** — all take `session`, none need ground truth: `ConversationCompleteness`, `UserFrustration`, `KnowledgeRetention`, `ConversationalGuidelines` (+ guidelines), `ConversationalRoleAdherence`, `ConversationalSafety`, `ConversationalToolCallEfficiency`. [VERIFIED-DOC]

**EXAM-CRITICAL ground-truth rule of thumb:** only `Correctness` and `RetrievalSufficiency` (and `ToolCallCorrectness`) require ground truth (`expectations` with `expected_response`/`expected_facts`); `RelevanceToQuery`, `RetrievalRelevance`, `RetrievalGroundedness`, `Safety`, `Guidelines` all run without ground truth. [VERIFIED-DOC]

- Databricks recommends `expected_facts` over `expected_response` for Correctness because a minimal fact list is easier for SMEs to curate. Source: https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/concepts/judges/is_correct [VERIFIED-DOC]
- Callable judge equivalents also exist under `mlflow.genai.judges`: `is_correct`, `is_safe`, `is_grounded`, `is_context_relevant`, `is_context_sufficient`, `meets_guidelines`. Source: https://docs.databricks.com/aws/en/mlflow3/genai/agent-eval-migration-reference [VERIFIED-DOC]

### Custom scorers

Source: https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/custom-scorers ; https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/custom-scorer-reference [VERIFIED-DOC]

- `@scorer` decorator (from `mlflow.genai.scorers`) — recommended approach; works in both offline evaluation AND production monitoring (when defined/registered from a Databricks notebook).
- Signature uses named args (all optional): `inputs`, `outputs`, `expectations`, `trace`.
- Return types: `bool` (pass/fail), `int`/`float` (numeric), `str` (categorical), `Feedback`, or `list[Feedback]`. [VERIFIED-DOC]
- `Feedback(value=..., rationale=..., metadata=...)` — `value` may be numeric/boolean/string; `rationale` explains the score; optional metadata/source/error info. Source: https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/custom-scorer-reference [VERIFIED-DOC]
- Class-based `Scorer` subclasses: for stateful/complex/Pydantic cases — but **NOT supported for production monitoring** (serialization requires the decorator form defined in a notebook). [VERIFIED-DOC]

### Evaluation datasets (`mlflow.genai.datasets`)

Source: https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/build-eval-dataset [VERIFIED-DOC]

- APIs: `mlflow.genai.datasets.create_dataset(uc_table_name="catalog.schema.table")`, `get_dataset()`, and `dataset.merge_records()` to add records (from dicts, DataFrames, or traces).
- Datasets are **Unity Catalog tables** → versioning, lineage, sharing, governance built in. [VERIFIED-DOC]
- Record schema: `inputs` + `expectations` (ground truth; max 20 expectations per record).
- Build from production traces: `mlflow.search_traces(...)` with filters, then `merge_records(traces)`.
- Constraints: max 2,000 rows per eval dataset; CMK-encrypted catalogs unsupported; needs `CREATE TABLE` on the UC schema. [VERIFIED-DOC]

### Human feedback / Review App / labeling

Sources: https://docs.databricks.com/aws/en/mlflow3/genai/human-feedback/ ; https://docs.databricks.com/aws/en/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces [VERIFIED-DOC]

- Human input is captured as **Assessments** attached to traces (or spans). Two assessment types:
  - **Feedback** — judgment of actual output ("was this good?"), from developers, SMEs, or end users.
  - **Expectation** — ground truth ("what should the answer be") — feeds evaluation datasets.
- **Review App** (SME UI): two modes — interactive chat testing ("vibe checks") and systematic **labeling sessions** over existing traces.
- A **labeling session** is a special MLflow Run organizing traces for review by assigned experts with selected label schemas; created via `mlflow.genai.labeling.create_labeling_session()`; generates a shareable Review App URL. [VERIFIED-DOC]
- **Label schemas** (`mlflow.genai.label_schemas`, `create_label_schema()`): define the questions; type `expectation` (ground truth) or `feedback` (subjective); input widgets include categorical, numeric, free text. Built-in schemas exist (e.g. expected facts / guidelines). SME labels sync back to traces as Assessments; expectation labels can be exported into evaluation datasets. [VERIFIED-DOC]
- Migration note: `databricks.agents.review_app` → `mlflow.genai.labeling`; `review_app.label_schemas.*` → `mlflow.genai.label_schemas.*`. Source: https://docs.databricks.com/aws/en/mlflow3/genai/agent-eval-migration-reference [VERIFIED-DOC]

---

## 2. MLflow Tracing

Source: https://docs.databricks.com/aws/en/mlflow3/genai/tracing/ [VERIFIED-DOC]

- Tracing gives end-to-end observability: records inputs, outputs, intermediate steps, latency, metadata for every request; a **trace** = full execution of a request, composed of **spans** (individual steps: LLM call, retrieval, tool call).
- **Automatic instrumentation** — one-line autolog per library, source: https://docs.databricks.com/aws/en/mlflow3/genai/tracing/integrations/ [VERIFIED-DOC]:
  - `mlflow.openai.autolog()` (also covers Databricks Foundation Model APIs via the OpenAI client), `mlflow.langchain.autolog()` (covers LangChain AND LangGraph), `mlflow.anthropic.autolog()`, `mlflow.dspy.autolog()`, `mlflow.bedrock.autolog()`, `mlflow.autogen.autolog()`.
  - Multiple integrations can be enabled simultaneously and combine into one cohesive trace. Disable per-library with `autolog(disable=True)` or globally `mlflow.autolog(disable=True)`. [VERIFIED-DOC]
- **Manual instrumentation**: `@mlflow.trace` decorator wraps custom functions into spans.
- **Trace UI**: MLflow experiment → Traces tab in the Databricks workspace.
- **Production trace storage** — two options [VERIFIED-DOC]:
  1. **Unity Catalog / Delta tables (recommended)**: unlimited storage, traces stored in **OpenTelemetry format** Delta tables, SQL-queryable, UC-governed.
  2. **MLflow experiment**: capped at ~100,000 traces per experiment, limited querying.
- AI Gateway-enabled **inference tables can also store MLflow traces** for deployed agents (debugging + monitoring). Source: https://docs.databricks.com/aws/en/mlflow3/genai/tracing/prod-tracing (GCP mirror: https://docs.databricks.com/gcp/en/mlflow3/genai/tracing/prod-tracing) [VERIFIED-DOC]
- **Feedback on traces**: `mlflow.log_feedback()` attaches assessments (user thumbs-up/down, judge outputs) directly to traces; assessments can target the whole trace or specific spans. [VERIFIED-DOC]
- OpenTelemetry-compatible: OTel-format traces interoperate with other OTel clients/tools. [VERIFIED-DOC]

---

## 3. MLflow Prompt Registry

Source: https://docs.databricks.com/aws/en/mlflow3/genai/prompt-version-mgmt/prompt-registry/ [VERIFIED-DOC]

- APIs (all under `mlflow.genai`): `register_prompt()` (create prompt / add immutable version with commit message), `load_prompt()`, `search_prompts()`, `set_prompt_alias()`, `delete_prompt_alias()`, `delete_prompt()`. [VERIFIED-DOC]
- Storage: **Unity Catalog** — prompt name is `catalog.schema.prompt_name`; requires `CREATE FUNCTION`, `EXECUTE`, `MANAGE` on the schema; needs `mlflow[databricks]>=3.1.0`. [VERIFIED-DOC]
- URI scheme: `prompts:/catalog.schema.name/2` (specific version) or `prompts:/catalog.schema.name@production` (**alias**). [VERIFIED-DOC]
- Template variables use **double braces** `{{question}}`; fill at runtime with `prompt.format(question=...)`; `to_single_brace_format()` for LangChain/LlamaIndex compatibility. Templates can be a plain string or a chat-message list (role/content dicts). [VERIFIED-DOC]
- **Aliases** are mutable pointers to immutable versions → promote across environments (`staging` → `production`), A/B tests, instant rollback **without code changes or redeploys**. Best practice: deployed apps load `@alias`, never hard-coded versions. Source: https://docs.databricks.com/aws/en/mlflow3/genai/prompt-version-mgmt/prompt-registry/use-prompts-in-deployed-apps (GCP mirror verified) [VERIFIED-DOC]
- **Why preferred over Git-only**: Git-like versioning + commit messages + rollback, but adds UC access control and audit trails, lineage to experiments/evaluation runs/traces, non-engineer editing via UI, and decouples prompt changes from code deploys. [VERIFIED-DOC]

---

## 4. Agent / Production Monitoring (Beta)

Current product name: **"Production monitoring"** for GenAI apps (Beta) — runs MLflow 3 scorers automatically on production traces.
Sources: https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/production-monitoring ; https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/run-scorer-in-prod [VERIFIED-DOC]

- Two-step pattern for any scorer (built-in judge or `@scorer` custom):
  ```python
  safety_judge = Safety().register(name="my_safety_judge")
  safety_judge = safety_judge.start(sampling_config=ScorerSamplingConfig(sample_rate=0.7))
  ```
  `ScorerSamplingConfig(sample_rate=0..1, filter_string=...)` — `filter_string` uses `mlflow.search_traces()` syntax. [VERIFIED-DOC]
- Scorers are scheduled against an **MLflow experiment**; the monitoring service evaluates a sampled subset of incoming traces and attaches results as **Feedback assessments on each trace**; results visible in the Traces tab + monitoring dashboards after ~15–20 min. [VERIFIED-DOC]
- **Same scorers dev → prod**: identical judges/scorers used in `mlflow.genai.evaluate()` during development are reused for production monitoring → consistent quality bar across the lifecycle. [VERIFIED-DOC]
- Cost lever: sample_rate 1.0 for critical (e.g. Safety), 0.05–0.2 for expensive LLM judges. Limit: max 20 scorers per experiment. Class-based `Scorer` subclasses not supported in prod monitoring; `@scorer` functions must be defined/registered from a Databricks notebook. [VERIFIED-DOC]
- Relationship to inference tables: production monitoring stores traces in Delta tables for long-term retention; alternatively AI Gateway inference tables store request/response payloads and can store MLflow traces for deployed agents. [VERIFIED-DOC]

---

## 5. Inference Tables

Source: https://docs.databricks.com/aws/en/machine-learning/model-serving/inference-tables ; https://docs.databricks.com/aws/en/ai-gateway/inference-tables-serving-endpoints [VERIFIED-DOC]

- Automatically capture **every request and response** to a serving endpoint into a **Delta table in Unity Catalog**. Columns include `request`, `response` (raw JSON payloads), `status_code`, `execution_time_ms` (model time only, excludes network), `databricks_request_id` (+ optional client request id), endpoint/model name and version, UTC date + epoch-ms timestamps, sampling fraction. [VERIFIED-DOC]
- Default naming (legacy): `<catalog>.<schema>.<endpoint-name>_payload`. [VERIFIED-DOC]
- **Two enablement paths**: legacy inference tables (endpoint create/edit config: pick catalog+schema) vs **AI Gateway-enabled inference tables** — Databricks now RECOMMENDS the AI Gateway path for custom models, foundation models, and agents ("Edit AI Gateway" → Enable inference tables; different schema than legacy). Migration = disable legacy, then enable via gateway. [VERIFIED-DOC]
- Behavior: logs land **within ~1 hour**, at-least-once delivery (duplicates possible), payloads > 1 MiB excluded, streaming responses are aggregated. [VERIFIED-DOC]
- Uses: monitoring/drift dashboards, debugging (status codes, latencies), and building retraining/eval corpora by joining with ground-truth labels; also stores MLflow traces for agents. [VERIFIED-DOC]
- Limits: logging stops past 500K files per table; CMK unsupported; pay-per-token FM endpoints not covered by the legacy path (provisioned throughput required there). [VERIFIED-DOC]

---

## 6. AI Gateway — Usage Tracking, Rate Limits, Guardrails

Source: https://docs.databricks.com/aws/en/ai-gateway/ ; https://docs.databricks.com/aws/en/ai-gateway/configure-ai-gateway-endpoints [VERIFIED-DOC]

- **Usage tracking** (checkbox "Enable usage tracking", requires UC): writes to system tables
  - `system.serving.endpoint_usage` — per-request **token counts** (and request metadata);
  - `system.serving.served_entities` — metadata of each served foundation model.
  - Access: account admins. When the model doesn't return token counts, estimated as `(text_length+1)/4`. Optional `usage_context` request param (Map[String,String], ≤10 KiB) for end-user attribution / cost allocation. [VERIFIED-DOC]
- **AI Guardrails**:
  - **Safety** toggle — filters harmful/unsafe content.
  - **PII detection** — modes **None / Block / Mask**: Block rejects the request; Mask redacts detected PII. Applies to input and output, but **output guardrails not supported for embeddings models or streaming**. [VERIFIED-DOC]
- **Rate limits** — QPM (queries/min) or TPM (tokens/min), scopes: **endpoint** (global), **user default**, **individual user**, **service principal**, **user group**. Max 20 rate limits (≤5 group). If both query- and token-based limits exist, the **more restrictive** is enforced. [VERIFIED-DOC]
- **Payload logging** = AI Gateway inference tables (see §5).
- **Fallbacks**: external models only; on `429`/`5XX` the request falls back to the next served entity (max two fallbacks; a 0%-traffic entity can be fallback-only); attempts logged in usage-tracking + payload tables. [VERIFIED-DOC]
- Also: traffic splitting across served entities; works with external model endpoints (OpenAI, Anthropic, etc.), foundation model APIs, and agents. [VERIFIED-DOC]

---

## 7. Cost Control Levers

- **Pay-per-token vs provisioned throughput** (Foundation Model APIs, https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/):
  - Pay-per-token: zero setup, per-token billing — best for getting started, dev/testing, sporadic/low-volume workloads; NOT designed for high-throughput production (rate limits around ~2 QPS for chat models on the shared tier). [VERIFIED-DOC]
  - **Provisioned throughput**: reserved token-per-second bands at a fixed hourly fee — recommended for production workloads needing throughput/performance guarantees, **fine-tuned models**, or compliance/security requirements. [VERIFIED-DOC]
  - Priority pay-per-token ("priority mode") exists for latency-sensitive workloads needing consistent performance without provisioning. [VERIFIED-DOC — search snippet of FM API docs]
- **Model right-sizing**: choose the smallest model adequate for the task — Databricks frames batch/AI Functions value as "choosing the best size model for a given task and only paying for the compute that you use". [SECONDARY — Databricks blog https://www.databricks.com/blog/introducing-simple-fast-and-scalable-batch-llm-inference-mosaic-ai-model-serving]
- **Batch inference with `ai_query` / AI Functions** (https://docs.databricks.com/aws/en/large-language-models/ai-query ; https://docs.databricks.com/aws/en/large-language-models/ai-functions): run LLM inference over whole tables via SQL; serverless batch dynamically allocates resources (no idle compute); for large/production batch jobs Databricks recommends **provisioned throughput endpoints**; some models are batch-optimized (non-optimized models = lower throughput, longer jobs). [VERIFIED-DOC]
- **Prompt/context trimming**: shorter prompts/context = fewer tokens = lower cost on token-billed endpoints (token counting visible per request in `system.serving.endpoint_usage`). [VERIFIED-DOC for the tracking; the lever itself is general practice]
- **LLM-judge cost control**: sample_rate tuning in production monitoring (§4). [VERIFIED-DOC]
- **Billing observability**: `system.billing.usage` — every record attributes usage via `usage_metadata`, `identity_metadata`, `custom_tags`; model serving costs appear under serving SKUs (https://docs.databricks.com/aws/en/admin/system-tables/model-serving-cost ; https://docs.databricks.com/aws/en/admin/usage/system-tables). [VERIFIED-DOC]
- **Budgets + serverless budget/usage policies** (https://docs.databricks.com/aws/en/admin/usage/): budgets + budget alerts track account-wide or filtered (team/project/workspace) spend; serverless usage (budget) policies tag serverless usage per user for attribution via `custom_tags`. [VERIFIED-DOC]
- **AI Gateway rate limits** (QPM/TPM per user/group/endpoint) as a hard cost cap (§6). [VERIFIED-DOC]
- Caching: no dedicated response-cache feature found in current Databricks serving docs (nothing verified as of 2026-08); do not claim a built-in prompt cache on exam answers unless the question references external model providers' own caching.

---

## 8. Governance — PII & Safety

- **AI Gateway guardrails** (§6): Safety filter + **PII detection with None/Block/Mask** on requests and responses — the gateway-level PII control for serving endpoints. [VERIFIED-DOC]
- **Unity Catalog row filters & column masks** (https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/): query-time controls — a row filter is a SQL UDF deciding row visibility; a **column mask** is a SQL UDF transforming column values (classic PII masking for emails, IDs, etc.). Python/Scala logic wrapped by a SQL UDF is allowed. [VERIFIED-DOC]
- **ABAC policies** (GA per Databricks blog 2026; https://docs.databricks.com/aws/en/data-governance/unity-catalog/abac/common-patterns): attach mask/filter policies at catalog/schema level driven by **governed tags** — auto-applies to every matching table/column; recommended for masking at scale. [VERIFIED-DOC; GA announcement blog is SECONDARY]
- Presidio: appears only in community/solution-accelerator material, not as a built-in product feature — for exam purposes the documented PII answers are **AI Gateway PII guardrails** (serving path) and **UC column masks/ABAC** (data path). [SECONDARY]
- Model-side: `Safety` judge/scorer for evaluation + continuous monitoring of harmful outputs (§1/§4). [VERIFIED-DOC]
- Eval-data governance: eval datasets, prompts, and (recommended) production traces all live in Unity Catalog → ACLs, lineage, audit. [VERIFIED-DOC]

---

## Changed Since Older Tutorials (MLflow 2 / Agent Evaluation → MLflow 3)

Source: https://docs.databricks.com/aws/en/mlflow3/genai/agent-eval-migration ; https://docs.databricks.com/aws/en/mlflow3/genai/agent-eval-migration-reference [VERIFIED-DOC]

| Old (MLflow 2.x / `databricks-agents` Agent Evaluation) | New (MLflow 3, `mlflow[databricks]>=3.1`) |
|---|---|
| `mlflow.evaluate(model=..., model_type="databricks-agent", extra_metrics=[...])` | `mlflow.genai.evaluate(predict_fn=..., scorers=[...])` — no `model_type` needed |
| `model=` (logged model URI accepted) | `predict_fn=` (wrap models in a predict function) |
| `extra_metrics=[...]` | `scorers=[...]` |
| `from databricks.agents.evals import metric, judges` | `from mlflow.genai.scorers import scorer` ; `from mlflow.genai import judges` |
| `@metric` decorator | `@scorer` decorator |
| Data columns `request` / `response` / `expected_response` / `retrieved_context` | `inputs` / `outputs` / `expectations` (dict); retrieved context read from the `trace` |
| `judges.correctness()` | `Correctness()` / `judges.is_correct()` |
| `judges.safety()` | `Safety()` / `judges.is_safe()` |
| `judges.groundedness()` | `RetrievalGroundedness()` / `judges.is_grounded()` |
| `judges.relevance_to_query()` | `RelevanceToQuery()` / `judges.is_context_relevant()` |
| `judges.chunk_relevance()` | `RetrievalRelevance()` / `judges.is_context_relevant()` |
| `judges.context_sufficiency()` | `RetrievalSufficiency()` / `judges.is_context_sufficient()` |
| `judges.guideline_adherence()` global / per-row | `Guidelines()` / `ExpectationsGuidelines()` |
| `databricks.agents.review_app` + `review_app.label_schemas` | `mlflow.genai.labeling` + `mlflow.genai.label_schemas` |

Other notable shifts:
- MLflow 3 GenAI eval (with these judges) runs on **Managed MLflow (Databricks)**, not OSS MLflow feature-for-feature. [VERIFIED-DOC]
- Legacy endpoint-config inference tables → **AI Gateway-enabled inference tables** now recommended (different schema). [VERIFIED-DOC]
- Trace storage moving from experiment-only to **UC Delta tables in OpenTelemetry format** (recommended, unlimited). [VERIFIED-DOC]
- Global env-style guardrails/monitoring of MLflow 2 "Lakehouse monitoring for GenAI" → **production monitoring** with registered scorers + `ScorerSamplingConfig`. [VERIFIED-DOC]

---

## Primary source URLs (quick list)

- https://mlflow.org/docs/latest/python_api/mlflow.genai.html
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/evaluate-app
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/concepts/judges/
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/predefined-judge-scorers
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/custom-scorers
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/custom-scorer-reference
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/build-eval-dataset
- https://docs.databricks.com/aws/en/mlflow3/genai/human-feedback/
- https://docs.databricks.com/aws/en/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces
- https://docs.databricks.com/aws/en/mlflow3/genai/tracing/
- https://docs.databricks.com/aws/en/mlflow3/genai/tracing/integrations/
- https://docs.databricks.com/aws/en/mlflow3/genai/prompt-version-mgmt/prompt-registry/
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/production-monitoring
- https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/run-scorer-in-prod
- https://docs.databricks.com/aws/en/machine-learning/model-serving/inference-tables
- https://docs.databricks.com/aws/en/ai-gateway/
- https://docs.databricks.com/aws/en/ai-gateway/configure-ai-gateway-endpoints
- https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/
- https://docs.databricks.com/aws/en/large-language-models/ai-query
- https://docs.databricks.com/aws/en/admin/usage/system-tables
- https://docs.databricks.com/aws/en/admin/usage/
- https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/
- https://docs.databricks.com/aws/en/mlflow3/genai/agent-eval-migration-reference
