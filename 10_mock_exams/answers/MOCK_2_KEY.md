# MOCK 2 — ANSWER KEY (Intermediate)

Domains: D1 Design Applications · D2 Data Preparation · D3 Application Development · D4 Assembling & Deploying Applications · D5 Governance · D6 Evaluation & Monitoring

---

**Q1 — C** · Domain 4
700M vectors exceeds standard-endpoint capacity (~320M @768-dim) and the scenario grants latency tolerance, nightly-batch freshness, and a cost mandate — the exact profile storage-optimized serves (up to ~1B vectors, 32x VSU density, triggered sync, ~+250 ms). D is impossible: storage-optimized supports triggered sync only. B fights the scale problem with extra endpoints and cost.
*Decision rule:* Map each config's costs to where the scenario tolerates them: latency-critical ⇒ standard; huge scale + latency/freshness tolerance + cost pressure ⇒ storage-optimized (triggered only).

**Q2 — A** · Domain 3
MLflow 3's design reuses the same scorers across the lifecycle: `mlflow.genai.evaluate()` on curated data gates the release, then `.register()` + `.start(sampling_config=...)` runs the identical scorers on sampled live traces. Inference tables log payloads but don't score quality; scorers are not replaced post-deployment.
*Decision rule:* Same scorers, two phases — evaluate (pre-deploy, curated, gate) and monitor (post-deploy, sampled live traffic, alert).

**Q3 — B** · Domain 1
Doc Q&A with citations, SME feedback via natural-language guidelines, and days-to-ship is the Knowledge Assistant's exact feature list — declarative, no code. A custom ResponsesAgent gives control the scenario doesn't ask for; the Supervisor orchestrates existing agents; Custom LLM specialization doesn't do retrieval Q&A.
*Decision rule:* When the task matches a named Agent Bricks pattern and constraints say "minimal engineering", the Agent Bricks capability beats custom code.

**Q4 — D** · Domain 6
`RetrievalSufficiency` checks whether the retrieved context contains all the facts required by the ground truth — it is retrieval-focused AND ground-truth-dependent. RetrievalRelevance needs no ground truth (relevance to the query), and RetrievalGroundedness looks the other direction (is the answer supported by context); Correctness judges the final answer, not the retriever.
*Decision rule:* "Does the context contain everything the expected answer needs?" ⇒ RetrievalSufficiency (requires expectations); "is the answer supported by context?" ⇒ RetrievalGroundedness (no ground truth).

**Q5 — A, D** · Domain 2
Two independent failures, two levers: hybrid search adds BM25 keyword matching (via RRF fusion) so exact tokens like part numbers hit, and metadata filtering restricts candidates to the right plant/catalog — docs call filtering the biggest retrieval-quality lever. Chat-model size, overlap, and temperature don't touch retrieval matching or scoping.
*Decision rule:* Exact identifiers failing ⇒ hybrid (keyword) search; wrong-subset results ⇒ metadata filters. Both are retrieval-side fixes.

**Q6 — B** · Domain 3
The requirement is that raw PII never LEAVES the boundary, so the control must sit on the request path before the payload is forwarded — AI Gateway PII detection (Mask) on input does exactly that while keeping the service running. Output-only masking is too late; user education and provider-side log scrubbing don't prevent the transmission.
*Decision rule:* Place the guardrail at the last governed point BEFORE the data crosses the boundary; input guardrails protect what reaches the provider, output guardrails protect what reaches the user.

**Q7 — C** · Domain 4
Automatic authentication passthrough only provisions short-lived credentials for resources declared via `resources=` at `log_model()` time; in the notebook the developer's own identity papered over the omission, and in serving there is no credential for the index — hence 403. The documented debugging step for deployed-agent auth errors is to check the logged resources. A PAT would "work" but is the anti-pattern.
*Decision rule:* Works in notebook, 403 when deployed ⇒ missing `resources` declaration at logging time; re-log with the dependency declared.

