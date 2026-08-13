# MOCK 5 — FINAL READINESS: ANSWER KEY

Do not open until you have answered all 45 questions. Domains: D1 Design (6) · D2 Data Prep (6) · D3 App Dev (14) · D4 Assembling/Deploying (10) · D5 Governance (4) · D6 Eval/Monitoring (5).

---

**Q1 — C** · Domain 1
Knowledge Assistant is the declarative Agent Bricks capability for document Q&A with citations over UC-volume files, improved via SME natural-language feedback (Guidelines) — exactly this scenario, with no ML engineers needed. Custom LLM specializes text tasks (not doc Q&A), a hand-built LangGraph agent contradicts "no ML engineers," and Genie is for structured tables, not PDFs.
*Decision rule:* Doc Q&A + citations + no-code + SME feedback ⇒ Agent Bricks Knowledge Assistant.

**Q2 — B, D** · Domain 2
Record count = number of chunks, a function of chunking only. Bigger chunks split the corpus into fewer pieces; less overlap means less duplicated text re-embedded — both cut the count. Changing embedding dimension (A) shrinks vector SIZE per record, not the number of records; more overlap (C) increases count; `num_results` (E) is a query-time parameter.
*Decision rule:* Vector COUNT ← chunk size ↑ and overlap ↓. Vector SIZE ← embedding dimension. Never mix the axes.

**Q3 — A** · Domain 3
Evaluation (`mlflow.genai.evaluate()`) is the pre-deployment quality gate over a curated dataset with expectations; production monitoring runs the same scorers on a sampled subset of live traces after deployment and alerts on regressions. The other options invert or conflate the phases.
*Decision rule:* Curated data + gate = evaluation (pre-deploy); live traffic + sampling + alerts = monitoring (post-deploy). Same scorers can serve both.

**Q4 — C** · Domain 4
External MCP servers are wired through Unity Catalog HTTP connections: Databricks stores the credential, handles OAuth/token refresh, and the agent never sees the key. Env vars, code constants, and prompts all expose a long-lived secret to code, repos, or logs.
*Decision rule:* External MCP credential ⇒ the UC connection backing the integration — never in agent code, config-in-repo, or prompts.

**Q5 — B, E** · Domain 6
Only Correctness (response vs expected_response/expected_facts) and RetrievalSufficiency (does context contain the facts needed for the expected answer) require `expectations`. RetrievalGroundedness, Safety, and RelevanceToQuery all run from inputs/outputs/trace alone.
*Decision rule:* Ground truth needed ⇒ Correctness, RetrievalSufficiency (and ToolCallCorrectness). Everything else judges without it.

**Q6 — D** · Domain 1
Long text compressed into a short faithful text is summarization — the most specific matching category. Classification outputs a label, NER extracts entities, sentence segmentation just splits text.
*Decision rule:* Pick the MOST specific task category: long→short text = summarization; fixed label = classification; fields out = extraction.

**Q7 — B** · Domain 3
The smallest model whose context length covers the 900-token chunks wins: 512 truncates; 8K/32K contexts and larger sizes buy nothing for these chunks while costing latency, memory, and vector storage.
*Decision rule:* Choose the SMALLEST embedding model with context length ≥ max chunk tokens, unless quality is explicitly prioritized.

**Q8 — A** · Domain 4
Latency-critical + high QPS + continuous freshness all point to standard: storage-optimized adds ~250 ms per query, does not support high-QPS workloads, and supports triggered sync ONLY (so C is impossible). 70M vectors is far under standard's ~320M @768-dim capacity. D solves a problem nobody stated and inflates storage.
*Decision rule:* Latency/QPS/continuous-sync requirements ⇒ standard. Storage-optimized = huge scale + cost savings, paid for with latency and triggered-only freshness.

**Q9 — B** · Domain 5
AI Gateway guardrails safety filtering blocks harmful/unsafe content at the endpoint — a platform-level control requiring no app redeploy. Fine-tuning is slow and unreliable for adversarial input, temperature does not stop jailbreaks, and client-side blocklists are trivially bypassed.
*Decision rule:* "Block malicious/unsafe content, no app change" ⇒ AI Gateway guardrails on the endpoint.

**Q10 — D** · Domain 2
Scanned images have no embedded text layer — pypdf's empty strings prove it — so OCR (pytesseract) is required. BeautifulSoup parses HTML markup, scrapy crawls sites, python-docx reads Word files; none read pixels.
*Decision rule:* Match package to source format: pixels/scans → OCR; HTML → BeautifulSoup; crawling → scrapy; text-layer PDFs → pypdf; DOCX → python-docx.

