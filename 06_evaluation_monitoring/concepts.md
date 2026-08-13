# Domain 6 Concepts — Evaluation & Monitoring

Teaching pattern: CONCEPT → INTUITION → REAL SYSTEM EXAMPLE → DATABRICKS IMPLEMENTATION →
TRADE-OFF → EXAM SCENARIO → WHY OTHER ANSWERS ARE WRONG. Depth markers throughout.
API note up front: this domain is where 2024-era tutorials mislead the most —
`mlflow.evaluate(model_type="databricks-agent")`, `@metric`, `databricks.agents.evals`
are all **replaced** by `mlflow.genai.evaluate`, `@scorer`, `mlflow.genai.scorers`.

---

## §1 Evaluation vs monitoring — the lifecycle split [MUST KNOW]

**CONCEPT.** Same quality questions, two phases:
- **Evaluation** (development / pre-deploy): run the app over a **curated dataset** with
  known inputs (and optionally ground truth), score every row, compare versions, and
  **gate** promotion. Deterministic, repeatable, exhaustive over the dataset.
- **Monitoring** (production / post-deploy): observe **live traffic**, score a **sampled**
  subset continuously, watch trends, and **alert/investigate** regressions. You don't
  control the inputs and usually have no ground truth.

The Databricks design links them: **the same scorers** used in `mlflow.genai.evaluate()`
during development are *registered* to run automatically on production traces — one
quality bar across the lifecycle.

**INTUITION.** Evaluation is the driving test before you get a license; monitoring is the
dashcam and speed alerts afterwards. You can't dashcam your way to a license (no
controlled comparison) and you can't pass-a-test your way out of watching live behaviour
(traffic differs from the test route).

**REAL SYSTEM EXAMPLE.** A docs-QA agent: before each release, CI runs
`mlflow.genai.evaluate` over a 300-example UC dataset with Correctness (ground truth
curated by SMEs) + RetrievalGroundedness; a fail blocks the release. In production, a
registered Safety scorer samples 100% of traces and RelevanceToQuery samples 10%;
a dip pages the team, and the offending traces feed the next eval dataset.

**DATABRICKS IMPLEMENTATION.** Evaluation: `mlflow.genai.evaluate(data, predict_fn,
scorers, model_id)` (§2). Monitoring: `Scorer.register(name=...)` + `.start(
sampling_config=ScorerSamplingConfig(sample_rate=...))` on an MLflow experiment (§6), plus
inference tables / trace tables for the raw data (§7).
Docs: https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/evaluate-app ,
https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/production-monitoring

**TRADE-OFF.** Evaluation gives controlled comparisons but only over what you thought to
test; monitoring covers reality but is reactive, sampled (cost), and reference-free.
Mature loop: monitoring finds failures → failures become eval-dataset rows (traces →
`merge_records`) → evaluation prevents recurrence.

**EXAM SCENARIO.** "A team wants to verify a new prompt doesn't regress answer quality
*before* rolling it out, using their labeled Q&A set." → evaluation:
`mlflow.genai.evaluate` with Correctness over the dataset — not monitoring, not inference
tables.

**WHY OTHER ANSWERS ARE WRONG.** "Enable inference tables and watch" is post-deploy —
the regression would already be live. "Register a production scorer" scores live traffic,
not a pre-release candidate. "A/B test in production" exposes users to the regression the
question asked to prevent.

---

## §2 `mlflow.genai.evaluate()` — the current API [MUST KNOW]

**CONCEPT.** `mlflow.genai.evaluate(data=..., predict_fn=..., scorers=[...],
model_id=...)`:
- `data` — evaluation dataset rows with `inputs` (dict of app parameters), optional
  `outputs`, optional `expectations` (ground truth, e.g. `expected_facts` /
  `expected_response`).
- `predict_fn` — the app under test, called once per row; its return becomes `outputs`;
  must emit a single trace per call (decorate with `@mlflow.trace` if needed); sync or
  async.