**Q8 — A** · Domain 5
The terms of service prohibit exactly what was done (automated collection) and what is planned (commercial reuse); public reachability does not grant usage rights. Internal-only serving and LLM paraphrasing change neither the collection violation nor the license status — the compliant path is licensed access.
*Decision rule:* Source-data legality is settled by the license/ToS governing the USE, not by technical transformations or audience restrictions.

**Q9 — C** · Domain 3
Eliminate by constraint order: A fails latency (3.2 s), B fails the language requirement, D fails the budget. C passes every constraint — including the 4.0 quality floor (4.1) — and "good enough" means the higher pilot scores of A/D buy nothing.
*Decision rule:* Satisfy hard constraints in order, then stop — when quality is specified as a floor, exceeding the floor is not a tiebreaker over cost/latency.

**Q10 — B** · Domain 2
Parent-document (small-to-big) retrieval separates the two granularities: small chunks give precise embedding matches, while the enclosing section supplies the LLM with the surrounding obligations. Uniformly bigger chunks blur retrieval precision; single sentences worsen the context problem; concatenating 50 results floods the context window with noise.
*Decision rule:* "Precise retrieval but richer generation context" ⇒ parent-document / small-to-big strategy — retrieve small, feed big.

**Q11 — D** · Domain 1
Dependencies dictate order: classify the intent, resolve the account (which yields the region), check outage status for that region, and only then consult RAG guides for remediation the outage doesn't explain. Every other order queries a tool before its input exists or retrieves guides before knowing what problem to solve.
*Decision rule:* Order tools by data dependency: understand intent → fetch entity facts → check real-time status → retrieve knowledge for what remains.

**Q12 — A, C** · Domain 4
`agents.deploy()` of a new UC model version performs a zero-downtime rollout (traffic shifts when the new version is ready), and keeping v1 registered means rollback is just re-deploying/repointing to the prior version. Deleting the endpoint guarantees downtime; editing code in a running container and notebook serving are unmanaged anti-patterns.
*Decision rule:* Versioned rollout: new UC version + `agents.deploy()` for rollout; retained previous version (or alias repoint) for rollback. Never delete first, never mutate in place.

**Q13 — A** · Domain 3
ResponsesAgent is built for both requirements: `predict_stream()` emits delta events for streaming, and the interface supports returning multiple messages including intermediate tool-calling messages. ChatModel is deprecated and the other options explicitly give up one or both capabilities.
*Decision rule:* Streaming and/or intermediate tool-call transparency ⇒ ResponsesAgent with `predict_stream()`.

**Q14 — C** · Domain 6
With calibrated, high-agreement human labels in hand, the team finally has trustworthy ground truth to align an LLM judge against — the judge then scales labeling while SMEs audit samples to keep it honest. Dropping the program, skipping the rubric, or blending judge and human scores each destroys the measurement quality just achieved.
*Decision rule:* Calibrate humans FIRST; only then scale with an LLM judge aligned to those labels, with ongoing human audit. (Disagreement ⇒ rubric; agreement + volume ⇒ aligned judge.)

**Q15 — B** · Domain 4
No managed or external MCP server covers the capability, so this is the custom-MCP case: wrap the SOAP service in your own MCP server hosted as a Databricks App, which requires an HTTP-compatible (streamable HTTP) transport and inherits Apps' OAuth and permission governance. An external MCP connection needs an existing MCP server to point at; stdio-only servers don't work; a Genie space over an export answers a different problem with stale data.
*Decision rule:* Managed exists → managed; third-party MCP server exists → external (credentials in the UC connection); nothing exists → custom MCP on Databricks Apps (streamable HTTP).

**Q16 — B** · Domain 3
Apply the floor first: A (0.79) is eliminated. Among B, C, D, minimize cost: B at $1.80. C and D exceed the bar on quality but violate the stated objective of minimizing cost.
*Decision rule:* Constraint (quality ≥ threshold) filters; objective (min cost) selects among survivors — extra quality above a floor never justifies extra cost unless the scenario says so.

