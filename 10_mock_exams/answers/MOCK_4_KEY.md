# MOCK 4 — ANSWER KEY

Domains: **D1** Design Applications (14%) · **D2** Data Preparation (14%) · **D3** Application Development (30%) · **D4** Assembling & Deploying (22%) · **D5** Governance (8%) · **D6** Evaluation & Monitoring (12%). Multi-selects score only if BOTH letters are chosen.

---

**Q1 — C** *(D4)*
The buried constraints are p99 < 150 ms and 60 QPS: storage-optimized endpoints add ~250 ms latency and do not support high-QPS workloads, so the "7× cheaper" argument dies on requirements it cannot meet. 120M @768d sits comfortably under standard's ~320M capacity, and hourly batch refresh maps to triggered sync (continuous buys nothing here but cost).
**Decision rule:** Latency/QPS requirements disqualify storage-optimized before cost is even considered; freshness cadence picks the sync mode.

**Q2 — B** *(D3)*
Output guardrails are not supported for streaming responses (or embeddings models), so the masked-response plan silently provides no protection while streaming is on. Because the stem makes PII protection a hard requirement that outranks UX, the endpoint must return non-streaming responses with response-side PII masking active.
**Decision rule:** Streaming + output guardrails are incompatible; when a hard compliance requirement collides with UX, the requirement wins.

**Q3 — D** *(D2)*
Parent-document chunking separates the *matching* granularity from the *context* granularity: precise clause-level embeddings find §14.2, and the stored parent reference returns the whole article — definitions and cross-references included — to the LLM. A gambles on luck, B doubles cost while concatenating mismatched granularities, C destroys precision.
**Decision rule:** "Match small, answer big" tension ⇒ hierarchical/parent-document retrieval, not chunk-size compromise.

**Q4 — B** *(D1)*
The best-of-defensible test: B reuses the GA Knowledge Assistant untouched, adds only the genuinely missing piece (a custom MCP server on Apps — required because no managed/external server covers the SOAP API, and Apps hosting demands streamable HTTP), and lets a Multi-Agent Supervisor orchestrate under workspace governance. A rebuilds a working GA component; C explains rather than acts; D drafts text but files nothing.
**Decision rule:** Custom MCP only for the capability nothing covers; orchestrate existing GA components with a Supervisor instead of re-implementing them.

**Q5 — A** *(D6)*
`RetrievalGroundedness` checks response-vs-retrieved-context from the trace and needs no labels — exactly "flag unsupported responses" with zero ground truth. `Correctness` and `RetrievalSufficiency` both require `expectations`, and `ToolCallCorrectness` needs expected tool calls; all three are blocked by the no-labels constraint.
**Decision rule:** Hallucination-vs-context checking without ground truth ⇒ RetrievalGroundedness; "correctness" language in a no-labels scenario is the trap.

**Q6 — C** *(D3)*
Apply the three buried gates: tool calling eliminates L (fastest and cheapest — the trap for constraint-skimmers); p95 ≤ 1 s eliminates K; ≤ $4/1M eliminates N (highest quality — the other trap). M alone passes all gates.
**Decision rule:** Hard requirements are filters, not weights — a model failing any gate is out regardless of how it excels elsewhere.

**Q7 — A, D** *(D4)*
Managed capability exists for the UC functions (managed UC-functions MCP server: discovery + built-in auth), and the vendor's remote MCP server registers via a UC HTTP connection where Databricks stores credentials and runs OAuth/refresh — zero owned code, no secrets in agent code. B rebuilds a managed server; C parks a credential in code; E trades live tools for stale copies.
**Decision rule:** Managed MCP → external MCP via UC connection → custom MCP, in that order; any option holding credentials in code/notebooks is auto-wrong.

**Q8 — D** *(D2)*
Embedding models truncate input beyond their context length: 1,000-token chunks through a 512-context model are represented only by their first halves, which precisely predicts the "first-half retrieves, second-half never does" signature. Overlap (B) wouldn't produce this clean positional split; A and C misattribute to the index and dimensionality.
**Decision rule:** Chunk tokens must fit the embedding context; positional retrieval failure (early content findable, late content invisible) = silent truncation.

