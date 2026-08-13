# MOCK 3 — ANSWER KEY

Domains: **D1** Design Applications (14%) · **D2** Data Preparation (14%) · **D3** Application Development (30%) · **D4** Assembling & Deploying (22%) · **D5** Governance (8%) · **D6** Evaluation & Monitoring (12%). Multi-selects score only if BOTH letters are chosen.

---

**Q1 — B, D** *(D3)*
AI Gateway guardrails are exactly the serving-layer control requested: the safety-filtering toggle blocks toxic/harassing content, and PII detection with mode `Mask` on responses redacts names, emails, and payment data before they reach the player. Temperature/max_tokens shape style, not safety; fine-tuning and prompt pleas are neither enforceable nor serving-layer.
**Decision rule:** "Enforced at the serving layer, no code change" ⇒ AI Gateway guardrails (Safety toggle; PII None/Block/Mask).

**Q2 — C** *(D2)*
The manuals have exploitable structure, and the failure is chunks severed from their headings — so chunk on section boundaries and carry the heading path as prefix + metadata. Tiny chunks (A) worsen context loss, heavy overlap (B) duplicates text without guaranteeing headings, and whole-document chunks (D) blow past embedding context limits.
**Decision rule:** Structured documents ⇒ structure-aware chunking with section-path metadata, not fixed-size tuning.

**Q3 — B** *(D4)*
400M vectors @768d exceeds standard-endpoint capacity (~320M) and the scenario stacks every storage-optimized signal: cost priority, tolerance for ~250 ms extra latency, low QPS, nightly batch refresh. Storage-optimized supports triggered sync only, scheduled after the pipeline; D is invalid (no continuous sync on storage-optimized) and C fights capacity with extra cost and complexity.
**Decision rule:** Cost-sensitive + latency-tolerant + batch refresh + >320M vectors ⇒ storage-optimized + triggered sync.

**Q4 — D** *(D1)*
Routing to one of eight fixed queues is a text-classification task: constrain the model to return exactly one label from the closed set so downstream code can consume it. Deterministic prose (A), summaries (B), and "mention a queue somewhere" (C) all leave unparseable or unconstrained output.
**Decision rule:** Fixed label set ⇒ classification with an enumerated output, never open-ended generation.

**Q5 — B, E** *(D6)*
`Correctness` compares the answer to `expected_response`/`expected_facts`, and `RetrievalSufficiency` checks retrieved context against the expected answer — both need `expectations`. `RelevanceToQuery`, `Safety`, and `RetrievalGroundedness` judge the response against the query/trace alone.
**Decision rule:** Ground truth required only by Correctness, RetrievalSufficiency (and ToolCallCorrectness); everything else runs label-free.

**Q6 — A** *(D3)*
The context length must cover the 1,000-token chunks, then cost/latency picks the smallest qualifying model: 1,024-ctx at 0.3 GB/512d. B truncates chunks (512 < 1,000); C and D satisfy length but overpay in latency, memory, and vector storage against an explicit cost/latency priority.
**Decision rule:** Smallest embedding model whose context ≥ max chunk tokens, unless quality is explicitly prioritized.

**Q7 — C** *(D4)*
Automatic authentication passthrough works by declaring dependent resources in `resources=` at `log_model` time; deployment then mints short-lived, auto-rotated credentials for the index and endpoint. PATs (A) are the anti-pattern, world-readable grants (B) destroy least privilege, and retries (D) cannot fix authorization.
**Decision rule:** Deployed agent 403s on Databricks resources ⇒ check the `resources` declared at logging time.

**Q8 — B** *(D2)*
Boilerplate that pollutes the top-k is a corpus-quality problem: filter ad segments and boilerplate during ingestion so they are never chunked or embedded. Reranking (D) is a real technique at the wrong stage — it burns query-time work compensating for garbage that should not be in the index; A and C misstate how reranking works.
**Decision rule:** Systematic junk content ⇒ remove at ingestion (data prep), not at query time.