**Q17 — D** · Domain 2
Comparing retriever configurations in isolation, with labeled query→document pairs, calls for a rank-based retrieval metric — recall@k across the three configurations. End-to-end Correctness entangles the generator; throughput and perplexity measure the wrong components.
*Decision rule:* Isolate the component under test: retriever ⇒ recall/precision@k against labeled relevant docs; generator ⇒ judges on answers.

**Q18 — C** · Domain 5
The requirement is per-principal masking on governed tables at query time — Unity Catalog column masks (or tag-driven ABAC policies), which transform the column based on who queries; the fraud group's grants leave their view intact. Duplicating tables forks governance; gateway PII masking sits on the serving path, not table queries; prompt instructions are not access control.
*Decision rule:* Data-path masking that varies by querying principal ⇒ UC column masks / ABAC; serving-path payload PII ⇒ AI Gateway guardrails. Choose by WHERE the data flows.

**Q19 — B, D** · Domain 3
One lever reduces hallucination (a grounding prompt: answer only from context, cite the passage) and one detects it systematically (RetrievalGroundedness in evaluation and production monitoring — no ground truth needed). Temperature and 100 retrieved chunks add noise, and fine-tuning on general web text imports exactly the unsupported "knowledge" being fought.
*Decision rule:* Hallucination = prevent with grounding instructions + detect with RetrievalGroundedness; never treat it with temperature or more corpus-external training.

**Q20 — A** · Domain 4
Schema-conforming JSON is `responseFormat` with `json_schema`, and resilience to a few malformed rows is `failOnError => false`, which returns per-row response/error structs instead of aborting the query. Defaults abort on error; a row-by-row UDF forfeits AI Functions' managed parallelization; temperature 2.0 is noise, not extraction.
*Decision rule:* Batch extraction: `ai_query` + `responseFormat` (json_schema) + `failOnError=false`; one bad row must never kill a 2M-row job.

**Q21 — C** · Domain 1
The goal is reducing review time while officers keep the decision — so the output must accelerate the human: flagged passages with policy references and severities. Auto-publishing removes the mandated human; a bare score and a silent rewrite both force officers to re-do the analysis to trust the output.
*Decision rule:* When a human must stay in the loop, output DECISION SUPPORT (evidence + reference + severity), not decisions or replacements.

**Q22 — B** · Domain 3
Per-user row visibility means UC must evaluate the querying user's own grants — on-behalf-of-user authorization runs the Genie queries under the end user's identity. Any shared identity (broad SP, developer PAT, admin token) collapses everyone to one privilege set and over-exposes rows.
*Decision rule:* "Each user sees only what THEY are allowed to see" ⇒ on-behalf-of-user identity; a shared service principal enforces the app's access, not the user's.

**Q23 — D** · Domain 6
Attribution needs AI Gateway usage tracking — per-request tokens and identity in `system.serving.endpoint_usage`, with `usage_context` for team tagging — and prevention needs per-group/SP rate limits, all without downtime. Provisioned throughput changes the billing model, not attribution; container logs don't carry cost attribution.
*Decision rule:* Cost attribution ⇒ usage tracking system tables (+ usage_context); cost prevention ⇒ per-principal rate limits and budget alerts.

**Q24 — A** · Domain 4
Pre-processing + model call + post-processing as one servable unit is the textbook custom pyfunc: implement the sequence in `predict()`, log, register, serve behind a single endpoint. Client-sequenced endpoints move logic to every caller; SQL views and Workflows are not request/response serving units.
*Decision rule:* "Pre/post-processing around a model, deployed as one endpoint" ⇒ custom MLflow pyfunc wrapping the pipeline.

**Q25 — C** · Domain 2
`unstructured` is the multi-format extraction library — PDFs, DOCX, HTML and more behind one API, which is precisely the "one library, one pipeline" requirement. pytesseract is OCR for images (unneeded — these PDFs have text layers), scrapy crawls sites, pyquery parses HTML only.
*Decision rule:* Single known format ⇒ its specialist package; heterogeneous corpus in one pipeline ⇒ unstructured.