**Q9 — A** *(D3)*
Declaring `resources` alone gives *system* auth: Genie queries run as the agent's credentials, so UC row filters evaluate against that single identity and every broker sees everything. Per-user enforcement requires on-behalf-of-user auth: `AuthPolicy(system_auth_policy=..., user_auth_policy=UserAuthPolicy(api_scopes=[...]))` at logging, plus `ModelServingUserCredentials` inside `predict()` (identity is only known at request time). B re-implements security in app code; C moves enforcement out of UC; D is unmanageable.
**Decision rule:** "Each user sees only their rows" through an agent ⇒ OBO (`AuthPolicy` + `ModelServingUserCredentials` in `predict`), never system auth plus hand-rolled filtering.

**Q10 — C** *(D5)*
Mask redacts PII from the request before it egresses to the external provider while letting the conversation continue — satisfying compliance (nothing sensitive leaves) and product (no hard failures). A opens a compliance hole; B protects the wrong direction after data already left; D retries the same blocked request into a second external model.
**Decision rule:** Block = reject; Mask = redact-and-proceed. When availability is a stated requirement alongside PII egress control, input-side Mask is the answer.

**Q11 — B** *(D1)*
Tool ordering is an economics decision: a cheap classifier routes first; 70% of traffic resolves via deterministic structured lookups with no generation cost; RAG with a mid-size model covers document questions; the frontier model is reserved for the 5% that needs it. A optimizes the wrong term; C runs retrieval for lookups that need none; D caches around, rather than removes, the misrouting.
**Decision rule:** Classify → route cheap-deterministic first → escalate model size only where the tier requires it; never pay frontier prices for keyed lookups.

**Q12 — B, E** *(D4)*
`failOnError => false` converts per-row model failures into a response/errorMessage struct so one bad row can't kill a 5M-row batch, and `responseFormat` with `json_schema` makes the output schema-compliant JSON by construction. Temperature 0 (A) reduces but does not guarantee; `returnType STRING` (C) types the column without constraining content; `files` (D) is multimodal image input.
**Decision rule:** Batch robustness = `failOnError=false`; guaranteed structure = `responseFormat json_schema`. Both are independent levers — the classic pick-two pattern.

**Q13 — D** *(D3)*
The docs call metadata filtering the biggest retrieval-quality lever: applying the session's `course_id` (and level) as similarity-search filters removes cross-course contamination *before* ranking, deterministically. Prompt pleas (B) act after wrong chunks are already in context; more results (C) adds more wrong-course chunks; per-course fine-tuning (A) is enormous effort for a problem filters solve outright.
**Decision rule:** When the disambiguating attribute already exists as metadata, filter retrieval on it — don't prompt around it or retrain for it.

**Q14 — A** *(D2)*
Junk that is systematic and identifiable (headers, page numbers, artifacts, repeated disclaimers) is removed at ingestion so it is never chunked, embedded, or ranked. The reranker (B) and prompt instructions (D) pay query-time cost to fight noise that shouldn't exist; a Guidelines judge (C) measures the symptom without treating it.
**Decision rule:** Extraneous content is a data-prep problem — fix it before the index, not after retrieval; judges observe, they don't clean.

**Q15 — C** *(D3)*
High relevance + low sufficiency + facts confirmed to span consecutive paragraphs split by 150-token chunks: the evidence points at chunk granularity, so re-chunk larger/structure-aware with overlap and re-measure. The judge isn't miscalibrated (A) when error review confirms the failures; fewer results (B) worsens fact coverage; the embedding model (D) is exonerated by 0.92 relevance.
**Decision rule:** Sufficiency-only failures with adjacency evidence ⇒ chunking change; touch the embedding model only when relevance itself is low.

**Q16 — B** *(D4)*
Route optimization has three hard edges the plan violates: it must be set at endpoint creation (`route_optimized: true`, no retrofit), it accepts only OAuth tokens (PATs rejected), and it exists for custom model/feature serving endpoints, not FMAPI or external models. D is wrong because provisioned throughput serves foundation-model architectures, not arbitrary custom pyfunc models.
**Decision rule:** Route optimization = creation-time flag + OAuth-only + custom/feature endpoints only; any "toggle it later" or "with our PAT" plan fails.

**Q17 — D** *(D1)*
A labeled UC table (3,000 pairs, well past the ~100-example optimization threshold), a text-specialization task, and no ML engineers is the Agent Bricks Custom LLM profile: it auto-optimizes prompts/strategies, may invoke fine-tuning, and ships an endpoint usable from `ai_query` and apps. A explodes context cost per call; B answers questions rather than transforming text; C adds orchestration where none is needed.
**Decision rule:** Domain text-task specialization + labeled examples + minimal engineering ⇒ Custom LLM; KA = doc Q&A, IE = doc→table, Supervisor = orchestration.

