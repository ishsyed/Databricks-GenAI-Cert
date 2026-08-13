# Question Bank — Domain 6: Evaluation & Monitoring (36 questions)

Original questions written against the March 2026 exam guide objectives and current MLflow 3 / Databricks docs (see `13_sources/research_mlflow_eval_monitoring.md`). Style follows the official-sample pattern: one buried decisive constraint per scenario; distractors are real techniques mismatched to the constraint.

Objective coverage: LLM-from-metrics Q1–Q3 · key metrics Q4–Q6 · MLflow scoring+tracing Q7–Q10 · inference logging Q11–Q13 · cost controls Q14–Q17 · inference tables + Agent Monitoring Q18–Q20 · ground-truth judges Q21–Q25 · AI Gateway Q26–Q29 · custom Scorers Q30–Q32 · SME feedback Q33–Q35 · eval-vs-monitoring lifecycle Q36. Multi-select: Q5, Q15, Q21, Q25, Q29, Q35.

---

### Q1 [difficulty: medium] [objective: Select LLM size/architecture based on quantitative metrics]
A team runs `mlflow.genai.evaluate()` on a curated eval set for two candidate chat models behind their support assistant. Model L (70B) scores 0.91 on their Correctness pass rate with 1,900 ms median response latency; Model S (8B) scores 0.88 with 420 ms. The product requirement document sets a Correctness floor of 0.85, and the chat UI has a hard 800 ms p95 response budget. Which model should they deploy?

A. Model L, because the highest quality score should always win for a customer-facing assistant
B. Model S, because it satisfies the quality floor and is the only candidate that can meet the latency budget
C. Model L on a provisioned throughput endpoint, which will bring its latency under budget
D. Model S, but fine-tuned on the eval set first to close the 0.03 quality gap

<details><summary>Answer</summary>

**Correct:** B

**Why:** The buried constraints are the 0.85 quality *floor* (not "maximize quality") and the 800 ms p95 budget. Both models clear the floor; only S clears the budget. Quantitative metric selection means satisfying every stated constraint, then optimizing — a 70B model at ~1,900 ms median cannot meet an 800 ms p95.

**Distractors:**
- A: maximizes a metric that only has a floor requirement while violating the hard latency constraint.
- C: provisioned throughput guarantees *throughput/capacity*, it does not make a 70B model generate tokens ~4× faster per request.
- D: fine-tuning on the eval set contaminates the measurement (you can no longer trust the 0.85 floor), and the gap didn't need closing — 0.88 already passes.

**Decision rule:** Treat quality thresholds as floors and latency budgets as hard constraints; pick the smallest/fastest model that satisfies all of them.
</details>

### Q2 [difficulty: easy] [objective: Select LLM size/architecture based on quantitative metrics]
An engineer proposes replacing the 70B general-purpose LLM behind a document-classification app with an 8B model to cut serving cost. Which quantitative evidence BEST justifies making the switch?

A. The 8B model ranks within 2 points of the 70B model on a public general-knowledge leaderboard
B. The 8B model has 88% fewer parameters, so it is guaranteed to be cheaper at comparable quality
C. On the team's task-specific evaluation dataset, the 8B model's scorer metrics meet or exceed the app's quality thresholds
D. The 8B model's context window is large enough to hold the longest input document

<details><summary>Answer</summary>

**Correct:** C

**Why:** Model right-sizing decisions must be grounded in metrics from the application's own evaluation dataset and scorers — the only measurement that reflects the deployed task. General benchmarks and parameter counts do not predict task-level adequacy.

**Distractors:**
- A: leaderboard proximity on generic benchmarks routinely fails to transfer to a specific task/domain.
- B: parameter count predicts cost, not quality — "guaranteed comparable quality" is exactly the unproven claim.
- D: context length is a necessary precondition, not evidence of output quality.

**Decision rule:** Downsize only when task-specific eval metrics show the smaller model clears the app's quality bar.
</details>

### Q3 [difficulty: hard] [objective: Select LLM size/architecture based on quantitative metrics]
A nightly batch pipeline summarizes call transcripts. The team's eval run produced:

| Model | Guidelines pass rate | Throughput (tok/s, batch) | Relative cost/1M tokens |
|---|---|---|---|
| W (70B) | 0.95 | 400 | 8× |
| X (32B) | 0.93 | 900 | 4× |
| Y (8B) | 0.90 | 2,600 | 1× |
| Z (3B) | 0.81 | 4,100 | 0.5× |

The business requires at least a 0.88 pass rate; because the job is offline, per-request latency is irrelevant, and the team is explicitly optimizing spend on the batch job. Which model should they choose?

A. Model W
B. Model X
C. Model Y
D. Model Z

<details><summary>Answer</summary>

**Correct:** C

**Why:** The decisive constraints are the 0.88 quality floor plus "offline, optimize spend." Z fails the floor (0.81). Among the passing models, Y is cheapest and highest-throughput — W's and X's extra quality is unpurchased headroom above a floor.

**Distractors:**
- A: pays 8× for quality above a floor that Y already satisfies.
- B: same error at 4× — still overspending on unneeded quality margin.
- D: the cheapest model is the trap; it misses the stated quality floor.

**Decision rule:** In batch scenarios with a quality floor, eliminate everything below the floor, then pick the cheapest/fastest survivor.
</details>

### Q4 [difficulty: medium] [objective: Identify key metrics for a given deployment scenario]
An insurance company is deploying a public-facing policy chatbot. Legal has stated that the top deployment risk is the bot producing harmful content or advice that strays from approved policy language; traffic volume is modest. Which metrics should anchor their production monitoring?

A. Token throughput and GPU utilization of the serving endpoint
B. Safety pass rate and Guidelines adherence rate on sampled live traces
C. Retrieval recall@k measured weekly against the offline benchmark set
D. Cost per request from the usage system tables

<details><summary>Answer</summary>

**Correct:** B

**Why:** The buried constraint is the stated top risk: harmful or off-policy responses. The `Safety` judge and a `Guidelines` scorer encoding the approved-language rules measure exactly that risk, and both run on live traces without ground truth.