- `scorers` — list of `Scorer` objects, built-in or custom.
- `model_id` — optional link to a model/app version.
Returns an evaluation run: per-trace feedback + aggregate metrics in the experiment UI.

```python
import mlflow
from mlflow.genai.scorers import Correctness, RetrievalGroundedness, Guidelines

results = mlflow.genai.evaluate(
    data=eval_dataset,                      # UC-backed dataset or list of dicts
    predict_fn=answer_question,             # your app
    scorers=[Correctness(),                 # needs expectations
             RetrievalGroundedness(),       # reads the trace, no ground truth
             Guidelines(name="tone", guidelines="Professional, no slang")],
)
```

**INTUITION.** It's "pytest for your agent": rows are test cases, `predict_fn` is the
system under test, scorers are assertions (some compare to an expected value — those need
`expectations` — others assert properties like groundedness that need no reference).

**MIGRATION TABLE (stale-API trap).** [MUST KNOW]
| Old (MLflow 2 / Agent Evaluation) | Current (MLflow 3) |
|---|---|
| `mlflow.evaluate(model=..., model_type="databricks-agent", extra_metrics=[...])` | `mlflow.genai.evaluate(data, predict_fn, scorers)` |
| `@metric`, `from databricks.agents.evals import ...` | `@scorer`, `from mlflow.genai.scorers import scorer` |
| columns `request`/`response`/`expected_response`/`retrieved_context` | `inputs`/`outputs`/`expectations` (+ retrieved context read from the **trace**) |
| `judges.correctness()` etc. | `Correctness()` classes / `mlflow.genai.judges.is_correct` callables |
Docs: https://docs.databricks.com/aws/en/mlflow3/genai/agent-eval-migration-reference

**TRADE-OFF.** `predict_fn` runs your real app per row — full-fidelity but costs real LLM
calls; you can instead pass pre-computed `outputs` in `data` (no `predict_fn`) to score
existing responses/traces.

**EXAM SCENARIO.** "Which call evaluates an agent against a dataset with custom scorers in
MLflow 3?" → the one shaped `mlflow.genai.evaluate(data=..., predict_fn=...,
scorers=[...])`.

**WHY OTHER ANSWERS ARE WRONG.** Options with `model_type="databricks-agent"` or
`extra_metrics` are the deprecated MLflow 2 path; options passing scorers to
`mlflow.log_metric` confuse logging with evaluation.

---

## §3 Built-in judges and the ground-truth split [MUST KNOW — highest-yield fact in the domain]

**CONCEPT.** Built-in LLM judges are prebuilt scorers (`from mlflow.genai.scorers import
...`). The exam's favourite fact: **which ones require ground truth (`expectations`)**.

| Judge | Question it answers | Ground truth? |
|---|---|---|
| `RelevanceToQuery` | Does the response address the user's request? | **No** |
| `RetrievalRelevance` | Are retrieved chunks relevant? (reads retriever spans in trace) | **No** |
| `RetrievalGroundedness` | Is the response supported by retrieved context? (anti-hallucination) | **No** |
| `Safety` | Is the response free of harmful content? | **No** |
| `Guidelines` | Does the response meet stated natural-language criteria? | **No** (criteria live in the scorer) |
| `ExpectationsGuidelines` | Per-row criteria | Per-row guidelines in `expectations` |
| `Correctness` | Is the response factually right vs the reference? | **YES** — `expected_response`/`expected_facts` |
| `RetrievalSufficiency` | Does retrieved context contain all facts needed for the expected answer? | **YES** |
| `ToolCallCorrectness` | Did the agent call the expected tools/args? | **YES** |
| `ToolCallEfficiency` | Were tool calls efficient/non-redundant? | No |

Mnemonic: **"Correct, Sufficient, and the Right Tool need the answer key; everything else
grades the paper on its own."** Judges whose definition contains *expected* need
expectations. Also: multi-turn session judges (ConversationCompleteness, UserFrustration,
KnowledgeRetention, …) need no ground truth. Databricks recommends `expected_facts` over a
full `expected_response` — a fact list is easier for SMEs to curate and less brittle.

**INTUITION.** Groundedness compares response ↔ retrieved context (both produced by the
run itself — self-contained). Correctness compares response ↔ *the truth*, which only you
can supply. Sufficiency compares context ↔ *the expected answer* — again needs the truth.
If the comparison target exists inside the trace, no ground truth; if it's the real-world
answer, ground truth.

**REAL SYSTEM EXAMPLE.** Day 1 of a new RAG app, zero labels: run RelevanceToQuery +
RetrievalGroundedness + Safety over sampled real questions — a full quality read with no
labeling effort. Month 2: SMEs have labeled 200 `expected_facts` rows → add Correctness
and RetrievalSufficiency to distinguish "retriever never fetched the fact" from
"generator ignored it".

**DATABRICKS IMPLEMENTATION.** Judge model overridable per scorer, e.g.
`Correctness(model="databricks:/databricks-gpt-5-mini")`. Callable forms exist in
`mlflow.genai.judges` (`is_correct`, `is_grounded`, `is_context_sufficient`, …).
Docs: https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/concepts/judges/ ,
https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/predefined-judge-scorers

**TRADE-OFF.** Reference-free judges scale to any traffic (that's why they can run in
production monitoring) but can't certify factual correctness — a fluent, grounded,
relevant answer can still be wrong if the *retrieved context* was wrong. Ground-truth
judges certify correctness but only where you've paid the labeling cost.

**EXAM SCENARIO.** "A team has NO labeled data. Which THREE built-in judges can they run
today?" → any of RelevanceToQuery / RetrievalRelevance / RetrievalGroundedness / Safety /
Guidelines. Anything named Correctness/Sufficiency/ToolCallCorrectness is eliminated by
the no-labels constraint.

**WHY OTHER ANSWERS ARE WRONG.** Correctness "against the model's own knowledge" isn't a
thing — it judges against supplied expectations only. RetrievalSufficiency without an
expected answer is undefined — sufficiency *for what?*

---

## §4 Custom scorers — `@scorer` and `Feedback` [MUST KNOW]

**CONCEPT.** When built-ins don't cover the criterion, write one:

```python
from mlflow.genai.scorers import scorer
from mlflow.entities import Feedback