**Q18 — A** *(D3)*
`mlflow.langchain.autolog()` explicitly covers LangGraph, `mlflow.openai.autolog()` covers OpenAI-client calls to FMAPI, and simultaneously enabled integrations combine into one cohesive trace — one line each. B overstates the manual burden; C names an autolog module that doesn't exist; D abandons the MLflow trace UI the team wants.
**Decision rule:** Per-library autolog calls stack into a single trace; know the coverage map (langchain⊃LangGraph, openai⊃FMAPI-via-OpenAI-client).

**Q19 — C** *(D6)*
Production monitoring is the register-and-start pattern: `Safety().register(...).start(sampling_config=ScorerSamplingConfig(sample_rate=1.0))` and the `@scorer` custom judge at 0.1, scheduled against the app's experiment; results attach to traces automatically. A is batch evaluation, not continuous monitoring; B uses class-based Scorers, unsupported in production monitoring; D hand-builds what the service provides.
**Decision rule:** Automatic scoring of live traffic = registered scorers + `ScorerSamplingConfig` (sample-rate per scorer cost); `evaluate()` is for offline datasets.

**Q20 — B** *(D3)*
The Conversation API is asynchronous and stateful: one `start-conversation`, follow-ups posted to the same `conversation_id` (context retained), status polled with backoff until `COMPLETED`, then the query-result attachment fetched — which also gives the UI its progress states. A discards context each turn; C imagines a blocking API; D bypasses Genie's governance and its SQL-generation loop.
**Decision rule:** Genie embedding = same-conversation messages + poll-until-COMPLETED; "new conversation per question" is the context-killing near-miss.

**Q21 — D** *(D2)*
Delta Sync on standard endpoints requires Change Data Feed on the source table for incremental sync; with CDF off, triggered syncs find no change feed to consume and complete having ingested nothing. Predictive optimization (A) and serverless (C) don't produce this signature; `_id` (B) is a reserved-name constraint, not a sync mechanism.
**Decision rule:** "Sync succeeds but ingests nothing" on a standard Delta Sync index ⇒ check Change Data Feed on the source table first.

**Q22 — A** *(D4)*
900M @768d exceeds standard capacity (~320M), so C is impossible and B needs awkward three-way sharding at premium latency-tier pricing the workload doesn't need. Storage-optimized fits (~1B @768d, 64M vectors/VSU), matches nightly batch via triggered sync — and D is invalid because storage-optimized has no continuous sync.
**Decision rule:** Past ~320M @768d, standard is out on capacity alone; storage-optimized is triggered-sync-only, so pair it with batch refresh cadence.

**Q23 — C** *(D3 — evaluation vs monitoring phases)*
Monitoring scorers run on traces after the response is served — they attach assessments and drive dashboards/alerts, but nothing in the monitoring path intercepts delivery. Blocking is the gateway's job: enable inline safety filtering on the endpoint, and keep the scorer for measurement and trends. A and B misdiagnose; D changes storage, not timing.
**Decision rule:** Guardrails (gateway) act inline and can block; scorers/judges act post-hoc and can only measure. Prevention questions are always answered at the gateway layer.

**Q24 — A, C** *(D5)*
Indirect injection rides in on corpus content, so the two levers are: sanitize adversarial/instruction-like text at ingestion, and blunt the blast radius — least-privilege tools/identity plus prompt structure that marks retrieved text as untrusted data. Temperature (B) is noise; promoting listing text to the system role (D) *maximizes* the attack; length caps (E) don't stop instruction-following.
**Decision rule:** Retrieved text is untrusted input: filter it at ingestion and least-privilege the agent; anything that elevates retrieved text's authority is the anti-answer.

**Q25 — B** *(D1)*
The stem demands impossibility, not rarity: a format-elicited prompt is a behavioral tendency that still occasionally emits prose or broken JSON, while `responseFormat` `json_schema` enforces schema-compliant output as a property of decoding. C invents a false limitation; A and D confuse "usually valid" with "guaranteed."
**Decision rule:** "Malformed output must be impossible" ⇒ structured output (`json_schema`); prompts raise probability, response formats enforce.

