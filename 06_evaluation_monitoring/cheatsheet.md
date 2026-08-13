# Domain 6 Cheatsheet — Evaluation & Monitoring (one page)

## Judges: the ground-truth split (memorize cold)
- **NEED expectations:** Correctness · RetrievalSufficiency · ToolCallCorrectness
- **Reference-free:** RelevanceToQuery · RetrievalRelevance · RetrievalGroundedness ·
  Safety · Guidelines (+ ToolCallEfficiency, all session judges)
- Mnemonic: anything judged against an *expected* value needs the answer key.
- Prefer `expected_facts` over `expected_response`. Judge model overridable
  (`Correctness(model="databricks:/...")`).
- Corollary: **monitoring can only run reference-free judges** (live traffic has no
  expectations).

## The API (MLflow 3 — current)
```python
mlflow.genai.evaluate(data, predict_fn, scorers=[...], model_id=...)
# data rows: inputs / outputs / expectations   • predict_fn: one trace per call

@scorer                      # from mlflow.genai.scorers
def check(inputs, outputs, expectations, trace): ...  # args optional
# returns bool | num | str | Feedback(value, rationale) | list[Feedback]
```
**STALE = WRONG:** `mlflow.evaluate(model_type="databricks-agent")`, `extra_metrics`,
`@metric`, `databricks.agents.evals`, request/response/expected_response columns.

## Evaluation vs monitoring
| Evaluation | Monitoring |
|---|---|
| Pre-deploy, curated UC dataset, exhaustive, **gates** releases | Post-deploy, live traces, **sampled**, alerts |
| `mlflow.genai.evaluate` | `Scorer.register(name).start(ScorerSamplingConfig(sample_rate, filter_string))` |
| All judges (labels exist) | Reference-free only; results = Feedback on traces (~15–20 min) |
Same scorers both phases. Max 20 scorers/experiment; class-based Scorers do NOT monitor;
`@scorer` (notebook-defined) works in both. Cost: Safety @1.0, pricey judges @0.05–0.2.

## Datasets & SME truth
- `mlflow.genai.datasets.create_dataset(uc_table_name=...)` → **UC table**;
  `merge_records(dicts | DataFrame | traces)`; ≤20 expectations/record, ≤2,000 rows.
- Failures → tests: `mlflow.search_traces(...)` → `merge_records(traces)`.
- Assessments on traces: **Feedback** = "was it good?" · **Expectation** = ground truth
  (only Expectations feed datasets). Review App = vibe checks + **labeling sessions**
  (label schemas: expectation/feedback; `mlflow.genai.labeling`). `mlflow.log_feedback()`
  for programmatic/user signals.
- **Q10 rule:** SME disagreement → **rubric + calibration** → then evaluate. NEVER
  average · NEVER drop disputed rows · NEVER uncalibrated-LLM-judge-as-truth. (Judge may
  scale truth *after* aligning to calibrated labels, humans audit.)

## Tracing
Trace = one request; spans = steps. `mlflow.langchain.autolog()` covers LangChain+
LangGraph; `mlflow.openai.autolog()` covers FMAPI-via-OpenAI-client; combine freely;
`@mlflow.trace` for custom code. Prod storage: **UC Delta (OTel format), unlimited,
recommended** vs experiment (~100K cap). Debugging agents = read the spans.

## Where is the data? (Gateway + tables)
| Need | Place |
|---|---|
| Per-request **tokens**, user/`usage_context` attribution | `system.serving.endpoint_usage` |
| Served-model metadata | `system.serving.served_entities` |
| Raw **payloads** (audit/debug/eval corpus) | **Inference tables** — UC Delta, ~1h, 1 MiB cap, at-least-once; enable via **AI Gateway** (recommended); also stores agent traces |
| **Dollars**/chargeback | `system.billing.usage` + budgets/alerts |
| Step-by-step execution | MLflow traces |

## AI Gateway control knobs
- **Rate limits:** QPM / TPM; scopes endpoint · user default · user · SP · group;
  max 20 (≤5 group); both set ⇒ more restrictive wins; TPM not for custom models.
- **Guardrails:** Safety toggle; PII None/**Block**/**Mask** in+out (no output guardrails
  for embeddings/streaming).
- **Fallbacks:** external endpoints only, on 429/5xx, max 2, 0%-traffic entity allowed.
- All zero-code endpoint config.

## Cost levers
Right-size model (validate via eval metrics) · **pay-per-token** (sporadic/dev) vs
**provisioned throughput** (sustained prod SLA, fine-tuned models) · trim prompt/context/
top-k · **batch = `ai_query`/AI Functions over the table** (never Python loops on an
online endpoint) · Gateway rate limits as hard caps · judge `sample_rate` · watch
endpoint_usage + billing.usage. No built-in response cache — don't pick it.

## Six lines to carry in
1. Correct/Sufficient/ToolCallCorrect need truth; the rest self-grade.
2. Gate = evaluate (pre-deploy, labeled); watch = registered scorers (sampled, live).
3. Tokens→endpoint_usage · payloads→inference tables · dollars→billing · steps→traces.
4. Disagreeing SMEs: rubric+calibrate — never average/drop/uncalibrated judge.
5. `@scorer` monitors; class Scorer doesn't; Correctness never monitors.
6. Table-shaped inference → `ai_query`; sporadic → PPT; sustained SLA → provisioned.