**Q9 — C** *(D3)*
Apply constraints in order: quality ≥ 0.80 eliminates Z; p95 < 900 ms eliminates W and X; among survivors, lowest cost ⇒ Y. W is the "best quality" trap and X the near-miss that fails the buried latency budget by 150 ms.
**Decision rule:** Filter models by every hard constraint first, then optimize the stated objective (here, cost) among survivors.

**Q10 — D** *(D5)*
Mask on requests redacts PII before the payload leaves for the external provider while letting the request proceed — satisfying both "PII never leaves" and "no failed requests." Block (B) meets compliance but rejects traffic; response-side controls (A) act after data has already left; safety filtering (C) targets harmful content, not PII.
**Decision rule:** PII must not reach the model but flow must continue ⇒ input-side PII detection, mode Mask (Block only when rejecting is acceptable).

**Q11 — A** *(D1)*
Deterministic, keyed facts (limits by desk/date) are fetched first, unstructured policy context second, and the LLM synthesizes last from verified inputs. Generating before tool calls (C) invites hallucination; retrieval-first (B) delays the keyed lookup the question hinges on; all-parallel-always (D) wastes cost and lets the LLM improvise.
**Decision rule:** Order tools deterministic-lookup → retrieval → synthesis; the LLM composes results, it doesn't guess then verify.

**Q12 — B** *(D4)*
The documented batch pattern is one `ai_query()` over the whole table against a Databricks-hosted (`databricks-`-prefixed) endpoint — AI Functions handle parallelization, retries, and scaling — with `failOnError => false` so a single bad row cannot kill a 2.1M-row job. Driver loops and manual micro-batching (A, C) reduce throughput; exporting (D) abandons governance.
**Decision rule:** Table-scale LLM inference ⇒ single `ai_query`/AI Functions statement, serverless, `failOnError=false`; never hand-rolled loops.

**Q13 — A, D** *(D3)*
The two documented augmentation levers here are classifying intent to steer template/instruction selection, and extracting entities to constrain retrieval — metadata filtering is called out as the biggest retrieval-quality lever. Temperature (B) adds noise, indiscriminate history (C) bloats tokens and dilutes relevance, and E pushes work onto the user.
**Decision rule:** Augment prompts by *deriving* signal from the user's text (intent → template, entities → filters/fields), not by adding volume.

**Q14 — D** *(D2)*
Scanned JPEG/PNG pages have no text layer; only OCR reads pixels, and pytesseract is the OCR package in the exam's package taxonomy. pypdf needs an embedded text layer, BeautifulSoup parses markup, scrapy crawls sites.
**Decision rule:** Match package to source format: images/scans ⇒ OCR (pytesseract); text-layer PDFs ⇒ pypdf; HTML ⇒ BeautifulSoup; crawling ⇒ scrapy.

**Q15 — A** *(D2 objective, tested via D3 evidence — score as D3)*
High groundedness with low sufficiency plus "facts just outside the chunk" means retrieval returns on-topic fragments that don't contain the full procedure: enlarge chunks or chunk section-aware with overlap so complete procedures co-locate. Smaller chunks (B) worsen fragmentation; the embedding model (C) isn't implicated when relevance is fine; D misreads a good score.
**Decision rule:** Sufficiency low + relevance/groundedness high ⇒ facts are being split by chunk boundaries: merge context (bigger/structure-aware chunks), don't change models.

**Q16 — B, E** *(D4)*
Managed capability exists for both needs: the managed Genie MCP server exposes the existing space, and the carrier's remote MCP server registers through a UC HTTP connection where Databricks stores the credential and runs the OAuth/refresh flow so the agent never sees it. Building a wrapper (A), hardcoding credentials (C), or caching to Delta (D) add code, risk, or staleness.
**Decision rule:** Managed MCP if it exists → external MCP via UC connection for third-party servers → custom MCP only when nothing covers the capability; credentials never live in agent code.

**Q17 — C** *(D1)*
Unlabeled documents → structured table per a defined schema is precisely Agent Bricks Information Extraction, with platform-managed optimization and no ML engineering. Knowledge Assistant (A) is Q&A, not tabular output at scale; a custom agent (B) contradicts "no ML engineers"; Custom LLM (D) specializes text generation, not doc-to-row extraction.
**Decision rule:** "Many unlabeled docs ⇒ one structured row each, per schema" ⇒ Information Extraction; "Q&A with citations" ⇒ Knowledge Assistant.