**Q26 — D** *(D3)*
The model already has the capability (good Japanese); the gap is instruction: a system prompt requiring formal register and the three-part structure, plus a one-shot exemplar, is the minimal shift from baseline to desired output. Temperature (A) affects variance, not language or structure; a second call (B) doubles cost; fine-tuning (C) is the expensive last resort for a prompting-solvable gap.
**Decision rule:** If the model *can* produce the desired output when asked, the fix is prompt instructions + exemplar — capability gaps, not format gaps, justify fine-tuning.

**Q27 — A** *(D4)*
Every buried constraint names managed agent memory: no infra, platform-enforced per-user isolation via scopes, memory stores as UC securables, and `databricks-openai`-client conversation binding for session memory. Lakebase (B) is self-managed infrastructure — right lane for custom SQL state, wrong for "nothing to manage"; C is semantic recall, not preferences; D is brittle prompt plumbing.
**Decision rule:** "UC-governed, per-user, zero-infra memory" ⇒ managed agent memory; "custom agent needs direct SQL over state" ⇒ Lakebase. Match the constraint set, not the general topic.

**Q28 — C** *(D6)*
The documented pipeline: select real traffic with `mlflow.search_traces()`, create a UC-backed dataset (`create_dataset(uc_table_name=...)`), `merge_records(traces)`, then add SME `expectations` via labeling sessions — yielding a governed, lineage-tracked regression set. Spreadsheets (A) lose governance; synthetic data (B) fails "reflects real user behavior"; monitoring output (D) has no ground truth.
**Decision rule:** Real-traffic eval sets come from traces → UC dataset → SME expectations; datasets live in UC, not files.

**Q29 — B** *(D4)*
Two independent disqualifiers for pay-per-token: it serves the preconfigured shared models, not their fine-tuned weights, and it offers none of the capacity-isolation/performance guarantees the PHI rules require. Provisioned throughput exists exactly for fine-tuned models and production workloads with security/performance requirements. C abandons the fine-tune; D is a prototyping surface.
**Decision rule:** Fine-tuned weights or compliance-grade guarantees ⇒ provisioned throughput; "it worked in dev on pay-per-token" is the trap.

**Q30 — D** *(D6)*
When multiple rate limits apply, the most restrictive is enforced. The group TPM budget (50,000) divided by ~400 tokens/query is exhausted around 125 queries — well before the 600 QPM endpoint limit — so 429s at request ~125 are the configured behavior, not a bug.
**Decision rule:** QPM and TPM coexist; compute which binds first (tokens/query × rate) — "throttled below the QPM number" almost always means the token limit hit.

**Q31 — A** *(D4)*
Apps user authorization works by forwarding the user's downscoped access token in the `x-forwarded-access-token` header; the app declares the OAuth scopes it needs beyond the read-only defaults, and users see a consent prompt on first access. B, C, and D describe credential handling that Apps' OAuth-only design exists to eliminate.
**Decision rule:** Apps OBO = forwarded downscoped token + declared scopes + user consent; any answer touching passwords or PATs is disqualified on sight.

**Q32 — C** *(D3)*
Qualitative assessment means structured human findings: SME chat sessions in Playground/Review App yielding failure patterns, tone problems, and unsafe edge cases with transcripts — connected back to the numbers. A and B are more quantitative artifacts; a rehearsed demo (D) is evidence of nothing.
**Decision rule:** "Qualitative" = SME-driven exploratory findings with examples; metrics with error bars are still quantitative.

**Q33 — B** *(D1)*
The auditors' requirement — the stored intermediate English translation for every report — forces an explicit chain whose stage outputs persist: translate (store) → summarize → classify. A single fused call (A) is defensible for cost but has no auditable intermediate; C skips translations for most reports; D answers a different problem.
**Decision rule:** When an intermediate artifact must be inspectable/stored, design an explicit multi-stage chain; fused single calls destroy the audit trail.

**Q34 — D** *(D5)*
License scope binds the use of the data: serving customer-facing insights derived from an "internal analytics"-licensed dataset exceeds the grant whether or not outputs are paraphrased. A–C are variations of laundering-by-transformation, which changes neither the contract nor the derivation.
**Decision rule:** Paraphrase, retrieval, and "transformative use" arguments never expand a license; scope mismatch ⇒ renegotiate or exclude.