**Q26 — B** · Domain 3
The embedding model must fit the LONGEST text it will embed — here the 1,800-token queries, not just the 1,000-token chunks. X truncates queries (silently degrading matching); Z pays 8 GB of latency for context headroom nothing uses; Y is the smallest model that covers both.
*Decision rule:* Context length must cover max(chunk tokens, query tokens); then take the smallest model that fits when latency/cost matter. Truncation is silent quality loss, not a safe default.

**Q27 — A, C** · Domain 4
The two documented Apps mechanisms compose: the app's auto-provisioned service principal (OAuth client credentials injected as env vars, granted CAN QUERY) covers app-level calls with short-lived credentials, and user authorization via the forwarded `x-forwarded-access-token` (with declared, downscoped OAuth scopes) makes per-user UC enforcement possible. Every other option plants a long-lived shared credential in code, cookies, or users' hands.
*Decision rule:* Apps auth = app SP identity for shared resources + on-behalf-of-user for per-user data; PATs/shared secrets anywhere near the client are always wrong.

**Q28 — D** · Domain 1
A strict parser needs the format specified, demonstrated, and fenced: exact template in the prompt, a few-shot valid example, and an explicit prohibition on extra text. Temperature 0 stabilizes the wrong behavior; vague "clean output" requests under-specify; regex cleanup is a fragile patch below the actual fix.
*Decision rule:* Machine-parsed output ⇒ specify + demonstrate + forbid extras in the prompt; determinism settings don't define formats.

**Q29 — A** · Domain 3
`VectorSearchRetrieverTool` (databricks-langchain) is the purpose-built LangChain tool over Vector Search indexes and picks up the built-in reranker without code changes. Hand-rolled REST + PAT re-implements the integration with a credential smell; GenieAgent is for structured/SQL questions; UCFunctionToolkit wraps functions, not indexes.
*Decision rule:* LangChain retrieval over Vector Search ⇒ VectorSearchRetrieverTool; match the databricks-langchain component to the resource type.

**Q30 — B** · Domain 6
Sampling rate is the monitoring cost lever, set per scorer by criticality: exhaustive coverage (sample_rate 1.0) for the must-catch-everything Safety scorer, and a low rate (~0.1) for the expensive directional tone judge. Uniform 0.05 misses unsafe responses; uniform 1.0 pays full price for a signal that only needs a sample.
*Decision rule:* sample_rate ∝ criticality: 1.0 for safety-critical scorers, 0.05–0.2 for expensive LLM judges used directionally.

**Q31 — C** · Domain 4
The app loads the prompt by alias, so recovery is repointing `production` to the previous immutable version — effective on the next load, no build, no deploy. Container rollback is slow and couples prompt to app lifecycle; editing container files is unmanaged; deleting the bad version is destruction, not rollback.
*Decision rule:* Alias-loaded prompts roll back by repointing the alias; the answer to a prompt regression is never a code redeploy.

**Q32 — D** · Domain 5
The breach had two enablers: the injection got through AND the agent's identity could read salary data it never needed. Least-privilege grants cap the blast radius of ANY future injection, and input guardrails reduce the attempts that get through; blocklisting one phrase or removing tool-calling either fails trivially or destroys the product.
*Decision rule:* Assume some injections will succeed — bound the damage with least-privilege identity, then add input guardrails. Any fix that leaves broad grants intact is incomplete.

**Q33 — A** · Domain 3
Structured SME review over a fixed trace set with defined questions is an MLflow labeling session: label schemas define the questions (feedback and expectation types), assigned experts work through a shareable Review App link, and their assessments attach to the traces for later evaluation use. Spreadsheets lose the trace linkage; inference tables don't collect opinions; Guidelines is an automated judge, not human review.
*Decision rule:* Systematic SME review of selected traces ⇒ labeling session + label schemas + Review App; human input lands as Assessments on traces.

