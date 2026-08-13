# Domain 6 Exam Scenarios — worked, in exam voice

Constraint-first method: find the buried phrase, let it eliminate, then confirm.

---

## Scenario 1 — No labels on day one (ground-truth split)

> A team has just built a RAG assistant over engineering runbooks. They have production
> queries mirrored from the old search tool but **no labeled answers of any kind**. Before
> investing in labeling, they want an automated read on (a) whether responses address the
> question, (b) whether responses are supported by the retrieved chunks, and (c) whether
> retrieval is pulling relevant chunks. Which built-in judges can they use?

**Find the constraint.** "No labeled answers of any kind" — eliminates every
`expectations`-requiring judge.

**Solve.** (a) **RelevanceToQuery**, (b) **RetrievalGroundedness**, (c)
**RetrievalRelevance** — all reference-free; run them via `mlflow.genai.evaluate` with
`predict_fn` over the mirrored queries.

**Why each wrong answer is wrong.**
- *Correctness* — needs `expected_response`/`expected_facts`; nothing to compare against.
- *RetrievalSufficiency* — "does context contain the facts needed for the **expected
  answer**" — undefined without the expected answer.
- *"You must label data before any evaluation"* — false; the reference-free five exist
  precisely for this.

**Reusable rule.** "No ground truth" ⇒ only Relevance*/Groundedness/Safety/Guidelines;
the moment labels exist, add Correctness + RetrievalSufficiency to localize failures
(retriever vs generator).

---

## Scenario 2 — The disagreeing experts (official Q10 pattern)

> Four senior underwriters rate an insurance agent's responses weekly in MLflow. On
> identical responses their 1–5 "acceptability" scores routinely span 1 to 5. The lead
> proposes averaging the four scores into a single label per response so evaluation "can
> proceed with stable numbers". What should the team do instead?

**Find the constraint.** Identical responses, wildly varying scores → the *instrument* is
under-specified, not the raters.

**Solve.** **Write a concrete rubric for "acceptability", calibrate the four underwriters
on shared examples until agreement is acceptable, then feed the aligned labels into
`mlflow.genai.evaluate()`.** Optionally afterwards: align an LLM judge to the calibrated
labels to scale, with human audit sampling.

**Why each wrong answer is wrong.**
- *Average the scores* — a stable-looking number that measures nothing; disagreement is
  signal about the rubric, and averaging destroys it.
- *Replace the SMEs with an LLM judge* — the judge is uncalibrated; you now have
  consistent labels of unknown validity and no ground truth to validate against.
- *Keep only unanimous cases* — biases the eval set toward easy examples; the disputed
  cases are where the model needs work.

**Reusable rule.** Inter-rater disagreement → rubric + calibration FIRST. Never average,
never drop hard cases, never crown an uncalibrated judge.

---

## Scenario 3 — Gate the release (lifecycle + API shape)

> A prompt change is ready for the customer-support agent. Policy: **no change ships
> unless factual accuracy on the 400-example labeled regression set is ≥ 95%** and no
> safety regressions occur. The team uses MLflow 3. What implements the gate?

**Find the constraint.** "Before shipping, on a labeled regression set" → evaluation, not
monitoring; "factual accuracy vs labels" → Correctness; "MLflow 3" → current API only.

**Solve.** CI runs `mlflow.genai.evaluate(data=regression_set, predict_fn=candidate_agent,
scorers=[Correctness(), Safety()])`; promote only if aggregate Correctness ≥ 0.95 and
Safety shows no regression. The regression set lives as a UC-backed
`mlflow.genai.datasets` table with `expectations` (prefer `expected_facts`).

**Why each wrong answer is wrong.**
- *`mlflow.evaluate(model_type="databricks-agent", extra_metrics=[...])`* — deprecated
  MLflow 2 Agent Evaluation API; the stale-API distractor.
- *Deploy, then watch registered scorers* — monitoring is post-deploy; the policy says
  pre-ship, and Correctness can't run on live traffic anyway (no expectations).
- *Manual SME review of every release* — doesn't scale, and the labeled set + judges
  exist precisely to automate the repeatable part.

**Reusable rule.** "Gate before release on labeled data" = `mlflow.genai.evaluate` +
ground-truth judges; monitoring never gates a release.

---

## Scenario 4 — Watch the live agent for cheap (production monitoring)

> A deployed agent serves ~50K requests/day. The team wants **continuous** safety
> screening on **all** traffic and hallucination (groundedness) tracking on a **cost-
> conscious subset**, with results visible on each trace, **without building a batch
> pipeline**. What's the setup?

**Find the constraint.** "Continuous… without building a batch pipeline" → registered
scorers (managed), not scheduled evaluate() jobs. "All traffic" vs "subset" → two
sampling rates.

**Solve.**
```python
Safety().register(name="safety").start(
    sampling_config=ScorerSamplingConfig(sample_rate=1.0))
RetrievalGroundedness().register(name="grounded").start(
    sampling_config=ScorerSamplingConfig(sample_rate=0.1))
```
Results attach as Feedback assessments on traces (~15–20 min), dashboards included.

