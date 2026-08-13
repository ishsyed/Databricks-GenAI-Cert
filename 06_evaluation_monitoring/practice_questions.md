# Domain 6 Practice Questions — Evaluation & Monitoring

Active-recall block: 10 rapid-fire + 5 scenario + 3 A-or-B + 3 why-is-this-wrong +
1 architecture scenario. **All answers are below the separator.** Attempt everything first.

---

## Rapid-fire (10)

1. Name the three built-in judges that REQUIRE ground truth (`expectations`).
2. Write the signature shape of the current MLflow 3 evaluation call.
3. Which decorator defines a custom scorer, and what are its four optional named args?
4. Evaluation datasets created with `mlflow.genai.datasets` are stored as what?
5. In production monitoring, what two calls put a scorer to work on live traces?
6. Which system table holds per-request token counts? Which holds dollar spend?
7. AI Gateway rate limits: name the two units and three of the five scopes.
8. Inference tables: roughly how quickly do rows land, and what's the payload size cap?
9. Which single autolog call traces both LangChain and LangGraph?
10. Assessments come in two types — name them and state which one becomes eval-dataset
    ground truth.

## Scenario questions (5)

11. A team wants to know whether their agent's answers are hallucinating beyond the
    retrieved context, on live production traffic, continuously. Which judge, and why is
    it *possible* to run it in production when Correctness is not?

12. An eval run must distinguish "the retriever failed to fetch the needed facts" from
    "the generator ignored facts that were fetched". The team has SME-written
    `expected_facts`. Which TWO judges, and what does each isolate?

13. A fintech needs every request/response to a deployed agent retained for compliance
    audit, plus per-cost-center usage attribution, with zero application code changes.
    Which two Gateway features?

14. Leadership wants LLM-judge monitoring but the judge bill is 4× the app's own
    inference cost. Two knobs (in the monitoring system itself) to cut judge spend while
    keeping safety coverage total?

15. A team's nightly batch translates 5M product descriptions by calling their chat
    endpoint row-by-row from Python. Name the recommended replacement and two reasons
    it's cheaper/faster.

## A-or-B (3)

16. Check "response contains a valid ISO-8601 date": **A** deterministic `@scorer` or
    **B** `Guidelines("the response must contain a valid date")`?

17. Pre-release quality gate on a labeled dataset: **A** `mlflow.genai.evaluate` or
    **B** registered scorers with `ScorerSamplingConfig`?

18. You need the model's raw JSON request/response payloads from last Tuesday:
    **A** `system.serving.endpoint_usage` or **B** the endpoint's inference table?

## Why is this wrong? (3)

19. "Our SMEs disagree, so we'll use GPT-class LLM-as-judge scores as the ground truth —
    the judge is at least consistent." — why is this wrong?

20. "We registered `Correctness()` as a production monitoring scorer at sample_rate 0.2
    to track factual accuracy of live traffic." — why is this wrong?