**Q11 — C** · Domain 3
"My usage this month" is a per-account structured lookup — a Genie space over the usage tables, added as a sub-agent, answers it with governed SQL. Vector-indexing CSVs makes keyed lookups semantic guesses, fine-tuning bakes volatile facts into weights, and more retrieval of documents cannot produce an account-specific number.
*Decision rule:* Specific value keyed by an ID ⇒ structured lookup (Genie/table/tool), never RAG documents, never fine-tuning.

**Q12 — B** · Domain 4
UC registration = `mlflow.set_registry_uri("databricks-uc")` + three-level `catalog.schema.model` naming; versions are numbered and aliases (e.g., `@champion`) give mutable deployment pointers. Workspace-registry stages are the legacy pattern; volumes provide no registry semantics; `agents.deploy()` takes a UC-registered model name and version.
*Decision rule:* Model governance on Databricks ⇒ UC registry, three-level name, aliases instead of stages.

**Q13 — D** · Domain 6
Wild inter-rater variance means the measurement instrument (rubric) is under-specified — define rubrics, calibrate SMEs on shared examples, then use the aligned labels. Averaging launders noise, keeping unanimous cases discards exactly the hard examples, and an LLM judge without calibrated human labels has no ground truth to validate against.
*Decision rule:* High SME disagreement ⇒ rubric + calibration FIRST. Never average, never drop disputed cases, never crown an uncalibrated LLM judge.

**Q14 — A** · Domain 1
Documents-in, structured-table-out per a defined schema (with enum fields) is precisely Agent Bricks Information Extraction — one row of extracted fields per document. Knowledge Assistant answers questions rather than producing a table; Supervisor orchestrates agents; Genie needs structured data to start from.
*Decision rule:* Unstructured docs → structured table at scale ⇒ Information Extraction.

**Q15 — A, D** · Domain 2
Where labels exist, classic rank metrics (recall@k / precision@k) directly measure the retriever. Where they don't, the RetrievalRelevance LLM judge scores retrieved-context relevance from traces without ground truth. BLEU and perplexity evaluate generation/language modeling, not retrieval; tokens/sec is throughput, not quality.
*Decision rule:* Retrieval quality = rank metrics on labeled pairs + retrieval judges on unlabeled traffic. Generation metrics never measure the retriever.

**Q16 — C** · Domain 3
ResponsesAgent is the current recommended MLflow authoring interface (OpenAI Responses schema, streaming, multi-message tool-calling output). ChatAgent is its predecessor; ChatModel and StringResponse are deprecated.
*Decision rule:* Interface lineage: ChatModel (deprecated) → ChatAgent (previous) → ResponsesAgent (current answer).

**Q17 — B** · Domain 4
Batch guidance: submit the full dataset in a single `ai_query()` (or task-specific AI Function) against a Databricks-hosted foundation model endpoint — parallelization, retries, and scaling are handled automatically; `failOnError => false` keeps one bad row from killing the job. Hand-rolled micro-batching reduces throughput, and per-row REST loops or streaming replays are operationally worst.
*Decision rule:* Millions of rows, offline cadence ⇒ one ai_query/AI Functions SQL statement on a databricks-hosted endpoint — not hand-managed loops or always-on real-time serving.

**Q18 — C** · Domain 5
The requirement targets generated responses with zero code changes: AI Gateway PII detection with output mode Mask redacts PII in responses at the serving layer (and output guardrails work here because responses are non-streaming). UC column masks protect table reads — the index/context and generation path already carry the text. The Safety judge detects, it doesn't redact; app-side regex is a code change.
*Decision rule:* Masking layer follows the leak path: data-at-rest/query → UC column masks/ABAC; model requests/responses → AI Gateway PII guardrail (Block or Mask).

**Q19 — B** · Domain 1
Multi-stage reasoning design = define each tool with a clear description AND enforce the required order, gating the sensitive lookup on verification output. Parallel execution violates the compliance constraint, one mega-tool destroys composability and auditability, and retrieval-first ignores the dependency structure.
*Decision rule:* Order tools by data dependency + policy gates; any authorization step precedes the action it guards.

**Q20 — A** · Domain 3
Few-shot examples demonstrating the exact target format, plus an explicit instruction, are the standard baseline→desired-output shift. Temperature adds variance rather than format compliance; fine-tuning is premature for a formatting issue; max_tokens controls length, not structure.
*Decision rule:* Wrong FORMAT ⇒ prompt work (instruction + examples) before any training; show, don't just tell.

