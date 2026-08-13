# Domain 6 Decision Guide — Evaluation & Monitoring

Six tables cover the domain. The ground-truth table (Table 1) and the lifecycle table
(Table 3) are the two most-asked facts.

---

## Table 1 — Built-in judges: the ground-truth split [MUST KNOW — memorize cold]

| Needs ground truth (`expectations`) | Reference-free (no ground truth) |
|---|---|
| **Correctness** (vs `expected_response`/`expected_facts`) | **RelevanceToQuery** |
| **RetrievalSufficiency** (context ⊇ facts for expected answer) | **RetrievalRelevance** |
| **ToolCallCorrectness** (vs expected tool calls) | **RetrievalGroundedness** |
| (ExpectationsGuidelines — per-row criteria in expectations) | **Safety** |
| | **Guidelines** (criteria in scorer config) |
| | ToolCallEfficiency, all session/multi-turn judges |

- Mnemonic: judges defined by the word **expected** need expectations. Groundedness
  compares response↔context (both in the trace) — self-contained, no truth needed.
- Corollary: **production monitoring can only run reference-free judges** (live traffic
  has no expectations) — a compound trap the exam loves.
- Prefer `expected_facts` over `expected_response` (easier SME curation).
- USE WHEN "no labeled data" appears: instantly eliminate the left column.

---

## Table 2 — Scorer species selection [MUST KNOW]

