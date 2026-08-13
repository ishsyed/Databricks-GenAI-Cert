# Domain 6 — Evaluation & Monitoring (12% of the exam, ~5–6 of 45 questions)

The "how do you know it works — before and after launch" domain. Two big ideas dominate:
(1) the **lifecycle split** — *evaluation* is pre-deploy, on curated data, as a quality
gate; *monitoring* is post-deploy, on sampled live traffic, as an alerting/observability
loop — and (2) the **ground-truth split** among built-in judges (which scorers need
`expectations` and which don't). Add AI Gateway operational features (usage tracking, rate
limits, inference tables) and cost levers, and you have the whole domain. Old tutorials
are a trap here: `mlflow.evaluate(model_type="databricks-agent")` and `@metric` are
**stale** — the current API is `mlflow.genai.evaluate(data, predict_fn, scorers)` with
`@scorer`.

## Objectives covered (Section 6 of the March 2026 exam guide — 10 objectives)

| # | Objective | Where taught |
|---|---|---|
| 6.1 | Infer LLM size/architecture implications from quantitative metrics | `concepts.md` §9 |
| 6.2 | Key metrics per deployment scenario | `concepts.md` §9 |
| 6.3 | Agent evaluation with MLflow scoring + tracing | `concepts.md` §2, §6 |
| 6.4 | Inference logging for a deployed RAG app | `concepts.md` §7 |
| 6.5 | Databricks cost controls | `concepts.md` §10 |
| 6.6 | Inference tables + Agent Monitoring for live endpoints | `concepts.md` §7–8 |
| 6.7 | Which judges require ground truth | `concepts.md` §3 **[MUST KNOW]** |
| 6.8 | AI Gateway: inference tables, usage tables, rate limiting | `concepts.md` §8 **[HIGH PRIORITY]** |
| 6.9 | Custom Scorers | `concepts.md` §4 |
| 6.10 | Incorporating SME feedback | `concepts.md` §5 (official sample Q10 lives here) |

## Files in this folder

| File | What it is | When to use it |
|---|---|---|
| `concepts.md` | Full teaching material, CONCEPT → INTUITION → REAL SYSTEM → DATABRICKS IMPLEMENTATION → TRADE-OFF → EXAM SCENARIO → WHY OTHERS ARE WRONG for each topic | First pass + any weak area |
| `decision_guide.md` | Judge ground-truth table, scorer-type selection, eval-vs-monitoring, Gateway feature picker, cost levers | Second pass; re-read the night before |
| `exam_scenarios.md` | Worked multi-constraint scenarios in exam voice, solved step-by-step | After concepts, before questions |
| `practice_questions.md` | Active-recall block: 10 rapid-fire + 5 scenario + 3 A-vs-B + 3 why-is-this-wrong + 1 architecture (answers below the separator) | Self-test; redo any miss 48h later |
| `cheatsheet.md` | One page. Decision rules only | Final 24 hours |

## How Domain 6 questions are written (from the official samples)

- The judge questions hinge on ONE fact: does the scorer need `expectations`? Options mix
  ground-truth-requiring judges (Correctness, RetrievalSufficiency, ToolCallCorrectness)
  with reference-free ones (RelevanceToQuery, RetrievalRelevance, RetrievalGroundedness,
  Safety, Guidelines). "We have no labeled data" eliminates half the options instantly.
- SME questions replay official Q10: disagreement → **rubric + calibration**; the wrong
  answers are always *average the scores*, *drop disputed cases*, *crown an LLM judge as
  ground truth uncalibrated*.
- Lifecycle questions bury a phase clue: "before promoting to production" → evaluation
  (`mlflow.genai.evaluate` on a curated dataset); "on live traffic / alert when" →
  production monitoring (registered scorers + sampling) / inference tables.
- Gateway/cost questions reward knowing WHICH system table or toggle: token usage →
  `system.serving.endpoint_usage`; per-user throttling → rate limits (QPM/TPM); payload
  capture → inference tables; spend attribution → `system.billing.usage`.
- Stale-API distractors appear: any option with `mlflow.evaluate(model_type=...)`,
  `@metric`, or `databricks.agents.evals` is the old world — treat as wrong when a
  current-API option exists.

## Depth budget for this domain

- [MUST KNOW] — ground-truth split of built-in judges; `mlflow.genai.evaluate(data,
  predict_fn, scorers)` shape; evaluation-vs-monitoring lifecycle; Gateway features and
  their system tables; Q10 SME rule; `@scorer` + `Feedback`; inference-table basics
  (what's logged, ~1h latency, UC Delta).
- [SHOULD KNOW] — eval datasets as UC tables + building from traces; labeling sessions/
  label schemas/Assessments (Feedback vs Expectation); production-monitoring mechanics
  (register → start, `ScorerSamplingConfig`, sample_rate, results as trace Feedback);
  tracing autolog flavors; cost levers incl. pay-per-token vs provisioned throughput;
  rate-limit scopes and the more-restrictive rule.
- [NICE TO KNOW] — expectation limits (20/record, 2,000 rows), 20-scorer cap, trace
  storage in OTel-format Delta tables, `usage_context` attribution, fallback mechanics.
- [OUT OF SCOPE] — classic ML Lakehouse Monitoring metrics; OSS-MLflow-only nuances.

At 12% this is the third-highest-weight domain, and its questions are unusually
memorizable — the ground-truth table alone is worth a question, Q10's rule another.
Target 5/6+.