@scorer
def has_disclaimer(outputs) -> bool:            # deterministic, code-based
    return "not financial advice" in outputs.lower()

@scorer
def cited_sources(inputs, outputs, trace) -> Feedback:
    n = count_citations(outputs)
    return Feedback(value=n >= 1, rationale=f"{n} citations found")
```

- Signature: any of the optional named args `inputs`, `outputs`, `expectations`, `trace`.
- Returns: `bool` (pass/fail), `int`/`float` (numeric), `str` (categorical), `Feedback`,
  or `list[Feedback]` (multiple named checks from one scorer).
- `Feedback(value=..., rationale=..., metadata=...)` carries the score plus the *why*.
- Class-based `Scorer` subclasses exist for stateful/complex cases — but are **NOT
  supported for production monitoring**; the `@scorer` decorator form (defined in a
  Databricks notebook) works in **both** offline evaluation and production monitoring.

**INTUITION.** Three scorer species, by who judges: **deterministic code** (regex, exact
match, latency thresholds, JSON-schema validity — cheap, objective, zero variance),
**LLM judge** (semantic qualities — scalable but has cost and its own error), **human**
(gold standard — slow, expensive, used to calibrate the other two). A custom `@scorer` is
usually species 1, or a wrapper that prompts a judge for species 2.

**REAL SYSTEM EXAMPLE.** A compliance bot's scorer suite: deterministic — response ends
with the mandated disclaimer, cites ≥1 policy doc, < 2,000 chars; judge — Guidelines
("plain-language, no legal jargon"); ground-truth — Correctness on the labeled subset.
One `evaluate()` call runs all three species.

**DATABRICKS IMPLEMENTATION.** Same scorer object flows to `scorers=[...]` in evaluation
and to `.register().start()` for monitoring.
Docs: https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/custom-scorers ,
https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/custom-scorer-reference

**TRADE-OFF.** Deterministic scorers are free and exact but only measure what's literally
checkable; don't burn LLM-judge tokens on "does the output contain a phone number" —
regex it. Conversely, don't regex "is this professional in tone" — judge it.

**EXAM SCENARIO.** "Score whether responses are valid JSON matching a schema, at minimum
cost." → custom `@scorer` with deterministic code (json.loads + schema check). An LLM
judge for parseability is the overkill distractor.

**WHY OTHER ANSWERS ARE WRONG.** `@metric` — deprecated decorator. A class-based Scorer
"registered for production monitoring" — unsupported combination. Guidelines("output must
be valid JSON") — asks a probabilistic judge to do a deterministic check.

---

## §5 Evaluation datasets, SME feedback, and the Q10 rule [MUST KNOW]

### 5a. Evaluation datasets (`mlflow.genai.datasets`)

**CONCEPT.** Managed eval datasets are **Unity Catalog tables**:
`create_dataset(uc_table_name="cat.schema.eval_set")`, `get_dataset()`, then
`dataset.merge_records(records)` where records come from dicts, DataFrames, **or traces**
(`mlflow.search_traces(filter_string=...)` → `merge_records(traces)` — production
failures become test cases). Schema per record: `inputs` + `expectations` (≤20
expectations/record; dataset ≤2,000 rows; needs `CREATE TABLE` on the schema).
UC-backed ⇒ versioning, lineage, ACLs, sharing for free.
Docs: https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/build-eval-dataset

**INTUITION.** The eval set is a *product asset*, not a CSV on someone's laptop — it
accretes from real traffic (traces), gets governed like data (UC), and is the substrate
ground-truth judges run on.

### 5b. Human feedback: Assessments, Review App, labeling sessions [SHOULD KNOW]

- Human input attaches to **traces** (or spans) as **Assessments**, two types:
  **Feedback** = judgment of the actual output ("was this good?" — from end users, devs,
  SMEs); **Expectation** = ground truth ("what *should* it be") — exportable into eval
  datasets.
- **Review App** = the SME UI: interactive chat ("vibe checks") + systematic **labeling
  sessions** — an MLflow Run bundling selected traces + **label schemas** (the questions:
  type `expectation` or `feedback`; categorical/numeric/free-text widgets), created via
  `mlflow.genai.labeling.create_labeling_session()`, shared as a URL. Labels sync back to
  traces as Assessments.
- `mlflow.log_feedback()` attaches end-user thumbs-up/down or judge outputs to traces
  programmatically.
Docs: https://docs.databricks.com/aws/en/mlflow3/genai/human-feedback/

### 5c. The Q10 rule — inter-rater disagreement [MUST KNOW — official sample]

**CONCEPT.** When multiple SMEs rate the same outputs and disagree wildly, the
*measurement instrument* is broken, not the raters. Correct sequence: **define a clear
rubric → calibrate the SMEs on shared examples → then feed aligned judgments into
`mlflow.genai.evaluate()`** (and only then, optionally, align an LLM judge to the
calibrated labels so it can scale while humans audit samples).

**Never:** (a) **average** the disagreeing scores — launders noise into a stable-looking
but meaningless number; (b) crown an **LLM judge as ground truth uncalibrated** — you've
replaced noisy labels with un-validated ones; (c) **drop disputed cases** — the
hard/ambiguous cases are precisely where the model needs improvement; keeping only
unanimous rows biases the eval set easy.

**INTUITION.** Two referees calling the same play differently means the rulebook is
ambiguous. You fix the rulebook and hold a referees' clinic; you don't average the calls,
fire the referees for a robot with no rulebook, or delete the controversial plays from
the season.

**EXAM SCENARIO.** Verbatim Q10 pattern: four experts, wildly varying weekly ratings,
"evaluation data unreliable" → **rubric + calibration, then evaluate**.

**WHY OTHER ANSWERS ARE WRONG.** Averaging = noise laundering. LLM-judge-as-truth = no
validated reference. Unanimous-only = easy-case bias. (All three are the literal Q10
distractors — memorize them as anti-patterns.)

---

## §6 MLflow Tracing [SHOULD KNOW]

**CONCEPT.** A **trace** = the full execution of one request; **spans** = its steps (LLM
call, retrieval, tool call) with inputs/outputs/latency per step. Instrumentation:
- **Autolog, one line per library:** `mlflow.langchain.autolog()` (covers LangChain AND
  LangGraph), `mlflow.openai.autolog()` (also captures Databricks FMAPI via the OpenAI
  client), plus anthropic/dspy/bedrock/autogen. Multiple autologs combine into one
  cohesive trace.
- **Manual:** `@mlflow.trace` on your own functions.
Production trace storage: **UC Delta tables in OpenTelemetry format (recommended —
unlimited, SQL-queryable, governed)** vs the MLflow experiment (~100K-trace cap). AI
Gateway inference tables can also store traces for deployed agents.

**INTUITION.** Traces are the flight recorder. Aggregate metrics say *that* quality
dropped; the trace says *where* — empty retrieval span? wrong tool args? 8-second
reranker? Every other capability in this domain (judges reading retriever spans, scorers
on traces, labeling sessions, datasets built from traces) consumes traces — tracing is
the substrate.

**EXAM SCENARIO.** "Debug why a LangGraph agent gives wrong answers — see every
intermediate step with the least code." → `mlflow.langchain.autolog()` (one line; covers
LangGraph).

**WHY OTHER ANSWERS ARE WRONG.** print/log statements — no structure, no UI, no span
linkage. Inference tables — request/response payloads at the endpoint boundary, not
intermediate steps (unless traces are enabled). Writing a custom callback handler —
autolog exists; "least code" decides.
Docs: https://docs.databricks.com/aws/en/mlflow3/genai/tracing/

---

## §7 Inference tables [MUST KNOW]

**CONCEPT.** Inference tables automatically capture **every request and response** to a
serving endpoint into a **Delta table in Unity Catalog**. Logged: raw `request`/`response`
JSON, `status_code`, `execution_time_ms` (model time, excludes network),
`databricks_request_id`, endpoint/model name+version, timestamps, sampling fraction.
Behaviour: rows land **within ~1 hour**; at-least-once (dupes possible); payloads >1 MiB
skipped; streaming responses aggregated. Two enablement paths: legacy (endpoint config)
vs **AI Gateway-enabled inference tables — the recommended path** (Edit AI Gateway →
enable; different schema; also stores MLflow traces for agents).

**INTUITION.** The endpoint's black-box recorder: everything in, everything out, as
queryable Delta. It's raw material, not judgement — scorers/dashboards/debugging sit on
top.

**REAL SYSTEM EXAMPLE.** A RAG endpoint misbehaves for one customer: query the inference
table for their requests → see 413-adjacent truncations and a malformed filter in the
payload — diagnosis from data you'd otherwise never have kept. Later, join responses with
CSAT labels to build the next eval dataset.

**USES (exam list).** (1) debugging deployed endpoints (payloads, status codes,
latencies); (2) monitoring/drift dashboards; (3) building eval/retraining corpora by
joining with labels; (4) trace storage for deployed agents.

**TRADE-OFF / LIMITS.** ~1h latency — not a real-time alerting bus; 1 MiB payload cap;
logging stops past 500K files/table; CMK-encrypted storage unsupported; legacy path
doesn't cover pay-per-token FM endpoints (Gateway path does).

**EXAM SCENARIO.** "Team must retain all requests/responses of a deployed RAG endpoint
for audit and later evaluation, with no application code changes." → enable (AI
Gateway) inference tables — capture is automatic at the endpoint.

**WHY OTHER ANSWERS ARE WRONG.** "Add logging code to the app" — code change, and misses
callers that bypass your wrapper. "MLflow autolog in the notebook" — instruments
development sessions, not the serving endpoint. "Usage tracking system tables" — token
counts/metadata only, **no payloads** (the classic swap — see §8).
Docs: https://docs.databricks.com/aws/en/machine-learning/model-serving/inference-tables

---

## §8 AI Gateway — usage tracking, rate limits, guardrails, fallbacks [MUST KNOW / HIGH PRIORITY]

**CONCEPT.** The Gateway is endpoint-level *configuration* adding governance/observability
with no code:
- **Usage tracking** → system tables: `system.serving.endpoint_usage` (**per-request
  token counts** + request metadata; tokens estimated as `(text_length+1)/4` when the
  model doesn't report them) and `system.serving.served_entities` (served-model
  metadata). Account admins query them. Optional `usage_context` (Map[String,String])
  request param for per-end-user/cost-center attribution.
- **Inference tables** (payload logging) → §7.
- **Guardrails** → Safety toggle + PII None/Block/Mask (Domain 5 §2; output guardrails
  not for embeddings/streaming).
- **Rate limits** → **QPM** (queries/min) or **TPM** (tokens/min); scopes: endpoint
  (global), **user default**, **specific user**, **service principal**, **user group**.
  Max 20 limits (≤5 group); TPM unavailable for custom models/agents. Both QPM and TPM
  set ⇒ **the more restrictive wins**.
- **Fallbacks** → **external model endpoints only**; on 429/5xx the request falls to the
  next served entity in order (max 2 fallbacks; a 0%-traffic entity can be
  fallback-only); attempts logged in usage/payload tables. Traffic splitting =
  percentage routing across served entities.
Support matrix: usage tracking / inference tables / guardrails / QPM → all endpoint
types; TPM → not custom; fallbacks + traffic split → external only.

**INTUITION.** Four questions, four features: *how much are we using?* → usage tracking;
*what exactly was said?* → inference tables; *is it safe/leaking?* → guardrails; *can one
team starve everyone / blow the budget?* → rate limits. Plus *what if the provider is
down?* → fallbacks.

**REAL SYSTEM EXAMPLE.** A platform team fronts one GPT-class external endpoint for six
internal apps: per-service-principal TPM limits keep the batch team from starving the
chatbot; endpoint_usage joined with `usage_context` produces monthly per-team chargeback;
PII Mask satisfies security; a 0%-traffic second provider is the fallback for 5xx days.

**TRADE-OFF.** Gateway rate limits are hard caps — protection and a UX cliff (429s) in
one; token *estimation* means limits/costs on non-reporting models are approximate;
fallbacks only help external endpoints (a provisioned-throughput custom model needs a
different HA story).

**EXAM SCENARIO.** "Track token consumption per user and cap a runaway batch job's usage
on a shared endpoint — no app changes." → enable Gateway usage tracking
(`system.serving.endpoint_usage`) + per-user/SP **TPM** rate limits.

**WHY OTHER ANSWERS ARE WRONG.** Inference tables hold payloads — deriving tokens from
raw JSON is DIY when endpoint_usage exists. `system.billing.usage` shows *dollars/DBUs*
by SKU — not per-request tokens per user. "Ask teams to self-limit" is not a control.
Docs: https://docs.databricks.com/aws/en/ai-gateway/ ,
https://docs.databricks.com/aws/en/ai-gateway/configure-ai-gateway-endpoints

---

## §9 Production monitoring (registered scorers) + metrics per scenario [SHOULD KNOW]

### 9a. Production monitoring (Beta)

**CONCEPT.** Run MLflow scorers **automatically on production traces**:

```python
from mlflow.genai.scorers import Safety, ScorerSamplingConfig
safety = Safety().register(name="prod_safety")
safety = safety.start(sampling_config=ScorerSamplingConfig(sample_rate=0.7))
```

Scheduled against an MLflow experiment; the service scores a **sampled** subset of
incoming traces and attaches results as **Feedback assessments on each trace** (UI +
dashboards ~15–20 min later). Same scorers as development ⇒ consistent bar. Constraints:
`sample_rate` 0–1 (+ optional `filter_string` in `search_traces` syntax); **max 20
scorers per experiment**; class-based Scorers unsupported; `@scorer` functions must be
defined/registered from a Databricks notebook. Cost lever: sample 1.0 for cheap/critical
(Safety), 0.05–0.2 for expensive LLM judges.

**EXAM SCENARIO.** "Continuously assess groundedness of a live agent on a budget." →
register `RetrievalGroundedness` with a low `sample_rate` — not re-running
`mlflow.genai.evaluate` on a cron over exports, not 100% scoring.

**WHY OTHER ANSWERS ARE WRONG.** Correctness as a production monitor — live traffic has
no `expectations`; ground-truth judges don't run reference-free (lifecycle + ground-truth
splits combined — a favourite compound trap). Nightly batch `evaluate()` over inference
tables — workable DIY but loses to the managed registered-scorer path on overhead.

### 9b. Choosing metrics per deployment scenario / model size from metrics [SHOULD KNOW]

Map the *deployment goal* to the metric family: customer-facing chat → relevance, safety,
groundedness + latency (TTFT) + CSAT/feedback rate; internal RAG search → retrieval
metrics (RetrievalRelevance/Sufficiency, recall@k) + correctness on the labeled set;
agentic workflows → tool-call correctness/efficiency, task completion, loop/step counts;
batch summarization → throughput, cost/row, guideline adherence. Quantitative
model-selection reading: if a smaller model matches the larger one's quality metrics on
*your* eval set at lower latency/cost — right-size down (the exam frames this as "what do
these metrics imply about model choice"). Quality gap only on complex-reasoning rows →
bigger/architecturally different model; latency SLO breach with flat quality → smaller
model or provisioned throughput, not "more prompt".

---

## §10 Cost control levers [MUST KNOW]

**CONCEPT.** The named levers, and what each trades:

| Lever | Mechanism | Trades |
|---|---|---|
| **Model right-sizing** | Smallest model whose eval metrics clear the bar | Possible quality headroom |
| **Pay-per-token vs provisioned throughput** | PPT: per-token, zero setup — dev/sporadic/low-volume (shared-tier ~2 QPS-class limits, not for high-throughput prod). Provisioned: reserved tokens/sec at hourly fee — production guarantees, fine-tuned models, compliance. Priority PPT exists for latency-sensitive middle ground | Idle-hour cost vs throughput ceilings |
| **Prompt/context trimming** | Fewer input tokens (shorter system prompts, fewer/smaller retrieved chunks, top-k reduction) | Risk of dropping needed context |
| **Batch via `ai_query`/AI Functions** | Whole-table SQL inference, serverless, auto parallelize/retry/scale; one query, no idle endpoint | Not interactive; batch latency |
| **Rate limits (Gateway)** | QPM/TPM hard caps per user/group/SP | 429s when hit |
| **Judge-cost control** | `sample_rate` on monitoring scorers | Coverage of scored traffic |
| **Observability** | `system.serving.endpoint_usage` (tokens), `system.billing.usage` (spend, tagged via `usage_metadata`/`custom_tags`), budgets + alerts | — |

**INTUITION.** Spend = (number of calls) × (tokens per call) × (price per token) — every
lever attacks one factor: rate limits and batching the first, trimming the second,
right-sizing and PPT-vs-provisioned the third. Observability tables tell you which factor
is the problem.

**EXAM SCENARIO.** "Nightly classification of 10M support tickets currently loops over an
online endpoint; cut cost and runtime." → batch `ai_query` (AI Functions) over the table —
serverless batch, one query, no idle online endpoint. (For large production batch,
Databricks-hosted `databricks-` endpoints / provisioned throughput per docs.)

**WHY OTHER ANSWERS ARE WRONG.** "Scale up the online endpoint" pays for interactive
infrastructure to do offline work. "Cache responses" — no built-in serving response
cache to invoke (don't invent one). "Lower temperature to save tokens" — sampling
parameters don't change token *prices* or counts materially — nonsense distractor.
Docs: https://docs.databricks.com/aws/en/large-language-models/ai-query ,
https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/ ,
https://docs.databricks.com/aws/en/admin/system-tables/model-serving-cost