**Q18 — B** *(D3)*
`VectorSearchRetrieverTool` from `databricks-langchain` is the supported integration: Databricks auth, MLflow tracing, and new capabilities like the built-in reranker arrive without code changes. Hand-rolled REST (A) and shell-outs (C) keep the maintenance burden; D is not a retriever for Vector Search.
**Decision rule:** On-platform LangChain retrieval ⇒ the `databricks-langchain` tooling, not hand-rolled HTTP.

**Q19 — D** *(D6)*
AI Gateway inference tables populate within about an hour of a request; 10 minutes after launch, absent rows are expected behavior. They log successes and failures (A wrong), the payload cap is 1 MiB on payload size not a 100 KB row limit dropping everything (B), and no separate ingestion job exists to schedule (C).
**Decision rule:** Inference tables are near-real-time-ish (~1 h), at-least-once, 1 MiB payload cap — never treat a <1 h gap as data loss.

**Q20 — A** *(D3)*
Live aggregates over governed tables need NL-to-SQL, which is Genie's job: bind a `GenieAgent` sub-agent to the space and declare `DatabricksGenieSpace` for auth passthrough. A vector index over CSV exports (B) makes structured data stale and unqueryable-by-aggregate; estimating (C) fabricates; a Knowledge Assistant (D) answers from documents.
**Decision rule:** Structured/aggregate questions in a multi-agent system ⇒ Genie space sub-agent; documents ⇒ RAG/KA. Never embed tables to fake SQL.

**Q21 — C** *(D2)*
The valid sequence is parse/clean → chunk with IDs/metadata → write to a UC Delta table with Change Data Feed enabled → create the Delta Sync index pointing at that table plus an embedding endpoint. CDF is a prerequisite for sync on standard endpoints, so enabling it "after the first sync" (B) or skipping the Delta table entirely (A, D) fails.
**Decision rule:** Delta Sync index (standard): CDF-enabled source table must exist *before* index creation; chunk IDs and metadata are written with the chunks.

**Q22 — B** *(D4)*
Aliases are mutable pointers over immutable versions: repointing `production` from v7 to v6 is instant, auditable, and needs no deploy because the app loads by alias. Redeploying containers (A) is slow and couples prompt to release; versions are immutable so C is impossible; deleting the prompt (D) destroys history.
**Decision rule:** Prompt rollback/promotion ⇒ repoint the alias; any answer that edits, overwrites, or deletes versions is wrong.

**Q23 — D** *(D3)*
Scoring live customer traffic is monitoring — a post-deployment activity on sampled traces — not a pre-deployment certification input; releases are gated on curated-dataset evaluation. A, B, and C are correctly phased.
**Decision rule:** Curated data + gate = evaluation (pre-deploy); live traffic + sampling + alerts = monitoring (post-deploy). Any "live traffic before release" pairing is miscategorized.

**Q24 — A, C** *(D5)*
Gateway safety filtering blocks harmful/jailbreak content at the platform boundary, and per-user QPM rate limits cap the scripted 40k-request abuse — both are configuration, not retraining or app changes. Fine-tuning (B) is neither platform-level nor reliable against injection; obfuscation (D) and client-side validation (E) are security theater.
**Decision rule:** Malicious-input mitigations live at the gateway: safety filtering for content, rate limits for volume; never trust the client or the model to self-police.

**Q25 — A** *(D1)*
Format-eliciting prompting = state the schema explicitly, show a valid exemplar, and forbid non-JSON output. Temperature 0 (B) makes prose deterministic, not structured; vague instructions (C) under-specify; more tokens (D) invites JSON *plus* prose, which still breaks parsers.
**Decision rule:** Structured output from prompting ⇒ explicit schema + example + "output only the format"; determinism knobs don't create structure.