**Q21 — D** · Domain 2
Structure-aware header-based chunking respects the document's own boundaries, keeps clauses whole, and attaches section-path metadata for context and filtering. Smaller/sentence chunks fragment worse; whole-document embeddings exceed context and dilute similarity.
*Decision rule:* Documents with explicit structure (headers/sections) ⇒ split on structure, not fixed token windows; carry section metadata.

**Q22 — C** · Domain 4
Deployed agents access Databricks resources through automatic auth passthrough: resources declared via `resources=` at `log_model` time get short-lived credentials provisioned at deployment. Notebook runs used the developer's identity, which is why it "worked locally." PATs are the anti-pattern; blanket grants don't fix the missing credential; retries can't fix 403s.
*Decision rule:* Works in notebook, 403 in serving ⇒ missing `resources` declaration at logging time.

**Q23 — B** · Domain 6
The `@scorer` decorator is the one custom-scorer form supported in BOTH offline evaluation and production monitoring (registered from a notebook, then `.register()` + `.start(ScorerSamplingConfig(...))`). Class-based Scorer subclasses are not supported for production monitoring; `@metric`/`model_type="databricks-agent"` is the deprecated MLflow 2 pattern; a cron+regex job is unmanaged duplication.
*Decision rule:* Custom check in dev AND prod ⇒ notebook-defined `@scorer` function, registered and started with a sampling config.

**Q24 — D** · Domain 1
Multi-Agent Supervisor exists exactly for this: orchestrate existing Genie spaces, Knowledge Assistants, endpoints, and UC functions with routing + synthesis, minimal code, and end users needing explicit permission on each sub-agent. Hand-built LangGraph adds unneeded engineering; one mega-index destroys the structured/unstructured split; Custom LLM is not an orchestrator.
*Decision rule:* Existing agents/tools + routing + synthesis + least code ⇒ Multi-Agent Supervisor.

**Q25 — B, E** · Domain 3
A smaller-but-sufficient LLM cuts generation time (the dominant term), and trimming retrieved context reduces input tokens the LLM must process — both direct latency wins. Storage-optimized endpoints ADD ~250 ms; the reranker ADDS per-query work; more `num_results` increases context and slows generation.
*Decision rule:* Latency levers: smaller adequate model + fewer input tokens. Reranking/hybrid/storage-optimized all SPEND latency, never save it.

**Q26 — A** · Domain 4
Per-user data entitlements + no long-lived tokens = Databricks Apps user authorization (on-behalf-of): the platform forwards a short-lived, downscoped user token via `x-forwarded-access-token`, and the backend calls the endpoint with the user's identity so UC permissions apply per viewer. App-SP-only over-exposes; PATs or shared API keys in the browser are the classic traps.
*Decision rule:* "Per-user permissions" ⇒ user identity (OBO), not app identity; browser never holds a credential.

**Q27 — C** · Domain 2
This is the built-in reranker's design point: RAG agents at low-to-moderate QPS where LLM latency dominates — it overfetches ~50 candidates and reranks (roughly 15% quality lift) well within the ~1 s budget. A custom cross-encoder is the fallback for <100 ms search-bar budgets, not here; reranking neither requires hybrid nor is obviated by good embeddings.
*Decision rule:* Quality lift with latency headroom ⇒ built-in `databricks_reranker`; sub-100 ms budget ⇒ lightweight custom cross-encoder; no headroom at all ⇒ upfront levers (better embeddings).

**Q28 — B** · Domain 6
AI Gateway-enabled inference tables are the recommended path: every request/response payload lands in a UC Delta table (within ~1 hour, 1 MiB payload cap) — SQL-queryable, governed, zero app changes, and joinable with labels for eval sets. Experiments cap around 100K traces with limited querying; CSV/stdout logging is ungoverned.
*Decision rule:* Full payload capture for a live endpoint ⇒ AI Gateway inference tables (UC Delta, ~1 h landing).

**Q29 — A** · Domain 1
Format-eliciting prompting = explicit "output only JSON," the exact schema, and a valid worked example. Vague asks under-specify; temperature alone changes nothing about structure; regex-after-the-fact accepts unreliable output instead of eliciting reliable output.
*Decision rule:* Strict machine-readable output ⇒ instruction + schema + example in the prompt (and structured-output features where available).