**Why each wrong answer is wrong.**
- *Nightly job exporting inference tables into `mlflow.genai.evaluate`* — a batch
  pipeline, explicitly excluded; DIY where managed exists.
- *Correctness at sample_rate 0.1* — no expectations on live traffic; ground-truth judges
  can't monitor.
- *Class-based custom Scorer registered for monitoring* — unsupported; only `@scorer`
  functions (notebook-defined) run in production monitoring.

**Reusable rule.** Live continuous scoring = register + start with per-scorer
`sample_rate`; expensive judges get low rates, Safety-critical gets 1.0.

---

## Scenario 5 — "Who is spending, and on what?" (Gateway observability)

> Finance demands per-team cost attribution for a shared external-model endpoint, and
> engineering wants (a) a hard cap on a batch service principal that keeps starving
> interactive users and (b) resilience when the provider returns 5xx. Least-code solution?

**Find the constraint.** Three asks map to three Gateway features; "shared external-model
endpoint" makes fallbacks legal (external-only).

**Solve.** (1) Enable **usage tracking**; query `system.serving.endpoint_usage` (token
counts; pass `usage_context` from each app for team attribution; join
`system.billing.usage` for dollars). (2) **Rate limit** the batch SP — TPM/QPM scoped to
that service principal (more-restrictive wins if both). (3) **Fallbacks**: second served
entity (can be 0% traffic) picked up on 429/5xx, max two.

**Why each wrong answer is wrong.**
- *Parse inference tables to count tokens* — payloads, not token accounting; DIY
  duplicate of endpoint_usage.
- *Ask the batch team to throttle client-side* — not a control; the Gateway cap is.
- *Fallbacks for a provisioned-throughput custom model* — fallbacks are external-model
  endpoints only.

**Reusable rule.** Tokens → endpoint_usage; caps → per-principal rate limits; provider
outages → fallbacks (external only). All endpoint config, zero app code.

---

## Scenario 6 — From incident to test case (traces → dataset)

> Monitoring flags a spike of ungrounded answers about a new product line. The team wants
> those exact failing production interactions to become permanent regression tests with
> SME-provided correct answers. Outline the flow.

**Solve.**
1. `mlflow.search_traces(filter_string=...)` — pull the flagged traces (low groundedness
   Feedback, product-line filter).
2. Create a **labeling session** (`mlflow.genai.labeling.create_labeling_session`) with an
   **expectation-type label schema** ("what should the answer state?"); SMEs label in the
   Review App; labels attach to traces as **Expectation assessments**.
3. `dataset = mlflow.genai.datasets.create_dataset(uc_table_name="cat.qa.regressions")`
   (or `get_dataset`) → `dataset.merge_records(traces)` — inputs + expectations land in
   the UC table.
4. The CI gate (`mlflow.genai.evaluate` with Correctness + RetrievalSufficiency +
   RetrievalGroundedness) now replays the incident on every release.

**Why each wrong answer is wrong.**
- *Copy/paste failures into a CSV* — loses trace linkage, no governance/lineage, bypasses
  the Expectation model that feeds `expectations` cleanly.
- *Feedback-type labels for the correct answers* — Feedback records judgment of the
  actual output; **Expectation** records ground truth; only expectations power
  Correctness.
- *Fix via prompt and move on* — without the regression rows, the failure mode returns.

**Reusable rule.** traces → labeling session (expectation schema) → UC eval dataset
(`merge_records`) → ground-truth judges in CI. Monitoring finds; evaluation prevents
recurrence.

---

## Scenario 7 — The oversized bill (cost levers)

> An internal summarizer uses a frontier-class model on a provisioned-throughput endpoint
> 24/7, though usage is a few hundred requests during business hours. Eval metrics show a
> mid-size model scores within 1% on their summarization eval set. Choose the TWO highest-
> impact cost actions.

**Find the constraint.** "Few hundred requests, business hours only" → provisioned
capacity idles; "mid-size within 1%" → right-sizing is validated by evaluation.

**Solve.** (1) **Right-size** to the mid-size model — the eval set already proves parity.
(2) Move from provisioned throughput to **pay-per-token** — sporadic low volume is
exactly PPT's profile; provisioned is for sustained high-throughput/SLA/fine-tuned needs.

**Why each wrong answer is wrong.**
- *Add a second provisioned endpoint for HA* — increases cost; nothing asked for HA.
- *Trim the prompt* — real lever, but third-order next to paying hourly for idle
  capacity and frontier pricing.
- *Gateway rate limits* — caps abuse; doesn't address the structural mismatch.

**Reusable rule.** Sporadic/low volume → pay-per-token; sustained/SLA/fine-tuned →
provisioned. Right-size whenever eval metrics prove a smaller model clears the bar —
metrics-driven, never vibes-driven.