**Q26 — C** *(D3)*
The model is accurate but off-format — the cheapest, fastest lever is a constrained prompt with a one-shot exemplar. Fine-tuning (A) and a bigger model (B) spend heavily on a problem prompting solves; a second LLM pass (D) doubles cost and latency for the same effect.
**Decision rule:** Baseline is right-content/wrong-form ⇒ prompt engineering first; escalate to fine-tuning only after prompting demonstrably fails.

**Q27 — B** *(D4)*
Custom-framework agents needing durable, low-latency, transactional per-thread state with direct SQL map to the documented pattern: LangGraph checkpointing on Lakebase (managed Postgres) keyed by thread ID. Vector indexes (A) do semantic recall, not exact state; Delta-over-warehouse (C) is analytical, not OLTP; traces (D) are observability, not a state store.
**Decision rule:** Conversational state for custom agents ⇒ Lakebase (OLTP Postgres); semantic memory ⇒ managed memory/vector; analytics ⇒ Delta. Don't cross the lanes.

**Q28 — D** *(D2)*
`RetrievalRelevance` judges retrieved chunks against the query using an LLM judge and needs no labels — runnable today, retriever-only. recall@k (B) needs the very relevance labels they lack; `RetrievalSufficiency` (A) needs expected answers; `Correctness` (C) is end-to-end and also needs ground truth.
**Decision rule:** No labels + retriever-only signal ⇒ RetrievalRelevance; metrics with "@k" or "sufficiency/correctness" presuppose ground truth.

**Q29 — A** *(D3)*
Simple high-volume classification at 94% vs 95.5% for 40× the cost: take the smallest model that meets the quality bar — the exam's standing model-selection principle when the task is narrow and volume is high. B pays a prohibitive premium; C leaves the premium mostly intact; D doubles cost for marginal gain.
**Decision rule:** Match model size to task complexity; at high volume, smallest-adequate wins unless quality is explicitly the overriding constraint.

**Q30 — C** *(D6)*
Attribution comes from AI Gateway usage tracking (`system.serving.endpoint_usage` with `usage_context` tags per team); the hard ceiling comes from per-group rate limits. Inference tables (A) log payloads, not billing attribution; budgets (B) alert but do not enforce; client-side token counting with PATs (D) is both insecure and unauditable.
**Decision rule:** Attribution = usage tracking + usage_context/system tables; enforcement = gateway rate limits; budgets only notify.

**Q31 — B** *(D4)*
With only app (service-principal) identity, queries run as the SP, so UC row filters evaluate against the SP — every viewer sees the union of the SP's access. On-behalf-of-user authorization forwards the viewer's downscoped token so row filters bind per user. A and C are false; D re-implements security in app code, exactly what UC should own.
**Decision rule:** "Results must respect the *viewer's* permissions" ⇒ user (on-behalf-of) identity; app identity is for app-owned resources only.

**Q32 — D** *(D3)*
Qualitative assessment precedes measurement: SMEs probing the agent in Playground/Review App chat mode surfaces failure modes that then define label schemas and scorers. Jumping to 20 production scorers (A) automates before knowing what to measure; B is false; BLEU (C) is not a meaningful gen-AI quality signal here.
**Decision rule:** New agent ⇒ qualitative vibe-check with SMEs first; instrument quantitatively only after failure modes are understood.

**Q33 — A** *(D1)*
The goal decomposes into concrete inputs the planner has (question, part number, aircraft type) and outputs that drive the decision (availability + lead time + certified alternatives). B is unmeasurable, C confuses corpus with input, D answers a question nobody asked.
**Decision rule:** Pipeline I/O must name the fields users supply and the decision-ready outputs tied to the business metric — reject vague or mis-scoped I/O.

**Q34 — C** *(D5)*
"Internal editorial use only" is a contractual scope; serving the content to external customers — even as excerpts with attribution — exceeds it. Fair-use hand-waving (A) doesn't override contract terms; B and D confuse storage/governance with licensed use.
**Decision rule:** Data-source licensing binds the *use*, not the quote length or storage location; out-of-scope use ⇒ renegotiate or exclude the source.