21. "To evaluate our new agent we call `mlflow.evaluate(model_type='databricks-agent',
    extra_metrics=[...])` as shown in the tutorial." — why is this wrong?

## Architecture scenario (1)

22. Design the full quality lifecycle for a new customer-facing RAG assistant: (1) week-1
    quality signal with zero labels; (2) SME ground truth without spreadsheets; (3) a CI
    release gate; (4) production oversight with bounded judge cost; (5) a feedback loop
    that turns production failures into permanent regression tests; (6) ops visibility —
    tokens per team and hard caps on a noisy internal consumer. Name the mechanism at
    each step.

---

# Answers

1. **Correctness, RetrievalSufficiency, ToolCallCorrectness.** — Rule: judges defined by
   the word "expected" need expectations; everything else is reference-free.
2. **`mlflow.genai.evaluate(data=..., predict_fn=..., scorers=[...], model_id=...)`** —
   Rule: data + predict_fn + scorers; anything with `model_type=`/`extra_metrics=` is
   the dead API.
3. **`@scorer`** (from `mlflow.genai.scorers`); args **`inputs`, `outputs`,
   `expectations`, `trace`**. — Rule: pick only the args you need; return
   bool/num/str/Feedback/list[Feedback].
4. **Unity Catalog tables** (versioning, lineage, ACLs; records = `inputs` +
   `expectations`). — Rule: eval data is governed data — UC, not CSVs.
5. **`.register(name=...)` then `.start(sampling_config=ScorerSamplingConfig(
   sample_rate=...))`.** — Rule: register→start; results land as Feedback on traces.
6. **Tokens → `system.serving.endpoint_usage`; spend → `system.billing.usage`.** — Rule:
   tokens ≠ dollars ≠ payloads — three different tables.
7. **QPM and TPM**; scopes include **endpoint, user default, specific user, service
   principal, user group** (any three). — Rule: max 20 limits, ≤5 group; both set ⇒ more
   restrictive wins; TPM not for custom models/agents.
8. **~1 hour; 1 MiB** (larger payloads skipped; at-least-once delivery). — Rule:
   inference tables are near-real-time audit, not a live alerting bus.
9. **`mlflow.langchain.autolog()`.** — Rule: one line per library; LangGraph rides the
   LangChain flavor.
10. **Feedback** ("was this good?") and **Expectation** ("what should it be") — only
    **Expectation** becomes ground truth. — Rule: judgments describe outputs;
    expectations define truth.

11. **`RetrievalGroundedness`.** It compares the response to the retrieved context —
    both captured in the trace itself — so no external reference is needed; Correctness
    compares to `expectations`, which live traffic doesn't have. — Rule: reference-free
    judges monitor; ground-truth judges only evaluate.
12. **`RetrievalSufficiency`** — did the retrieved context contain the expected facts?
    (fails ⇒ retriever problem). **`Correctness`** — did the final answer state the
    expected facts? (sufficiency passes but correctness fails ⇒ generator problem). —
    Rule: Sufficiency localizes to retrieval; Correctness to the end answer; together
    they triage the pipeline.
13. **AI Gateway inference tables** (payload retention in a UC Delta table) + **usage
    tracking with `usage_context`** (per-request tokens attributed per cost center in
    `system.serving.endpoint_usage`). — Rule: audit = payloads = inference tables;
    attribution = usage tracking; both are endpoint config, no code.
14. **Lower `sample_rate` on the expensive judges** (e.g. 0.05–0.2) and **keep
    Safety at sample_rate 1.0** (cheap/critical); optionally a cheaper judge `model=`
    override. — Rule: sampling is the monitoring cost lever; criticality sets the rate.
15. **Batch inference with `ai_query` / AI Functions over the table** (single SQL query).
    Cheaper/faster because serverless batch auto-parallelizes with retries and scaling
    and there's no idle online endpoint burning capacity between rows (Databricks-hosted
    `databricks-` endpoints recommended for batch). — Rule: table-shaped work goes to
    `ai_query`, never a Python loop over an online endpoint.

16. **A.** Mechanically checkable ⇒ deterministic code: exact, free, zero variance; a
    judge adds cost and error to a regex-shaped problem. — Rule: if code can check it,
    code checks it.
17. **A.** Gates are pre-deploy, exhaustive, on curated data. Registered scorers are the
    post-deploy sampled path. — Rule: gate = evaluate; watch = monitor.
18. **B.** Inference tables store raw request/response JSON; endpoint_usage stores token
    counts and metadata, no payloads. — Rule: payloads → inference tables.

19. **Consistency is not validity.** An uncalibrated judge gives you stable numbers of
    unknown correctness — there's still no trusted reference to validate it against. The
    fix is rubric + SME calibration first; a judge may then be aligned to those
    calibrated labels and audited by humans. — Rule: LLM judges scale ground truth; they
    never create it.
20. **Correctness requires `expectations`, and live traces have none** — the scorer
    cannot produce a meaningful result in monitoring. Track groundedness/relevance/
    safety live instead, and reserve Correctness for evaluation runs on the labeled
    dataset. — Rule: ground-truth judges don't monitor.
21. **That's the deprecated MLflow 2 / Agent Evaluation API.** Current MLflow 3:
    `mlflow.genai.evaluate(data, predict_fn, scorers)` with `@scorer` custom scorers and
    `inputs`/`outputs`/`expectations` columns. Old tutorials are the trap this domain
    plants. — Rule: `model_type="databricks-agent"`, `extra_metrics`, `@metric` ⇒ wrong
    era, wrong answer.

22. **Lifecycle architecture:**
    1. Zero-label signal → `mlflow.genai.evaluate` over mirrored/sample queries with
       **RelevanceToQuery + RetrievalGroundedness + RetrievalRelevance + Safety**
       (all reference-free).
    2. SME truth → Review App **labeling sessions** with **expectation-type label
       schemas**; labels attach to traces as Expectation assessments.
    3. CI gate → UC-backed dataset (`mlflow.genai.datasets`, `merge_records`) +
       `mlflow.genai.evaluate` with **Correctness + RetrievalSufficiency** (+ Safety);
       thresholds block promotion.
    4. Production oversight → registered scorers: `Safety().register().start(sample_rate
       =1.0)`, `RetrievalGroundedness()` at ~0.1; results as Feedback on traces +
       dashboards.
    5. Feedback loop → `mlflow.search_traces` on flagged traces → labeling session →
       `dataset.merge_records(traces)` → the gate replays the failure forever.
    6. Ops → AI Gateway **usage tracking** (`system.serving.endpoint_usage` +
       `usage_context` per team; `system.billing.usage` for dollars) and **per-principal
       QPM/TPM rate limits** on the noisy consumer; inference tables if payload audit is
       also required.
    — Rule: reference-free first, humans define truth, evaluate gates, monitors sample,
    traces close the loop, Gateway meters and caps.