**Q30 — C, E** · Domain 4
UC-governed NL-over-tables is already served by the managed Genie MCP server — use managed when it exists. The SOAP service has no managed or external server, which is the one legitimate case for a custom MCP server, hosted on Databricks Apps with an HTTP-compatible (streamable HTTP) transport. Wrapping the tables yourself rebuilds a managed capability; nightly caches go stale; browser automation is fragile.
*Decision rule:* Managed exists → use managed; third-party server exists → external + UC connection; nothing exists → custom MCP on Apps. Never rebuild what's managed.

**Q31 — B** · Domain 3
RetrievalSufficiency failing while groundedness passes means the model faithfully uses context that is INCOMPLETE — because chunking truncates clauses and tables. The fix is upstream: structure-aware, larger chunks and a re-index. More `num_results` retrieves more fragments, not whole clauses; judge-swapping and temperature dodge the measured defect.
*Decision rule:* Groundedness OK + Sufficiency failing ⇒ retrieval/chunking problem. Fix the chunks, not the judge and not generation.

**Q32 — D** · Domain 5
Legal/licensing review precedes ingestion: commercial use of scraped third-party content must be permitted by the source's license/terms, else obtain licensed data. "Internal" is irrelevant here (it powers a paid product), prompt attribution satisfies nothing, and robots.txt is a crawling courtesy, not a content license.
*Decision rule:* Before ingesting any external source: verify the license permits your use; no license ⇒ replace the source, don't ingest.

**Q33 — B** · Domain 3
"Single pass over ~120K tokens" makes context window the decisive model-card attribute — only the 200K-context model can do the job at all. Benchmark scores and parameter counts are irrelevant if the document doesn't fit.
*Decision rule:* Hard capability constraints (context length, modality, tool support) eliminate first; optimize quality/cost only among models that CAN do the task.

**Q34 — A** · Domain 4
Delta Sync indexes on standard endpoints require Change Data Feed enabled on the source Delta table so incremental changes sync. A precomputed embeddings column is the SELF-managed variant; storage-optimized is a different endpoint type, not a prerequisite; external tables are unrelated.
*Decision rule:* Delta Sync + standard endpoint ⇒ CDF on the source table. Managed embeddings = you give text + model endpoint; self-managed = you give the vector column.

**Q35 — A, D** · Domain 6
Attribution: AI Gateway usage tracking writes per-request token counts to `system.serving.endpoint_usage`, and `usage_context` tags requests for team-level cost allocation. Hard limits: AI Gateway rate limits (QPM/TPM) scoped per user group cap consumption. Disabling logging saves pennies and destroys observability; blanket provisioned throughput raises fixed cost; temperature is not a cost control.
*Decision rule:* Cost story = see it (usage tracking + system tables + usage_context) AND cap it (gateway rate limits). Pick one lever from each half.

**Q36 — C** · Domain 2
Extraneous boilerplate must be removed BEFORE chunking/indexing: parse the HTML and strip nav/footer/banner elements so only main content is embedded. Diluting with bigger chunks or hoping the LLM ignores noise leaves polluted vectors that keep winning retrieval; more results retrieves more noise.
*Decision rule:* Garbage in the index cannot be fixed downstream — filter extraneous content at ingestion.

**Q37 — B** · Domain 3
Prompt augmentation: resolve the user's structured attributes and classified intent at request time and inject them into the prompt template. Per-segment fine-tunes and bigger models are wildly disproportionate; asking the user to restate known data is bad UX and unreliable.
*Decision rule:* Personalization from known data ⇒ augment the prompt with retrieved fields/intent at runtime, not training and not user burden.

**Q38 — C** · Domain 3
Apply constraints first: quality ≥ 0.85 eliminates X (0.84); p95 ≤ 2 s eliminates W (3.4 s). Y and Z both qualify; Y costs $2.00 vs Z's $3.50, so Y wins. Z's higher quality is irrelevant once the bar is met — the tiebreaker is cost.
*Decision rule:* Hard constraints filter; the stated optimization objective (here: cost) decides among survivors. Never pay for quality above the stated bar.

**Q39 — A** · Domain 4
Aliases are mutable pointers to immutable versions: repointing `production` to the prior version rolls back instantly with no code deploy, because the app loads by alias. Git revert forces a redeploy; registry versions are immutable so "overwrite" isn't a thing; deleting the prompt breaks the app.
*Decision rule:* Prompt promote/rollback ⇒ repoint the alias. Any answer involving "overwrite" or "redeploy the app" is wrong.