**Q35 — A** *(D3)*
`ResponsesAgent` is built for this: `predict_stream()` emits streaming delta events and can return intermediate tool-calling messages, giving the UI live progress, while `predict()` covers non-streaming clients — and it is the interface `agents.deploy()` expects today. ChatModel (B) is deprecated; C fakes streaming after completion; D invents an architecture.
**Decision rule:** Live intermediate progress from a deployed agent ⇒ ResponsesAgent `predict_stream` with tool-calling messages — interface choice, not client-side simulation.

**Q36 — C, D** *(D4)*
Correct CI/CD: index freshness belongs to the data pipeline (triggered sync as a downstream task of the nightly ingestion, ordered after the Delta write), and code quality gates combine mocked-dependency unit tests with an offline eval regression suite. Rebuilding indexes per release (A) confuses app deploys with data ops; baking prompts into images (B) forfeits alias-based promotion; overwriting versions (E) destroys rollback.
**Decision rule:** Data refresh → pipeline-chained triggered sync; code → tests + eval gate; prompts → registry aliases. "Overwrite" and "rebuild everything per deploy" always lose.

**Q37 — C** *(D2)*
The buried boundary is the sub-100 ms ranking budget: the built-in reranker reranks 50 candidates in ~250 ms–1 s — documented as unsuitable for search-bar latency, with the stated alternative being a lightweight cross-encoder (TinyBERT-class) on custom Model Serving. A applies "managed always wins" past its limit; B stacks even more query-time latency; D's column trimming doesn't change the latency class.
**Decision rule:** databricks_reranker fits RAG-style flows where LLM latency dominates; < 100 ms interactive search ⇒ deploy your own lightweight cross-encoder.

**Q38 — B, D** *(D3 — evaluation vs monitoring phases)*
Monitoring = live traffic, sampling, alerting: judge-scoring sampled production traces with assessments attached (B) and alerting on live Safety pass-rate drift (D). Release-gating a candidate on the regression set (A), building SME ground truth (C), and prompt A/B over curated data (E) are all pre-deployment evaluation activities.
**Decision rule:** Curated data + gates + labels = evaluation; live traces + sampling + alerts = monitoring. Sort each activity by its data source and trigger.

**Q39 — A, E** *(D6)*
Attribution needs authoritative token accounting: usage tracking with `usage_context` tags lands per-request token counts in `system.serving.endpoint_usage`. Enforcement needs a mechanism that actually stops traffic: per-group TPM rate limits sized to each squad's share. Budget alerts (C) notify but never block; inference-table row counts (B) aren't billing data; D isn't a mechanism.
**Decision rule:** Attribution = usage tracking + usage_context/system tables; enforcement = gateway rate limits. Budgets alert; only rate limits stop.

**Q40 — B** *(D4)*
Filter syntax differs by endpoint type: standard endpoints take dict filters; storage-optimized endpoints require SQL-like strings (`'region IN ("EMEA","APAC") AND price < 100'`, `%` wildcards in LIKE). The dict that worked before migration is now simply invalid syntax. A, C, and D misattribute the break.
**Decision rule:** Migrating standard → storage-optimized changes the filter contract (dict → SQL string); "filters broke after migration" is a syntax question, not a feature gap.

**Q41 — D** *(D3 — chunking strategy from model constraints and evaluation)*
Re-chunking to 1,200 tokens against a 512-context embedder means every chunk is embedded from its first 512 tokens only — matching the "openings match, later content doesn't" signature and the sufficiency drop — while the 3× vector-count reduction explains the cost win that made the change look smart. The two observations share one root cause; A ratifies the bug for its side effect, B and C are misdirections.
**Decision rule:** Chunk size is bounded above by the embedding context; any cost saving from oversized chunks is an artifact of truncation, not a win.

**Q42 — A** *(D5)*
Both flags — unverified scrape rights and toxic/PII-laden content — are source problems, so the defensible remediation is re-sourcing: licensed official documentation plus a rights-cleared, ingestion-filtered community subset. B and D leave stored toxicity and unlicensed data in place, relying on serving-time nets; C is a politeness sticker on a data problem.
**Decision rule:** Problematic source text ⇒ substitute or clean the source (licensing verified, filtering at ingestion); serving-layer guardrails are a complement, never the remediation.

**Q43 — C** *(D1)*
The goal names two question classes and demands measurable grounding, so the I/O spec must route: structured stats → query results with actual figures, policy → grounded cited answers, with per-path telemetry to measure engagement. A is unmeasurable and unroutable, B confuses corpus with input, D returns raw chunks instead of answers.
**Decision rule:** A dual-nature goal (structured + unstructured) demands routed I/O with per-path outputs and telemetry tied to the business metric.