| Species | Examples | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|---|
| Deterministic code (`@scorer` returning bool/num/str) | JSON validity, regex/keyword presence, length, latency, exact match | Criterion is mechanically checkable | Criterion is semantic ("helpful", "polite") | Free + exact, but literal-only | "valid JSON", "contains disclaimer", "minimum cost" |
| LLM judge (built-in or Guidelines/custom prompt) | Relevance, groundedness, tone | Semantic quality at scale | Deterministic check (overkill) or uncalibrated stand-in for human truth | Scales cheaply vs judge error + token cost | "assess tone/faithfulness at scale" |
| Human (SME/end-user via Review App, Assessments) | Ground-truth creation, domain correctness, calibration | Building `expectations`; validating judges; disputed/high-stakes cases | Every-request scoring (doesn't scale) | Gold standard vs slow + expensive | "experts", "labeling session", "disagreement" |

Sequence rule: humans define truth (rubric + calibration) → judges scale it → code checks
the mechanical parts. LLM judge may replace repeated human labeling only AFTER alignment
with calibrated human labels.

---

## Table 3 — Evaluation vs monitoring [MUST KNOW]

| | Evaluation | Monitoring |
|---|---|---|
| Phase | Pre-deploy / development | Post-deploy / production |
| Data | Curated dataset (UC table; built from traces/SMEs) | Live traffic traces |
| Coverage | Every row, deterministic re-runs | **Sampled** (`ScorerSamplingConfig(sample_rate=…)`) |
| Ground truth | Available (`expectations`) → all judges usable | Absent → reference-free judges only |
| Purpose | Compare versions, **gate** releases | Trends, **alerts**, incident debugging |
| API | `mlflow.genai.evaluate(data, predict_fn, scorers)` | `Scorer.register(name=…).start(sampling_config=…)` |
| Output | Eval run: aggregate metrics + per-trace feedback | Feedback assessments on live traces + dashboards |
| EXAM CLUE | "before promoting/releasing", "compare prompt A vs B", "labeled set" | "live/production traffic", "continuously", "alert when", "sample" |

Bridge: same scorers both sides; monitoring failures → `search_traces` →
`dataset.merge_records(traces)` → tomorrow's eval set.

---

## Table 4 — "Where is that data recorded?" (Gateway + system tables) [MUST KNOW]

| You need… | Use | NOT |
|---|---|---|
| Per-request **token counts**, request metadata, per-user/`usage_context` attribution | `system.serving.endpoint_usage` (Gateway usage tracking) | inference tables (payloads, no token accounting) |
| Served model/endpoint metadata | `system.serving.served_entities` | — |
| Full **request/response payloads** (audit, debugging, future eval corpus) | **Inference tables** (AI Gateway-enabled path recommended; UC Delta; ~1h; 1 MiB cap) | usage tables (no payloads) |
| **Dollar/DBU spend**, chargeback by tags | `system.billing.usage` (+ budgets & alerts) | endpoint_usage (tokens ≠ dollars) |
| Step-by-step execution of an agent request | MLflow **traces** (UC Delta OTel tables recommended; experiment caps ~100K) | inference tables alone (boundary payloads only, unless traces enabled) |
| Throttle a user/team/SP | Gateway **rate limits** QPM/TPM (20 max, ≤5 group; TPM not for custom; more-restrictive wins) | budgets (report, don't block) |
| Survive provider 429/5xx | Gateway **fallbacks** (external endpoints only, max 2) | rate limits |
| Block/redact PII or unsafe content on the wire | Gateway **guardrails** (Domain 5) | judges (measure, don't enforce) |

---

## Table 5 — SME feedback decisions (official Q10 territory) [MUST KNOW]

| Situation | DO | NEVER |
|---|---|---|
| Raters disagree wildly on identical outputs | Define **rubric** → **calibrate** on shared examples → then use labels in `evaluate()` | Average the scores · use an uncalibrated LLM judge as truth · keep only unanimous cases |
| Need ground truth at scale after calibration | Align an LLM judge to calibrated labels; humans audit samples | Skip the alignment step |
| Need structured SME input on real traffic | Review App **labeling session** over selected traces with **label schemas** (`expectation` type → exportable ground truth; `feedback` type → subjective judgment) | Ad-hoc spreadsheets outside the trace/Assessment model |
| End-user signals | `mlflow.log_feedback()` / Feedback assessments on traces | Treating thumbs-up rate as ground-truth correctness |

Two Assessment types: **Feedback** = "was this good?" · **Expectation** = "what should it
be?" (only Expectations become eval-dataset ground truth).

---

## Table 6 — Cost levers: symptom → lever [MUST KNOW]

| Symptom | Lever | EXAM CLUE |
|---|---|---|
| Big offline workload hitting an online endpoint | Batch `ai_query` / AI Functions over the table (serverless, one query) | "nightly", "10M rows", "loop over endpoint" |
| Paying hourly for idle capacity, low/sporadic volume | Pay-per-token | "dev/testing", "occasional" |
| High steady production volume, throughput/latency guarantees, fine-tuned model | Provisioned throughput | "production SLA", "consistent high traffic", "fine-tuned" |
| Input tokens dominate cost | Trim prompt/context; fewer or smaller retrieved chunks | "long system prompt", "20 chunks per query" |
| Small model would do | Right-size (validate via eval metrics first) | "simple classification with a frontier model" |
| One consumer blowing the budget | Gateway TPM/QPM per user/SP/group | "one team consumes 80%" |
| Judge/monitoring spend too high | Lower `sample_rate` on registered scorers | "monitoring costs" |
| "Where is the money going?" | `system.serving.endpoint_usage` (tokens) + `system.billing.usage` (spend) + budgets/alerts + `usage_context` tags | "attribute cost per team" |

No built-in serving response cache exists — options claiming one are distractors.

---

## Stale-API kill list [MUST KNOW]

Seen in an option ⇒ it is the deprecated world; prefer the current-API option:
`mlflow.evaluate(model_type="databricks-agent")` · `extra_metrics=` · `@metric` ·
`from databricks.agents.evals import …` · `databricks.agents.review_app` ·
data columns `request`/`response`/`expected_response`/`retrieved_context`.
Current: `mlflow.genai.evaluate` · `scorers=` · `@scorer` · `mlflow.genai.scorers` /
`mlflow.genai.labeling` · `inputs`/`outputs`/`expectations` + trace.

## If you only remember six lines

1. Correctness, RetrievalSufficiency, ToolCallCorrectness need ground truth; Relevance*/
   Groundedness/Safety/Guidelines don't.
2. Evaluation = pre-deploy gate on curated data; monitoring = sampled scorers on live
   traces — and monitoring can't run ground-truth judges.
3. Tokens → endpoint_usage; payloads → inference tables; dollars → billing.usage;
   steps → traces.
4. SME disagreement → rubric + calibrate; never average, never drop, never uncalibrated
   judge-as-truth.
5. `@scorer` works in eval AND prod monitoring; class Scorers don't monitor.
6. Batch work → `ai_query` on the table, not loops over an online endpoint.