**Q40 — D** · Domain 3
Two hard capability requirements are buried in the scenario: invoking APIs mid-conversation (function/tool calling) and 25 locales (multilingual). Only Model S has both. P, Q, and R each fail one requirement no matter how strong their benchmarks.
*Decision rule:* Extract required capabilities from the scenario's verbs ("invoke APIs" = tool calling; "25 locales" = multilingual); eliminate any model missing one.

**Q41 — B** · Domain 3
Qualitative pre-metric assessment is what the Review App's interactive chat mode ("vibe checks") is for: stakeholders converse with the agent, probe edge cases, and their impressions attach to traces as feedback. BLEU is a poor proxy for open-ended quality; production-first is backwards; raw payload reading captures nothing systematically.
*Decision rule:* Human qualitative probing before metrics ⇒ Review App chat mode; structured labeling later ⇒ labeling sessions.

**Q42 — C** · Domain 4
Durable, transactional, low-latency conversational state for a custom agent is the Lakebase (managed Postgres) pattern — LangGraph checkpointing with thread IDs is the documented approach. In-memory state dies with the pod, a vector index is for similarity not transactional state, and MLflow artifacts are not an operational datastore.
*Decision rule:* Agent memory/session state ⇒ Lakebase (self-managed OLTP) or managed memory stores — not vector indexes, not experiment artifacts. ("Online tables" answers are stale.)

**Q43 — A** · Domain 3
`VectorSearchRetrieverTool` from `databricks-langchain` wraps a Vector Search index as a LangChain-native retriever tool with Databricks auth handled (and reranker support). Raw REST in a prompt isn't a tool integration; `ai_query` is a SQL surface; `UCFunctionToolkit` exposes UC functions, not indexes.
*Decision rule:* LangChain + Databricks resource ⇒ the matching `databricks-langchain` component (index → VectorSearchRetrieverTool; UC function → UCFunctionToolkit; Genie → GenieAgent).

**Q44 — B** · Domain 5
Problematic source text is handled at ingestion: exclude or replace vendor-internal and outdated articles (metadata tagging, sanitized approved versions) so the index only contains servable content. Prompt-level "ignore" instructions are unreliable disclosure controls, temperature is unrelated, and disclaimers after wrong answers are not a remedy.
*Decision rule:* Concerns with source text (internal-only, outdated, offensive, unlicensed) ⇒ curate/replace/exclude at the corpus level, never patch with prompts.

**Q45 — D** · Domain 3
The Conversation API is asynchronous: `start-conversation` (or a follow-up message POST) returns identifiers, the app polls the message status (IN_PROGRESS → COMPLETED with backoff), then fetches results via the query-result attachment endpoint. There is no synchronous rowset response and no push channel; writing your own SQL bypasses Genie entirely.
*Decision rule:* Genie Conversation API = POST, poll status, fetch attachment — a polling contract, not request/response rows.

---

## Scoring worksheet

Score 1 point per question; multi-selects (Q2, Q5, Q15, Q25, Q30, Q35) score only if BOTH letters are correct.

| Domain | Questions | Count | Your score |
|---|---|---|---|
| D1 Design | 1, 6, 14, 19, 24, 29 | 6 | /6 |
| D2 Data Prep | 2, 10, 15, 21, 27, 36 | 6 | /6 |
| D3 App Dev | 3, 7, 11, 16, 20, 25, 31, 33, 37, 38, 40, 41, 43, 45 | 14 | /14 |
| D4 Assembling/Deploying | 4, 8, 12, 17, 22, 26, 30, 34, 39, 42 | 10 | /10 |
| D5 Governance | 9, 18, 32, 44 | 4 | /4 |
| D6 Eval/Monitoring | 5, 13, 23, 28, 35 | 5 | /5 |
| **Total** | | **45** | **/45** |

Overall % = (total ÷ 45) × 100. Any domain below 60% ⇒ re-study that folder before the next mock regardless of overall score.

### Bands

| Overall | Reading |
|---|---|
| < 70% | Not ready — return to domain folders and the question bank; retake an earlier mock first |
| 70–79% | Borderline — likely fail territory on a live form; targeted revision of missed domains |
| 80–84% | Close — drill the decision rules behind every miss; another unseen mock required |
| 85–89% | Ready — passing with margin; confirm with the two-mock gate below |
| 90%+ | Strongly ready — final revision + rest, sit the exam |

**Gate:** sit the real exam only after scoring **≥85% on two consecutive UNSEEN mocks**. If this Mock 5 result is your second consecutive ≥85%, book it. Log every miss in `../../12_final_revision/MISTAKE_LOG.md` with its error class (K/C/D/R/T/M — defined in `../MOCK_ANSWERS.md`).