**Q34 — B, E** · Domain 2
Delta Sync on a standard endpoint requires Change Data Feed enabled on the source table (so the index can track changes), and each row needs a unique primary-key ID for sync and retrieval identity. JSON-in-DBFS isn't a Delta source; metadata columns are encouraged (they power filtering); embeddings columns aren't strings.
*Decision rule:* Delta Sync source table checklist: Delta + CDF enabled + unique primary key + text (or embedding) column + useful metadata.

**Q35 — C** · Domain 3
Prompt augmentation: at request time, fetch the requesting user's profile fields and inject them into the template for that request only. Per-segment fine-tuning bakes volatile preferences into weights; a shared prompt containing everyone's preferences is both wrong and a privacy leak; asking users to repeat themselves defeats personalization.
*Decision rule:* Per-user context ⇒ runtime lookup + template injection, scoped to the requesting user; never fine-tune what a lookup can supply.

**Q36 — B** · Domain 4
Fine-tuned model + steady high throughput + performance guarantees is the definition of provisioned throughput's target workload; pay-per-token is rate-limited shared capacity for prototyping and can't serve a custom fine-tune. Retry loops around rate limits simulate reliability rather than providing it; an external endpoint abandons the fine-tuned model.
*Decision rule:* Fine-tuned models or production throughput/latency guarantees ⇒ provisioned throughput; pay-per-token is for getting started and sporadic loads.

**Q37 — A** · Domain 1
Existing agents + declarative routing + result synthesis without orchestration code is the Multi-Agent Supervisor: register the Knowledge Assistant, Genie space, and custom endpoint as sub-agents with routing descriptions. LangGraph delivers the same outcome at the cost the scenario excluded (code); merged indexes and mega-prompts destroy the specialized agents' strengths.
*Decision rule:* Orchestrating EXISTING agents/endpoints declaratively ⇒ Multi-Agent Supervisor; write a custom supervisor only when you need custom orchestration logic.

**Q38 — D** · Domain 3
The documented limitation: output guardrails are not supported for streaming (or embeddings) — the response side of PII masking silently stops applying once the endpoint streams. So the team must either keep buffered responses, or add a different response-side control; assuming guardrails follow the stream is the trap.
*Decision rule:* Streaming (and embeddings) endpoints lose OUTPUT guardrails; input guardrails still apply. Check this before enabling streaming on a guarded endpoint.

**Q39 — B** · Domain 6
Per-request span-level detail (LLM calls, retrieval, tool calls with inputs/outputs and latencies) is MLflow Tracing; for production, storing traces in UC Delta tables (OpenTelemetry format) gives unlimited retention and SQL access. Stdout logs and spreadsheets lose structure; spot checks aren't per-request observability.
*Decision rule:* Debugging deployed-agent behavior per request ⇒ MLflow Tracing with UC Delta storage; inference tables log payloads, traces explain the steps between them.

**Q40 — C** · Domain 2
Candidates are retrieved but mis-ordered, and the consumer sees only the top 5 — that is precisely a reranking problem: a cross-encoder pass (the built-in `databricks_reranker` overfetches and reorders in under a second) lifts the best chunks into the window, and the RAG agent's LLM-dominated latency absorbs the cost. Passing all 20 blows the context budget; bigger vectors don't fix ordering; cutting `num_results` discards the right answers.
*Decision rule:* Right documents retrieved but ranked below the cutoff ⇒ reranker; reranking spends query-time latency, acceptable when LLM latency dominates (RAG agents), not for <100 ms search bars.

**Q41 — B, D** · Domain 4
Serving needs the model's contract and its environment: an input example + signature define the request/response schema (UC registration and endpoint validation depend on it), and pip requirements ensure the chain's dependencies exist in the serving container. A PAT in the artifact is the standing credential trap; eval data doesn't belong in the model; GPU pins aren't a logging element.
*Decision rule:* RAG chain logging checklist: signature + input example, pip dependencies, and `resources` for auth — never credentials, never datasets.