**Distractors:**
- A: infrastructure metrics — irrelevant when the stated risk is content, and volume is modest.
- C: a real retrieval metric, but offline recall doesn't detect harmful/off-policy *responses* in production.
- D: cost is real but was never the stated risk.

**Decision rule:** Anchor monitoring metrics to the scenario's stated top risk, not to generically useful metrics.
</details>

### Q5 [difficulty: medium] [objective: Identify key metrics for a given deployment scenario]
Users of a deployed RAG knowledge assistant complain that answers "sound confident but are made up." The team has no labeled ground-truth answers yet. Which TWO built-in judges most directly diagnose this problem on their traces? (Choose TWO)

A. RetrievalGroundedness
B. Correctness
C. RetrievalRelevance
D. RetrievalSufficiency
E. Safety

<details><summary>Answer</summary>

**Correct:** A, C

**Why:** "Made up" answers = hallucination. `RetrievalGroundedness` checks whether the response is supported by the retrieved context (the direct hallucination signal), and `RetrievalRelevance` checks whether retrieval surfaced context relevant to the query (a common upstream cause). Neither requires ground truth — decisive given "no labeled ground-truth answers yet."

**Distractors:**
- B: Correctness is the right *concept* but requires `expectations` (expected_response/expected_facts) the team doesn't have.
- D: RetrievalSufficiency also requires ground-truth expectations — unavailable here.
- E: Safety detects harmful content, not fabrication.

**Decision rule:** Hallucination triage without labels ⇒ groundedness + retrieval-relevance judges; Correctness/Sufficiency wait until ground truth exists.
</details>

### Q6 [difficulty: easy] [objective: Identify key metrics for a given deployment scenario]
A company runs two GenAI workloads: (1) an interactive customer chat assistant and (2) a nightly `ai_query` batch job enriching millions of rows. Which pairing correctly matches each workload with its most important operational metric?

A. Chat: total tokens processed per night · Batch: p95 response latency
B. Chat: p95 response latency · Batch: throughput and cost per processed row
C. Chat: GPU memory utilization · Batch: time-to-first-token
D. Both: queries per minute, since QPM governs all serving workloads

<details><summary>Answer</summary>

**Correct:** B

**Why:** Interactive users feel tail latency, so p95/p99 response time is the key serving metric; a batch job has no user waiting per request — what matters is total throughput and cost to finish the job.

**Distractors:**
- A: exactly inverted.
- C: GPU memory is an infra detail, and time-to-first-token is meaningless for offline batch.
- D: QPM is a rate-limit knob, not the primary success metric for either workload.

**Decision rule:** Interactive ⇒ tail latency; batch ⇒ throughput + total cost. Never swap the two.
</details>

### Q7 [difficulty: easy] [objective: Evaluate agents using MLflow scoring and tracing]
A team is modernizing a 2024-era notebook that calls `mlflow.evaluate(model=agent_uri, model_type="databricks-agent", extra_metrics=[...])`. What is the current MLflow 3 equivalent?

A. `mlflow.evaluate(model_type="genai")` with the same arguments
B. `mlflow.genai.evaluate(data=eval_data, predict_fn=my_app_fn, scorers=[...])`
C. `mlflow.genai.evaluate(endpoint="agents/my-agent", metrics=[...])`
D. `databricks.agents.evals.evaluate(model=agent_uri, judges=[...])`

<details><summary>Answer</summary>

**Correct:** B

**Why:** MLflow 3 replaced the `model_type="databricks-agent"` flow with `mlflow.genai.evaluate()`: `model=` became `predict_fn=` (a callable executed per dataset row), `extra_metrics=` became `scorers=`, and no model_type is needed.

**Distractors:**
- A: `model_type="genai"` does not exist; the model_type mechanism was retired for GenAI eval.
- C: evaluation drives a `predict_fn`, not an endpoint name parameter.
- D: `databricks.agents.evals` is the deprecated pre-MLflow-3 package the migration moves away from.

**Decision rule:** Current agent eval = `mlflow.genai.evaluate(data, predict_fn, scorers)`; any `model_type=` or `extra_metrics=` answer is stale.
</details>

### Q8 [difficulty: medium] [objective: Evaluate agents using MLflow scoring and tracing]
An engineer passes a plain Python function wrapping a multi-step LangGraph agent as `predict_fn` to `mlflow.genai.evaluate()`. Scorers that only read inputs/outputs work, but trace-based judges see no retrieval or tool-call steps. What should the engineer do?

A. Instrument the function — enable `mlflow.langchain.autolog()` and/or decorate it with `@mlflow.trace` — so each call emits a single trace containing the intermediate spans
B. Switch the trace-based judges to their callable `mlflow.genai.judges` equivalents, which do not need traces
C. Add a `retrieved_context` column to the evaluation dataset so judges can read the chunks from data instead
D. Re-run the evaluation with `model_id` set so results link to the agent version

<details><summary>Answer</summary>

**Correct:** A

**Why:** `predict_fn` must emit a single trace per call, and trace-based judges (e.g. RetrievalGroundedness, RetrievalRelevance) read retriever/tool spans from that trace. `mlflow.langchain.autolog()` covers LangChain and LangGraph; `@mlflow.trace` instruments custom steps. Without instrumentation the trace has no spans to judge.

**Distractors:**
- B: the judge callables assess the same evidence — they don't remove the need for span data.
- C: MLflow 3 reads retrieved context from the trace, not from a legacy `retrieved_context` data column.
- D: `model_id` links results to a version for comparison; it adds no spans.

**Decision rule:** Trace-based judges need instrumented spans — autolog the framework or decorate with `@mlflow.trace` before blaming the judge.
</details>

### Q9 [difficulty: medium] [objective: Evaluate agents using MLflow scoring and tracing]
A data scientist tries to score a static table of (question, final_answer) pairs exported from an old system, using `RetrievalRelevance` in `mlflow.genai.evaluate()`. The scorer cannot produce results. Why?