**Q35 — B** *(D3)*
`ResponsesAgent` is the current recommended interface: OpenAI Responses schema, streaming via `predict_stream()`, intermediate tool-calling messages, works over any framework. `ChatModel` and `SplitChatMessageRequest`/`StringResponse` (A, D) are deprecated generations; a bare sklearn-flavored function (C) has no agent schema.
**Decision rule:** Current agent authoring = ResponsesAgent (ChatAgent is previous-gen, ChatModel deprecated); if an option names a deprecated interface, it's the near-miss.

**Q36 — B, D** *(D4)*
CI/CD here = data freshness wired into the pipeline (triggered sync as the workflow's final task) and gated prompt promotion via alias repointing. Continuous sync doesn't exist on storage-optimized endpoints (A); overwriting prompt versions (C) destroys rollback; full index rebuilds per deploy (E) confuse app releases with data refreshes.
**Decision rule:** "Overwrite" is always wrong; index freshness belongs to the data pipeline (triggered sync), prompt promotion to registry aliases.

**Q37 — D** *(S2 reranking objective — score as D2)*
Right passages in the top-50 but not top-5, low QPS, LLM-dominated latency: the built-in `databricks_reranker` overfetches ~50 candidates and reorders them in well under a second — exactly the documented sweet spot. Storage-optimized (A) changes capacity/latency, not ranking; stuffing 50 chunks into the prompt (B) explodes tokens; higher-dimension embeddings (C) are a blunt, costly retrain of the wrong component.
**Decision rule:** Good recall, bad top-k precision, latency headroom ⇒ reranker; sub-100 ms budgets ⇒ lightweight cross-encoder instead.

**Q38 — A** *(D3)*
Defense in depth without retraining: gateway input filtering, prompt structure that keeps user text as data, and least-privilege tool/credential scope so a successful injection can't do damage. Fine-tuning as the sole control (B) is unreliable and slow to iterate; regex blocklists (C) are trivially bypassed; temperature (D) is unrelated to instruction-following attacks.
**Decision rule:** Injection defense = layers (gateway filter + prompt boundaries + least privilege); any single-layer or model-only answer loses.

**Q39 — C** *(D6)*
Production monitoring supports `@scorer`-decorated functions defined/registered from a Databricks notebook; class-based `Scorer` subclasses are not supported there, so one decorated function serves both `mlflow.genai.evaluate()` and registered monitoring. B invents a split; D can't run judge logic.
**Decision rule:** Scorer must run in monitoring too ⇒ `@scorer` function from a notebook; class-based Scorers are offline-only.

**Q40 — B** *(D4)*
A custom pyfunc packages pre-processing → chain invocation → post-processing inside one `predict()`, logged and registered as a single UC model so every consumer gets identical behavior. Client-side logic (A) fragments correctness across apps; two endpoints (C) double latency and ops; documentation-enforced SQL functions (D) enforce nothing.
**Decision rule:** Pre/post-processing that must always run ⇒ inside the pyfunc `predict()`, one deployable unit.

**Q41 — D** *(D3)*
A "research/non-commercial only" license excludes the model from a commercial product, full stop — model-card reading includes the license field, and hosting location (B) or "serving isn't redistribution" theories (C) don't change licensed scope. Pick a permissively licensed model.
**Decision rule:** License gate first, benchmarks second; a model you may not use commercially scores zero regardless of leaderboard position.

**Q42 — A** *(D5)*
Gateway masking operates on request/response payloads in flight; the corpus, embeddings, and index still hold plaintext PII, visible to anything reading the index and re-surfaced in retrieved chunks. Remediation belongs in the data path: redact/mask before chunking and embedding (with UC masks/cleaning). B accepts stored exposure; C changes mode, not layer; D conflates encryption with redaction.
**Decision rule:** Gateway guardrails protect the serving path; PII in the *corpus* must be handled in data prep/UC — wrong-layer answers are the trap.

**Q43 — C** *(D1)*
Three working, governed capabilities need orchestration, not reconstruction: Multi-Agent Supervisor takes the Knowledge Assistant, Genie space, and custom endpoint as sub-agents with routing descriptions — minimal code, centralized governance. A and D rebuild or retrain what exists; B maximizes code ownership.
**Decision rule:** "Unify existing endpoints/spaces/assistants" ⇒ Multi-Agent Supervisor; build custom only for capabilities no managed component covers.

**Q44 — B** *(D6)*
`Correctness` needs expectation-type labels (expected facts/response), which come from labeling sessions with an expectation label schema in the Review App, then flow into the evaluation dataset. Thumbs ratings (A) are feedback-type — judgments, not ground truth; few-shot pasting (C) isn't evaluation data; `Guidelines` (D) checks criteria, it doesn't supply correctness ground truth.
**Decision rule:** Feedback = "was it good" (no GT); Expectation = "what should it be" (GT). Correctness consumes expectations only.

**Q45 — D** *(D4)*
Fine-tuned models require provisioned throughput, which is also the recommendation for production workloads needing performance guarantees and stricter security — three independent signals in the stem. Pay-per-token variants (A, B) don't serve custom fine-tunes with guarantees; an external endpoint (C) abandons the fine-tuned model entirely.
**Decision rule:** Fine-tuned model OR performance guarantees OR compliance-grade isolation ⇒ provisioned throughput; pay-per-token is for getting started and spiky low volume.

---

## Scoring worksheet

Score 1 point per question (multi-selects: both letters or 0). Fill the tally per domain:

| Domain | Questions | Count | Your correct |
|---|---|---|---|
| D1 Design Applications | 4, 11, 17, 25, 33, 43 | 6 | |
| D2 Data Preparation | 2, 8, 14, 21, 28, 37* | 6 | |
| D3 Application Development | 1, 6, 9, 13, 15, 18, 20, 23, 26, 29, 32, 35, 38, 41 | 14 | |
| D4 Assembling & Deploying | 3, 7, 12, 16, 22, 27, 31, 36, 40, 45 | 10 | |
| D5 Governance | 10, 24, 34, 42 | 4 | |
| D6 Evaluation & Monitoring | 5, 19, 30, 39, 44 | 5 | |
| **Total** | | **45** | |

*Q37 sits on the S2 reranking objective but is keyed under the domain tally above for a clean 6/6/14/10/4/5 split; treat Q15/Q37 misses as chunking/reranking revision either way.*

**Overall % = correct ÷ 45 × 100.** Passing the real exam needs ~70% (31.5 ⇒ 32 correct).

| Band | Reading |
|---|---|
| < 70% | Not ready — re-study weakest two domains before another mock |
| 70–79% | Borderline — pass is possible but not safe; drill decision rules |
| 80–84% | On track — patch specific missed objectives |
| 85–89% | Strong — polish numbers/limits and rare topics |
| 90%+ | Exam-ready — book it |

## Revision mapping (missed question → repo folder)

| Missed | Revise |
|---|---|
| Q4, Q11, Q17, Q25, Q33, Q43 | `01_design_applications/` (+ Agent Bricks sections of `13_sources/research_agents_mcp_apps.md`) |
| Q2, Q8, Q14, Q21, Q28 | `02_data_preparation/` |
| Q15, Q37 | `02_data_preparation/` + §1.7 of `13_sources/research_vector_search_serving.md` |
| Q1, Q6, Q9, Q13, Q26, Q29, Q38, Q41 | `03_application_development/` |
| Q18, Q20, Q23, Q32, Q35 | `03_application_development/` + Agent Framework/Genie sections of `13_sources/research_agents_mcp_apps.md` |
| Q3, Q7, Q12, Q16, Q22, Q27, Q31, Q36, Q40, Q45 | `04_assembling_deploying/` (+ `13_sources/research_vector_search_serving.md`) |
| Q10, Q24, Q34, Q42 | `05_governance/` (+ §6/§8 of `13_sources/research_mlflow_eval_monitoring.md`) |
| Q5, Q19, Q30, Q39, Q44 | `06_evaluation_monitoring/` (+ `13_sources/research_mlflow_eval_monitoring.md`) |
| Style/traps in general | `00_exam_strategy/OFFICIAL_SAMPLE_ANALYSIS.md` |