**Q42 — A** · Domain 3
Context carries within a Genie conversation: post the follow-up to the same conversation ID and poll the message until COMPLETED, then fetch the query result. A new start-conversation discards the state that makes "now only the unpaid ones" resolvable; reusing the last SQL yourself bypasses Genie's understanding of the modifier.
*Decision rule:* Genie follow-ups ⇒ same conversation_id via the messages endpoint + polling; new conversation = amnesia.

**Q43 — B** · Domain 5
Content that must never be retrievable must never be indexed: filter or redact the confidential appendices at ingestion, before chunking. Prompt instructions and low `num_results` still leave the content in the index — retrievable by phrasing luck or configuration change; the model has no reliable concept of which text was confidential.
*Decision rule:* Retrieval-prohibited content is excluded at INGESTION; anything indexed must be assumed retrievable.

**Q44 — C** · Domain 1
Each component does what it is built for: governed SQL (Genie space or a parameterized query/UC function) produces the metrics deterministically, the LLM turns structured results into narrative, and a deterministic template renders the email. LLMs recalling metrics from parametric memory hallucinate numbers; vector search doesn't query aggregates.
*Decision rule:* Facts from tables come from SQL tools, prose comes from the LLM, fixed layout comes from templates — assign chain components by their native I/O.

**Q45 — D** · Domain 3
Three hard constraints from the model card: context ≥ 25k tokens (eliminates A at 8k), German support (eliminates B), and a commercial-use license (eliminates C's research-only). D alone satisfies all three.
*Decision rule:* Model-card selection is constraint intersection — context window, language, license. One violated hard constraint disqualifies regardless of other strengths.

---

## Scoring worksheet

Mark each question right/wrong, then tally by domain (multi-selects count as correct only if BOTH letters are chosen and nothing else).

| Domain | Questions | # correct / total | % |
|---|---|---|---|
| D1 Design Applications | 3, 11, 21, 28, 37, 44 | ___ / 6 | ___ |
| D2 Data Preparation | 5, 10, 17, 25, 34, 40 | ___ / 6 | ___ |
| D3 Application Development | 2, 6, 9, 13, 16, 19, 22, 26, 29, 33, 35, 38, 42, 45 | ___ / 14 | ___ |
| D4 Assembling & Deploying | 1, 7, 12, 15, 20, 24, 27, 31, 36, 41 | ___ / 10 | ___ |
| D5 Governance | 8, 18, 32, 43 | ___ / 4 | ___ |
| D6 Evaluation & Monitoring | 4, 14, 23, 30, 39 | ___ / 5 | ___ |
| **Overall** | | ___ / 45 | ___ |

**Readiness bands (overall %):**

| Score | Band | Action |
|---|---|---|
| < 70% | Not ready | Re-study weak domains from scratch before another mock |
| 70–79% | Risky | Targeted revision on every domain below 75%, then a fresh mock |
| 80–84% | Close | Drill decision rules + `08_exam_traps/`, retake missed topics |
| 85–89% | Exam ready | Light revision; schedule the exam |
| 90%+ | Strong | Sit the exam; skim `12_final_revision/` the day before |

**Recommended revision by domain:**

| Weak domain | Revise |
|---|---|
| D1 Design | `01_design_applications/` + `07_decision_tables/` (task-category, Agent Bricks, tool-ordering tables) |
| D2 Data Prep | `02_data_preparation/` (chunking strategies, extraction packages, retrieval metrics, reranking) |
| D3 App Dev | `03_application_development/` + `13_sources/research_agents_mcp_apps.md` (ResponsesAgent, Genie/OBO, guardrails, model/embedding selection) |
| D4 Deploying | `04_assembling_deploying/` + `13_sources/research_vector_search_serving.md` (VS standard vs storage-optimized, MCP tiers, Apps auth, prompt registry, ai_query) |
| D5 Governance | `05_governance/` (UC masks vs gateway PII, licensing, least privilege, ingestion-time exclusion) |
| D6 Eval/Monitoring | `06_evaluation_monitoring/` + `13_sources/research_mlflow_eval_monitoring.md` (judges/ground truth, sampling configs, tracing, usage tracking, cost) |