A. RetrievalRelevance requires ground-truth expectations, which the table lacks
B. RetrievalRelevance evaluates retriever spans inside a trace, and static input/output pairs contain no trace of the retrieval step
C. RetrievalRelevance only runs in production monitoring, not offline evaluation
D. The table exceeds the 2,000-row evaluation dataset limit

<details><summary>Answer</summary>

**Correct:** B

**Why:** `RetrievalRelevance` judges whether the *retrieved chunks* were relevant to the request — its input is the trace's retriever spans. A table of finished question/answer pairs never executed retrieval under tracing, so there is nothing to assess.

**Distractors:**
- A: RetrievalRelevance is one of the no-ground-truth judges; expectations are not its problem.
- C: built-in judges run in both offline eval and monitoring.
- D: the 2,000-row dataset limit is real but unrelated and not stated to be exceeded.

**Decision rule:** Judges whose evidence is intermediate steps (retrieval, tool calls) consume traces; input/output-only data can only feed input/output-only judges.
</details>

### Q10 [difficulty: hard] [objective: Evaluate agents using MLflow scoring and tracing]
A team wants a regression-eval dataset built from real production failures of their deployed agent, with SME-provided expected facts, governed and shareable across workspaces via standard permissions. Which approach matches current MLflow 3 practice?

A. Export failing requests to a CSV in DBFS and pass its path to `mlflow.genai.evaluate()`
B. Use `mlflow.search_traces()` to select the failing traces, `mlflow.genai.datasets.create_dataset(uc_table_name=...)`, then `merge_records()` the traces and add SME expectations
C. Point `mlflow.genai.evaluate()` directly at the endpoint's inference table, since it already contains every request and response
D. Store the examples as artifacts on an MLflow experiment run and reference the run ID during evaluation

<details><summary>Answer</summary>

**Correct:** B

**Why:** The buried constraint is "governed and shareable via standard permissions" — evaluation datasets are Unity Catalog tables (`create_dataset(uc_table_name=...)`), giving ACLs, lineage, and versioning. `search_traces()` filters the production failures and `merge_records()` ingests them; SME `expectations` (expected facts) make the set usable by ground-truth judges.

**Distractors:**
- A: a DBFS CSV has no UC governance, lineage, or expectations schema.
- C: inference tables are raw request/response logs — no curation, no expectations, not an eval-dataset abstraction.
- D: experiment artifacts aren't governed UC data and aren't the dataset API.

**Decision rule:** "Curated + governed eval data" ⇒ `mlflow.genai.datasets` on a UC table, built from `search_traces` + `merge_records`, enriched with expectations.
</details>

### Q11 [difficulty: medium] [objective: Set up inference logging for a deployed RAG application]
A team is deploying a new RAG agent to Mosaic AI Model Serving and must capture every request and response into a governed Delta table for later analysis. The platform team mandates the currently recommended enablement path for new agent endpoints. What should they configure?

A. Legacy inference tables in the endpoint configuration, selecting a catalog and schema
B. AI Gateway–enabled inference tables on the endpoint
C. A Structured Streaming job in the agent code that appends each payload to a Delta table
D. `mlflow.log_feedback()` calls inside the agent to persist each request

<details><summary>Answer</summary>

**Correct:** B

**Why:** The decisive phrase is "currently recommended path": Databricks now recommends enabling inference tables through the AI Gateway for custom models, foundation models, and agents. Requests/responses land automatically in a UC Delta table (and MLflow traces can be stored for agents), with no application code.