**Q44 — B** *(D6)*
Thumbs ratings are feedback-type assessments — judgments of whether the output was good — while `Correctness` consumes expectation-type ground truth (`expected_response`/`expected_facts`). The fix is expectation-type label schemas in SME labeling sessions, whose labels export into the evaluation dataset. A, C, and D chase the wrong variable.
**Decision rule:** Feedback ≠ Expectation: no volume of thumbs data becomes ground truth; Correctness runs only on expectations.

**Q45 — D** *(D4)*
`agents.deploy()` already created all three: the Review App (stakeholder testing + feedback), inference tables (request/response capture), and real-time MLflow tracing to an experiment — alongside the serving endpoint and short-lived resource credentials. Every "build it" option re-implements provisioned platform features.
**Decision rule:** Know the `agents.deploy()` bundle (endpoint, credentials, Review App, tracing, inference tables, monitoring); "what must we build?" is often "nothing."

---

## Scoring worksheet

Score 1 point per question (multi-selects: both letters or 0). Fill the tally per domain:

| Domain | Questions | Count | Your correct |
|---|---|---|---|
| D1 Design Applications | 4, 11, 17, 25, 33, 43 | 6 | |
| D2 Data Preparation | 3, 8, 14, 21, 37 | 5 | |
| D3 Application Development | 2, 6, 9, 13, 15, 18, 20, 23, 26, 32, 35, 38, 41 | 13 | |
| D4 Assembling & Deploying | 1, 7, 12, 16, 22, 27, 29, 31, 36, 40, 45 | 11 | |
| D5 Governance | 10, 24, 34, 42 | 4 | |
| D6 Evaluation & Monitoring | 5, 19, 28, 30, 39, 44 | 6 | |
| **Total** | | **45** | |

*Blueprint note: this mock is deliberately cross-domain, so the tally drifts ±1 from the nominal 6/6/14/10/4/5 split (Q29's serving decision is keyed D4; Q23/Q38/Q41 sit on S3 objectives). Score each miss by its keyed domain above.*

**Overall % = correct ÷ 45 × 100.** Real-exam pass ≈ 70% (32 correct). On this hardest tier, subtract ~5 points from your usual target when interpreting.

| Band | Reading |
|---|---|
| < 70% | Not ready — but on this tier, 65–69% with Mock 3 ≥ 80% is still workable; re-drill missed decision rules |
| 70–79% | Borderline-to-solid — review every miss's buried constraint |
| 80–84% | On track — you are finding the buried constraints; clean up factual gaps |
| 85–89% | Strong — exam-day performance should exceed this |
| 90%+ | Excellent — you are above exam difficulty; book it |

## Revision mapping (missed question → repo folder)

| Missed | Revise |
|---|---|
| Q4, Q11, Q17, Q25, Q33, Q43 | `01_design_applications/` (+ Agent Bricks §1 of `13_sources/research_agents_mcp_apps.md`) |
| Q3, Q8, Q14, Q21, Q37, Q41 | `02_data_preparation/` (+ §1.7 reranking / §1.3 sync in `13_sources/research_vector_search_serving.md`) |
| Q2, Q6, Q13, Q15, Q18, Q20, Q23, Q26, Q32, Q35 | `03_application_development/` (+ Agent Framework/Genie sections of `13_sources/research_agents_mcp_apps.md`) |
| Q9, Q31 | `03_application_development/` + `04_assembling_deploying/` (OBO auth: `AuthPolicy`, Apps `x-forwarded-access-token`) |
| Q1, Q7, Q12, Q16, Q22, Q27, Q29, Q36, Q40, Q45 | `04_assembling_deploying/` (+ `13_sources/research_vector_search_serving.md`) |
| Q10, Q24, Q34, Q42 | `05_governance/` (+ §6/§8 of `13_sources/research_mlflow_eval_monitoring.md`) |
| Q5, Q19, Q28, Q30, Q38, Q39, Q44 | `06_evaluation_monitoring/` (+ `13_sources/research_mlflow_eval_monitoring.md`) |
| Buried-constraint technique | `00_exam_strategy/OFFICIAL_SAMPLE_ANALYSIS.md` (meta-patterns section) |