**Distractors:**
- A: the legacy endpoint-config path still exists but is the superseded option (and doesn't cover pay-per-token FM endpoints).
- C: hand-rolled logging inside the agent duplicates a managed capability and adds failure modes.
- D: `log_feedback` attaches assessments to traces; it is not request/response payload logging.

**Decision rule:** "Log requests/responses for a served model, recommended path" ⇒ AI Gateway inference tables; never hand-roll what the gateway provides.
</details>

### Q12 [difficulty: medium] [objective: Set up inference logging for a deployed RAG application]
A deployed RAG agent gives occasional wrong answers in production. The on-call engineer opens the endpoint's payload logs but sees only raw request and response JSON — not which documents were retrieved for each failing request. What gives the team per-request visibility into the retrieval step?

A. Increase the payload logging sampling fraction to 100%
B. Production MLflow tracing — persist the agent's traces (retriever spans included), e.g. to UC Delta tables or via the gateway's trace storage for agents
C. Join the payload table to the vector search index on the request timestamp
D. Enable usage tracking so `system.serving.endpoint_usage` records the retrieval details

<details><summary>Answer</summary>

**Correct:** B

**Why:** Intermediate steps live in MLflow traces: a trace decomposes each request into spans (retrieval, LLM call, tools) with their inputs/outputs. Stored in UC Delta tables (OpenTelemetry format, recommended) or in gateway inference tables for deployed agents, traces show exactly which chunks were retrieved per failing request.

**Distractors:**
- A: more of the same raw payloads still contains no intermediate spans.
- C: a timestamp join can't reconstruct which chunks a past query returned.
- D: usage tables record token counts and request metadata, not retrieval internals.

**Decision rule:** Payload logs answer "what went in/out"; traces answer "what happened in between." Debugging retrieval ⇒ traces.
</details>

### Q13 [difficulty: easy] [objective: Set up inference logging for a deployed RAG application]
Forty-five minutes after load-testing a serving endpoint with inference tables enabled, an analyst finds the payload table missing recent rows and containing a few duplicated requests. What is the correct interpretation?

A. The endpoint is dropping traffic and the duplicates indicate a retry storm; file an incident
B. This is expected behavior: logs are delivered within about an hour with at-least-once semantics, so consumers should tolerate lag and de-duplicate (e.g., on `databricks_request_id`)
C. The table hit its file limit and logging has permanently stopped
D. Duplicates mean the endpoint served the same response twice and users were double-billed

<details><summary>Answer</summary>

**Correct:** B

**Why:** Inference-table delivery is asynchronous (typically under ~1 hour) and at-least-once, so both lag and occasional duplicates are documented behavior; `databricks_request_id` supports de-duplication.

**Distractors:**
- A: no serving fault is in evidence — the logging pipeline's semantics explain both symptoms.
- C: the 500K-file limit is real but there's no evidence of it, and it wouldn't explain duplicates.
- D: log duplication is a delivery artifact, unrelated to serving or billing.

**Decision rule:** Inference tables = eventually consistent, at-least-once; design consumers for lag + dedupe rather than treating either as an outage.
</details>

### Q14 [difficulty: medium] [objective: Apply Databricks cost controls]
An internal pilot assistant will serve roughly 200 requests per day in irregular bursts from a small user group. There are no throughput guarantees or fine-tuned models involved, and the team wants the lowest-cost, lowest-setup way to call a foundation model. Which serving option fits?

A. A provisioned throughput endpoint sized for peak burst traffic
B. Pay-per-token Foundation Model APIs
C. A GPU-backed custom model serving endpoint running the open-weights model
D. Reserving provisioned throughput now to lock in capacity for future production scale

<details><summary>Answer</summary>

**Correct:** B

**Why:** The buried constraints are sporadic low volume, no throughput guarantees, and no fine-tuned model — the exact profile pay-per-token serves: zero setup, billing only for tokens used, no idle capacity.

**Distractors:**
- A: a fixed hourly fee for capacity that sits idle between bursts — the opposite of the cost goal.
- C: self-hosting on GPUs maximizes setup and idle cost for 200 requests/day.
- D: paying for hypothetical future scale is premature capacity planning, not a cost control.

**Decision rule:** Sporadic/dev/low-volume ⇒ pay-per-token; provisioned throughput is for production throughput guarantees, fine-tuned models, or compliance needs.
</details>

### Q15 [difficulty: medium] [objective: Apply Databricks cost controls]
A pipeline classifies 40 million support tickets nightly by looping over rows and calling a large chat model on a real-time endpoint. Finance flags the job's cost. Offline eval shows a much smaller model meets the required accuracy. Which TWO changes most directly cut the job's cost? (Choose TWO)

A. Rewrite the loop as batch inference with `ai_query()` over the table, backed by an endpoint suited to large batch jobs
B. Switch to the smaller model that meets the accuracy requirement
C. Raise the endpoint's QPM rate limit so the job finishes faster
D. Enable inference tables on the endpoint to record every request
E. Increase `max_tokens` so each response completes in one call

<details><summary>Answer</summary>

**Correct:** A, B

**Why:** The two independent cost levers are (1) the execution pattern — `ai_query`/AI Functions batch inference over the whole table with serverless resource allocation (Databricks recommends provisioned throughput for large production batch), eliminating the per-request loop — and (2) model right-sizing, since eval already proved the smaller model meets the accuracy floor.

**Distractors:**
- C: a rate limit caps traffic; raising it changes completion time, not the per-token bill.
- D: inference tables add observability (and storage), reducing nothing.
- E: raising max_tokens can only increase tokens billed.

**Decision rule:** Batch LLM cost = (right-sized model) × (batch execution path); rate limits and logging are control/observability knobs, not cost reducers.
</details>

### Q16 [difficulty: medium] [objective: Apply Databricks cost controls]
Production monitoring on a high-traffic agent runs four LLM judges on 100% of traces, and the judge spend now rivals the serving spend. Compliance requires that every single response still be checked for harmful content. What should the team change?

A. Disable production monitoring and re-run `mlflow.genai.evaluate()` on a weekly sample instead
B. Keep the Safety scorer at `sample_rate=1.0` and lower the other judges' `ScorerSamplingConfig` sample rates (e.g., to 0.05–0.2)
C. Replace all four judges with a single cheaper judge model at 100% sampling
D. Move the judges into the agent code so they run inline with each request

<details><summary>Answer</summary>

**Correct:** B

**Why:** The buried constraint is "every response checked for harmful content" — Safety must stay at 1.0. Per-scorer `ScorerSamplingConfig(sample_rate=...)` is the documented cost lever: full sampling for critical scorers, 0.05–0.2 for expensive quality judges.

**Distractors:**
- A: abandons continuous monitoring and breaks the 100%-safety-coverage requirement between runs.
- C: cheaper judge models are a real lever but this option keeps 4×-coverage cost shape and degrades all checks including the compliance-critical one.
- D: inline judging adds latency and cost to every user request — the most expensive placement possible.

**Decision rule:** Monitoring cost control = per-scorer sampling rates; pin compliance-critical scorers at 1.0 and sample the rest.
</details>

### Q17 [difficulty: hard] [objective: Apply Databricks cost controls]
`system.serving.endpoint_usage` shows a RAG endpoint's input tokens run 25× its output tokens. The retriever is configured with `top_k=20` and injects full documents into the prompt; answer quality metrics are comfortably above target. The team must cut token spend without changing the serving model. What is the best lever?

A. Trim the context: reduce `top_k` and pass concise chunks instead of full documents, monitoring quality metrics for regression
B. Switch the embedding model to one with fewer dimensions to shrink the vectors
C. Add a TPM rate limit on the endpoint so monthly token spend cannot exceed budget
D. Move the endpoint to provisioned throughput to get a lower effective per-token price

<details><summary>Answer</summary>

**Correct:** A

**Why:** The usage table pinpoints the cost driver: prompt (input) tokens dominated by over-stuffed retrieval context. Context trimming — fewer retrieved items, tighter chunks — directly cuts billed input tokens, and the quality headroom ("comfortably above target") is the buried license to spend some of it.

**Distractors:**
- B: embedding dimensions affect vector storage and ANN search cost, not the LLM's billed prompt tokens.
- C: a TPM limit caps spend by throttling/rejecting traffic — it degrades service rather than reducing tokens per request.
- D: changes the billing model and requires capacity commitment; the waste (25× input tokens) remains.

**Decision rule:** When usage tables show input-token domination in RAG, the lever is context trimming (top_k, chunk size); rate limits cap, they don't economize.
</details>

### Q18 [difficulty: medium] [objective: Use inference tables and Agent Monitoring for live endpoints]
A team wants continuous quality checks on a live agent endpoint with minimal operational overhead: judge a sample of real traffic and surface the results alongside each trace, without building a scheduled pipeline. What is the Databricks-native setup?

A. A nightly job that reads the inference table and calls `mlflow.genai.evaluate()` on new rows
B. Register scorers on the experiment and start them with a `ScorerSamplingConfig` — e.g. `Safety().register(name=...).start(sampling_config=ScorerSamplingConfig(sample_rate=0.3))` — so the monitoring service attaches results as Feedback assessments on sampled traces
C. Stream the inference table into a DLT pipeline that calls the judges via `ai_query`
D. Add a callback in the agent that scores its own response before returning it

<details><summary>Answer</summary>

**Correct:** B

**Why:** The buried constraint is "minimal operational overhead… without building a scheduled pipeline." Production monitoring (Agent Monitoring) is the managed service for exactly this: register + start scorers with a sampling config, and it evaluates sampled incoming traces automatically, attaching results as Feedback assessments visible in the Traces tab and dashboards (~15–20 min).

**Distractors:**
- A: a valid DIY pattern, but it is the scheduled pipeline the scenario forbids, with batch delay and no automatic trace-level attachment.
- C: even more custom infrastructure to own.
- D: self-scoring inline adds latency/cost to every request and mixes evaluation into serving code.

**Decision rule:** "Continuous judging of live traffic, managed" ⇒ register + start scorers with ScorerSamplingConfig; any hand-built job is the maintenance trap.
</details>

### Q19 [difficulty: easy] [objective: Use inference tables and Agent Monitoring for live endpoints]
Before launch, a team gated their agent with `mlflow.genai.evaluate()` using RetrievalGroundedness and a custom guidelines scorer. For production, a teammate proposes designing a brand-new, different set of monitoring metrics "since production is a different environment." What is the recommended practice?

A. Agree — offline metrics are invalid on live traffic, so monitoring needs its own metric family
B. Reuse the same scorers from development in production monitoring so the quality bar stays consistent across the lifecycle
C. Use only infrastructure metrics in production, since quality was already proven pre-deploy
D. Use only end-user thumbs-up/down in production, as real feedback supersedes judges

<details><summary>Answer</summary>

**Correct:** B

**Why:** MLflow 3's design point is that the identical judges/scorers run in both `mlflow.genai.evaluate()` (pre-deploy) and production monitoring (post-deploy) — same definitions, same thresholds, so a regression in production is measured on the same scale that gated the release.

**Distractors:**
- A: inventing a second metric family makes dev and prod results incomparable.
- C: quality drifts with real traffic; pre-deploy proof doesn't persist on its own.
- D: user feedback is a valuable complementary signal, sparse and biased on its own.

**Decision rule:** Same scorers dev → prod; evaluation and monitoring differ in *when and on what data* they run, not in the metrics.
</details>

### Q20 [difficulty: easy] [objective: Use inference tables and Agent Monitoring for live endpoints]
Which custom scorer implementation can be scheduled for production monitoring of a live endpoint?

A. A function decorated with `@scorer`, defined and registered from a Databricks notebook
B. A class-based `Scorer` subclass with Pydantic state
C. Any Python callable, as monitoring imposes no restrictions
D. Only built-in judges — custom scorers are offline-evaluation-only

<details><summary>Answer</summary>

**Correct:** A

**Why:** Production monitoring supports built-in judges and `@scorer`-decorated functions defined/registered from a Databricks notebook (serialization requirement). Class-based `Scorer` subclasses are explicitly not supported for monitoring, and experiments cap at 20 scheduled scorers.

**Distractors:**
- B: works in offline evaluation only; unsupported in prod monitoring.
- C: the serialization/registration constraints are real.
- D: too restrictive — custom `@scorer` functions do run in monitoring.

**Decision rule:** Prod monitoring custom scorer ⇒ `@scorer` function from a notebook; class-based Scorer stays offline.
</details>

### Q21 [difficulty: easy] [objective: Identify judges that require ground truth]
Which TWO built-in judges require ground-truth `expectations` (such as `expected_response` or `expected_facts`) in the evaluation dataset? (Choose TWO)

A. Correctness
B. RetrievalSufficiency
C. RetrievalGroundedness
D. Safety
E. RelevanceToQuery

<details><summary>Answer</summary>

**Correct:** A, B

**Why:** `Correctness` compares the response against provided ground truth, and `RetrievalSufficiency` checks whether the retrieved context contains the facts needed for the *expected* answer — both are undefined without `expectations`. (`ToolCallCorrectness` is the third ground-truth judge.)

**Distractors:**
- C: groundedness compares the response to the *retrieved context* in the trace — no external truth needed.
- D: safety is judged from the content itself.
- E: relevance compares response to the user's request — both already present.

**Decision rule:** Judges that mention "correct/sufficient vs the expected answer" need expectations; judges comparing response↔query, response↔context, or content↔policy do not.
</details>

### Q22 [difficulty: medium] [objective: Identify judges that require ground truth]
A team must ship an evaluation gate for their RAG app this sprint. No SME time is available to author expected answers until next quarter. Which judge gives them an anti-hallucination quality gate they can run today?

A. Correctness with `expected_facts`
B. RetrievalGroundedness
C. RetrievalSufficiency with `expected_response`
D. ToolCallCorrectness

<details><summary>Answer</summary>

**Correct:** B

**Why:** The buried constraint is "no SME time to author expected answers" — every expectations-dependent judge is off the table. `RetrievalGroundedness` needs only the trace (response vs retrieved context) and directly targets hallucination.

**Distractors:**
- A: right concern, but `expected_facts` is exactly the SME work they can't do yet.
- C: also requires expectations, and measures retrieval completeness rather than response fabrication.
- D: requires expected tool calls and targets tool-use, not hallucination.

**Decision rule:** No ground truth available ⇒ pick from the no-expectations judges (RelevanceToQuery, RetrievalRelevance, RetrievalGroundedness, Safety, Guidelines).
</details>

### Q23 [difficulty: medium] [objective: Identify judges that require ground truth]
SMEs will now label an evaluation dataset so the team can run the `Correctness` judge. The team wants labels that are as fast as possible for SMEs to produce and robust to legitimate variation in answer phrasing. Which format should they collect?

A. A complete `expected_response` written out for every question
B. A minimal `expected_facts` list per question
C. A 1–5 quality rating per historical response
D. A boolean `is_correct` flag per historical response

<details><summary>Answer</summary>

**Correct:** B

**Why:** Databricks recommends `expected_facts` over `expected_response` for Correctness: SMEs curate a short list of must-appear facts faster than writing full model answers, and the judge then accepts any phrasing containing those facts.

**Distractors:**
- A: valid input but slower to author and brittle to phrasing variation.
- C: a rating of past outputs is Feedback, not ground truth — Correctness can't consume it.
- D: flags on old responses don't tell the judge what a *new* response should contain.

**Decision rule:** For Correctness ground truth, prefer minimal expected_facts; ratings/flags of past outputs are feedback, not expectations.
</details>

### Q24 [difficulty: medium] [objective: Identify judges that require ground truth]
An engineer adds `RetrievalSufficiency` to an existing `mlflow.genai.evaluate()` run whose dataset rows contain only `inputs` (traces are captured by `predict_fn`). The other judges produce results, but RetrievalSufficiency yields none. What is the most likely cause?

A. The dataset rows have no `expectations`, and RetrievalSufficiency cannot judge sufficiency without the expected answer or facts
B. RetrievalSufficiency was renamed and no longer exists in MLflow 3
C. The endpoint's inference table is not enabled, so the judge has no data
D. RetrievalSufficiency only works on multi-turn session data

<details><summary>Answer</summary>

**Correct:** A

**Why:** RetrievalSufficiency asks "does the retrieved context contain all facts needed for the *expected* answer?" — the standard of sufficiency is the ground truth. Rows with only `inputs` (and traces) satisfy the no-ground-truth judges but leave sufficiency undefined.

**Distractors:**
- B: `RetrievalSufficiency` is the current MLflow 3 name (successor to `judges.context_sufficiency`).
- C: offline evaluation runs on the eval dataset + predict_fn traces; inference tables are irrelevant here.
- D: it is a single-turn judge; session judges are a separate family.

**Decision rule:** A judge that measures against "the expected answer" silently has nothing to measure when `expectations` are absent — check the dataset before debugging the judge.
</details>

### Q25 [difficulty: hard] [objective: Identify judges that require ground truth]
A tool-calling agent is live, and the team wants judges running on sampled production traffic via Agent Monitoring. Live traffic, by definition, arrives without ground-truth labels. Which TWO judges can meaningfully run in this setting? (Choose TWO)

A. ToolCallCorrectness
B. ToolCallEfficiency
C. Correctness
D. Safety
E. RetrievalSufficiency

<details><summary>Answer</summary>

**Correct:** B, D

**Why:** The decisive constraint is "no ground-truth labels on live traffic." `ToolCallEfficiency` (are tool calls efficient/non-redundant) and `Safety` judge the trace content itself with no expectations, so both run in production monitoring.

**Distractors:**
- A: ToolCallCorrectness compares tool calls/args against *expected* tool calls — ground truth that live traffic lacks.
- C: Correctness requires expected_response/expected_facts.
- E: RetrievalSufficiency requires expectations too.

**Decision rule:** Monitoring live traffic restricts you to no-ground-truth judges; every "…Correctness/Sufficiency" judge belongs to offline eval with labeled datasets.
</details>

### Q26 [difficulty: medium] [objective: Configure AI Gateway (inference tables, usage tables, rate limiting)]
One team's service principal is flooding a shared foundation-model endpoint, starving three other teams. The platform owner must contain that one consumer without reducing what the endpoint allows other teams overall. What is the right AI Gateway configuration?

A. Lower the endpoint-level (global) QPM limit
B. Add a rate limit scoped to that specific service principal
C. Enable the Safety guardrail to filter the excess requests
D. Create a duplicate endpoint for the noisy team and let them saturate it

<details><summary>Answer</summary>

**Correct:** B

**Why:** The buried constraint is "without reducing what other teams get." AI Gateway rate limits scope to endpoint, user default, individual user, user group, or service principal — a per-SP QPM/TPM limit throttles exactly the offending identity and no one else.

**Distractors:**
- A: a global limit throttles everyone, including the starved teams.
- C: guardrails filter unsafe *content*; they are not traffic controls.
- D: doubles serving cost and operational surface to avoid a one-line scoped limit.

**Decision rule:** Contain a specific consumer ⇒ identity-scoped rate limit (user/group/SP); global endpoint limits are for total capacity protection.
</details>

### Q27 [difficulty: medium] [objective: Configure AI Gateway (inference tables, usage tables, rate limiting)]
Finance wants monthly token-consumption chargeback per business unit for a shared external-model endpoint fronted by AI Gateway. The calling apps can attach metadata to each request. What should the platform team set up?

A. Enable usage tracking and have each app send a `usage_context` map identifying its business unit, then aggregate token counts from `system.serving.endpoint_usage`
B. Enable inference tables and estimate tokens by parsing the logged request and response text
C. Query `system.billing.usage` alone — it already itemizes cost per calling application
D. Set per-group TPM rate limits and use the limit values as each unit's monthly consumption

<details><summary>Answer</summary>

**Correct:** A

**Why:** AI Gateway usage tracking writes per-request token counts to the `system.serving.endpoint_usage` system table, and the `usage_context` request parameter (a small string map) exists precisely for end-user/cost-center attribution. Aggregating by that context gives clean chargeback.

**Distractors:**
- B: re-deriving tokens from payload text duplicates what usage tracking records natively (and payloads can be sampled/size-limited).
- C: billing.usage attributes serving SKU cost at infrastructure granularity, not per calling business unit within one shared endpoint.
- D: a rate limit is a ceiling, not a measurement — actual consumption differs from the cap.

**Decision rule:** Per-consumer token accounting ⇒ usage tracking + `usage_context` → `system.serving.endpoint_usage`; payload tables are for content, billing tables for infra spend.
</details>

### Q28 [difficulty: easy] [objective: Configure AI Gateway (inference tables, usage tables, rate limiting)]
With AI Gateway usage tracking enabled, which system table contains per-request token counts for a serving endpoint?

A. `system.serving.endpoint_usage`
B. `system.serving.served_entities`
C. `system.billing.usage`
D. The endpoint's `<endpoint>_payload` inference table

<details><summary>Answer</summary>

**Correct:** A

**Why:** `system.serving.endpoint_usage` records token counts and request metadata for each request (estimating ~(text_length+1)/4 when the model returns no counts). Account admins can query it.

**Distractors:**
- B: `served_entities` holds metadata about each served foundation model, not per-request usage.
- C: billing.usage tracks DBU/SKU-level spend, not request token counts.
- D: the payload table stores raw request/response JSON for debugging/monitoring, not token accounting.

**Decision rule:** Tokens per request → endpoint_usage; model metadata → served_entities; dollars/DBUs → billing.usage; payload content → inference tables.
</details>

### Q29 [difficulty: hard] [objective: Configure AI Gateway (inference tables, usage tables, rate limiting)]
A compliance-sensitive endpoint has two requirements: auditors must be able to review the exact prompts and responses served, and no individual user may exceed 100 queries per minute. Which TWO AI Gateway features satisfy these? (Choose TWO)

A. Inference tables (payload logging) on the endpoint
B. Usage tracking system tables
C. A rate limit of 100 QPM scoped to "user" (applied per individual user)
D. An endpoint-level rate limit of 100 QPM
E. PII detection in Mask mode

<details><summary>Answer</summary>

**Correct:** A, C

**Why:** Two independent requirements, two independent levers: inference tables capture full request/response payloads into a governed Delta table (the audit trail of exact content), and a per-user–scoped rate limit enforces 100 QPM for each individual user.

**Distractors:**
- B: usage tables record token counts/metadata — auditors could not read the actual prompts.
- D: an endpoint-level limit caps *total* traffic at 100 QPM shared by everyone, not 100 per user.
- E: masking alters content; it addresses neither auditability nor rate control (and could undermine the "exact payloads" requirement).

**Decision rule:** "Exact content for audit" ⇒ payload/inference tables; "per-user cap" ⇒ user-scoped limit — read the rate-limit scope word as carefully as the number.
</details>

### Q30 [difficulty: easy] [objective: Implement custom Scorers]
Which set correctly lists return types a `@scorer`-decorated custom scorer function may produce?

A. Only `float` values between 0 and 1
B. `bool`, `int`/`float`, `str` (categorical), `Feedback`, or `list[Feedback]`
C. Only `Feedback` objects — primitives are not accepted
D. A pandas DataFrame of per-row scores

<details><summary>Answer</summary>

**Correct:** B

**Why:** The `@scorer` contract accepts pass/fail booleans, numeric scores, categorical strings, a rich `Feedback` object, or a list of Feedback — chosen per use case. The function's optional named args are `inputs`, `outputs`, `expectations`, `trace`.

**Distractors:**
- A: too narrow — numbers are one option among five.
- C: inverted — primitives are fully supported.
- D: scorers run per row/trace; they don't return frames.

**Decision rule:** `@scorer` returns bool | number | str | Feedback | list[Feedback]; reach for Feedback when you need more than a bare value.
</details>

### Q31 [difficulty: medium] [objective: Implement custom Scorers]
A custom scorer flags responses that violate a pricing-disclosure rule. Reviewers triaging flagged traces in the UI complain they can't tell *why* each trace failed. How should the scorer be changed?

A. Return `Feedback(value=False, rationale="…which clause was violated and where…")` instead of a bare `False`
B. Log the reason with `print()` so it appears in the notebook output
C. Return the rationale string itself instead of a boolean
D. Lower the monitoring sample rate so fewer flagged traces need triage

<details><summary>Answer</summary>

**Correct:** A

**Why:** `Feedback(value=..., rationale=..., metadata=...)` exists exactly for this: the value carries the verdict and the rationale explains it, both attached to the trace as an assessment reviewers see in the UI.

**Distractors:**
- B: notebook stdout is not attached to traces and vanishes in production monitoring.
- C: returning a string turns the metric categorical — aggregation over pass/fail breaks and the value no longer encodes the verdict.
- D: reduces the workload by reducing coverage; explains nothing.

**Decision rule:** Verdict + explanation ⇒ return Feedback with value and rationale; never smuggle explanations through stdout or the score value.
</details>

### Q32 [difficulty: medium] [objective: Implement custom Scorers]
A team built their compliance metric as a class-based `Scorer` subclass holding Pydantic configuration. It works perfectly in `mlflow.genai.evaluate()`, but registering it for production monitoring of their live endpoint fails. What must they do to monitor with this metric?

A. Serve the scorer class on its own model serving endpoint and call it from the agent
B. Reimplement the logic as an `@scorer`-decorated function defined and registered from a Databricks notebook, then `register()` and `start()` it with a sampling config
C. Increase the experiment's scorer limit above 20
D. Convert the scorer into an MLflow model and log it to Unity Catalog

<details><summary>Answer</summary>

**Correct:** B

**Why:** Class-based `Scorer` subclasses are not supported for production monitoring — the monitoring service's serialization requires the `@scorer` decorator form defined in a Databricks notebook. Same logic, different packaging: decorate, register, start with `ScorerSamplingConfig`.

**Distractors:**
- A: turns a metric into a serving dependency inside the agent — wrong architecture entirely.
- C: the 20-scorer limit is real but not this failure; it can't be raised to fix packaging.
- D: scorers are not logged models; UC registration is for models/prompts/datasets.

**Decision rule:** Offline eval accepts both scorer forms; production monitoring accepts only notebook-defined `@scorer` functions — port the class, don't fight the service.
</details>

### Q33 [difficulty: medium] [objective: Incorporate SME feedback to improve agent performance]
Three legal SMEs rate sampled traces of a contract-review agent on a 1–5 "compliance risk" scale in weekly labeling sessions. The same trace routinely receives a 1 from one SME and a 4 from another, and the team no longer trusts the labels enough to tune the agent. What should they do FIRST?

A. Average each trace's ratings into a single consensus score before use
B. Write a precise rubric defining each point of the scale with examples, run a calibration exercise on shared traces, then resume labeling and feed the aligned labels into evaluation
C. Replace the SMEs with an LLM judge prompted with the rating scale, for consistency
D. Keep only traces where all three SMEs agreed and discard the disputed ones

<details><summary>Answer</summary>

**Correct:** B

**Why:** Wild disagreement on identical items means the *measurement instrument* is under-specified — "compliance risk 3" means different things to different raters. Rubric definition plus calibration on shared examples fixes the instrument; only then are the labels trustworthy inputs for evaluation or judge alignment.

**Distractors:**
- A: averaging launders disagreement into a stable-looking but meaningless number.
- C: an uncalibrated LLM judge inherits the same undefined scale with no human ground truth to validate against.
- D: unanimous cases are the easy ones — discarding disputes biases the dataset away from exactly the hard cases the agent fails on.

**Decision rule:** High inter-rater disagreement ⇒ rubric + calibration first; never average it away, never drop disputed cases, never swap in an uncalibrated judge.
</details>

### Q34 [difficulty: medium] [objective: Incorporate SME feedback to improve agent performance]
A team wants SMEs to supply ground-truth answers for production traces so the `Correctness` judge can run in future evaluations. In the MLflow Review App workflow, what should they configure?

A. A labeling session over the selected traces using label schemas of type `expectation`, whose labels sync to the traces and export into the evaluation dataset
B. A labeling session using label schemas of type `feedback`, since SME input is by definition feedback
C. Interactive chat mode in the Review App, where SMEs try their own prompts against the agent
D. End-user thumbs-up/down collection via `mlflow.log_feedback()` on production traffic

<details><summary>Answer</summary>

**Correct:** A

**Why:** The decisive distinction is assessment type: `expectation` labels capture ground truth ("what should the answer be") and can be exported into evaluation datasets to power ground-truth judges like Correctness; `feedback` labels are subjective judgments of actual outputs. A labeling session (`mlflow.genai.labeling.create_labeling_session()`) organizes the traces and schemas behind a shareable Review App URL.

**Distractors:**
- B: feedback-type labels judge existing outputs; they don't define the expected answer Correctness needs.
- C: chat mode is for exploratory vibe-checks, not systematic labeling of selected traces.
- D: end-user reactions are sparse Feedback signals, not curated ground truth.

**Decision rule:** Ground truth for judges ⇒ expectation-type label schemas in a labeling session; "was this good?" ⇒ feedback-type.
</details>

### Q35 [difficulty: hard] [objective: Incorporate SME feedback to improve agent performance]
After rubric work and calibration, a team's SMEs now agree strongly, but they can label only ~200 traces a week while the agent serves ~10,000. The team must scale quality assessment without letting it drift from SME judgment. Which TWO actions accomplish this? (Choose TWO)

A. Align an LLM judge against the calibrated SME labels and validate its agreement rate before relying on it at scale
B. Keep a recurring SME audit: humans continue labeling a sample and the judge's agreement with them is tracked over time
C. Retire the SME program — calibration is complete, so human review adds nothing further
D. Average the LLM judge's score with each SME's score whenever both exist
E. Have SMEs label only the traces the judge flags as failing, discarding all passing traffic from review

<details><summary>Answer</summary>

**Correct:** A, B

**Why:** The buried constraint is "without letting it drift from SME judgment." The scalable pattern is: calibrated human labels become the ground truth that an LLM judge is aligned and validated against (A); ongoing human auditing of samples keeps measuring judge-vs-SME agreement so drift is detected (B). The two levers are independent — one scales scoring, the other guards it.

**Distractors:**
- C: with no continuing human signal, judge drift is unobservable — the exact failure the constraint forbids.
- D: averaging a judge with a human hides disagreement instead of measuring and fixing it.
- E: auditing only judge-flagged failures means the judge's false *passes* — the dangerous errors — are never reviewed.

**Decision rule:** Scale = calibrated-label-aligned LLM judge + standing human audit sample; the human loop shrinks, it never closes.
</details>

### Q36 [difficulty: medium] [objective: Distinguish evaluation vs monitoring phases of the GenAI lifecycle]
A new engineer asks how the team's `mlflow.genai.evaluate()` runs relate to the Agent Monitoring configured on the production endpoint. Which statement is correct?

A. Evaluation runs pre-deployment on a curated dataset (optionally with ground-truth expectations) as a release gate; monitoring runs the same scorers post-deployment on sampled live traces to detect regressions — no ground truth available
B. Evaluation and monitoring are interchangeable names for the same scoring job, differing only in where results are stored
C. Monitoring replaces evaluation once an app is live, so pre-deploy eval runs can stop after the first release
D. Evaluation uses LLM judges while monitoring is restricted to infrastructure metrics like latency and error rate

<details><summary>Answer</summary>

**Correct:** A

**Why:** The lifecycle contrast: evaluation is offline, pre-deploy, on curated datasets (which may carry `expectations`, enabling Correctness/RetrievalSufficiency), acting as a quality gate; monitoring is online, post-deploy, on sampled live traffic where no expectations exist, acting as an alarm. Databricks' design reuses the same scorers across both so the quality bar is continuous.

**Distractors:**
- B: they differ in phase, data source, ground-truth availability, and purpose (gate vs alert) — not just storage.
- C: every new version still needs a pre-deploy eval gate; monitoring never replaces regression testing.
- D: monitoring runs LLM judges too (Safety, Groundedness, custom @scorer) — that is what Agent Monitoring is.

**Decision rule:** Evaluation = pre-deploy, curated data, gate; monitoring = post-deploy, sampled live traffic, alert — same scorers, different phase and data.
</details>
