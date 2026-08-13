# MOCK 1 — ANSWER KEY (Diagnostic)

Domains: D1 Design Applications · D2 Data Preparation · D3 Application Development · D4 Assembling & Deploying Applications · D5 Governance · D6 Evaluation & Monitoring

---

**Q1 — C** · Domain 3
Compressing a long text into a short, faithful text is the definition of summarization. NER extracts entities, classification outputs a label from a fixed set, and translation changes language — none produce a one-sentence gist.
*Decision rule:* Long text → short faithful text = summarization; pick the MOST SPECIFIC task category that matches.

**Q2 — B** · Domain 2
The sources are pixel images, so the extractor must perform OCR — pytesseract is the OCR package. BeautifulSoup parses HTML markup, pypdf reads a PDF's embedded text layer, and python-docx reads Word files; none read pixels.
*Decision rule:* Match the package to the SOURCE FORMAT: images/scans → OCR (pytesseract); HTML → BeautifulSoup; PDFs with a text layer → pypdf; DOCX → python-docx; mixed formats → unstructured.

**Q3 — A, C** · Domain 4
Declaring dependent resources (`DatabricksVectorSearchIndex`, `DatabricksServingEndpoint`) at `log_model()` time enables automatic authentication passthrough: Databricks provisions and rotates short-lived credentials for exactly those resources at serving time. PATs, admin refresh tokens, and hardcoded keys are long-lived credentials baked into the artifact — the anti-pattern every auth question punishes.
*Decision rule:* A deployed agent's access to Databricks resources comes from `resources=` declared at logging time (or `auth_policy` for on-behalf-of); any option embedding a long-lived credential is wrong.

**Q4 — D** · Domain 1
Documents-in → structured-table-out with a fixed schema and one row per document is exactly Agent Bricks Information Extraction. Knowledge Assistant is Q&A with citations, Multi-Agent Supervisor orchestrates existing agents, and Custom LLM specializes a model for text-transformation tasks.
*Decision rule:* Doc Q&A → Knowledge Assistant · docs → structured table → Information Extraction · orchestrate existing agents/endpoints → Multi-Agent Supervisor · specialize a model on domain text → Custom LLM.

**Q5 — D** · Domain 6
`Correctness` compares the response against provided ground truth (`expectations` with `expected_response`/`expected_facts`), so it cannot run without it. Safety, RelevanceToQuery, and RetrievalGroundedness judge the response against the input and/or the trace's retrieved context — no ground truth needed.
*Decision rule:* Only Correctness, RetrievalSufficiency (and ToolCallCorrectness) require ground truth; everything else runs label-free.

**Q6 — B** · Domain 3
The context length must cover the 800-token chunks, which eliminates A (512 truncates). Among the models that fit, latency priority selects the smallest — B. C and D satisfy length but pay for capacity the chunks never use.
*Decision rule:* Pick the SMALLEST embedding model whose context length ≥ max chunk tokens, unless quality is explicitly prioritized.

**Q7 — A** · Domain 4
Unity Catalog registration requires pointing MLflow at the UC registry (`databricks-uc`) and using the three-level `catalog.schema.model` name; versions and privileges are then UC-governed. The workspace registry with stages is the legacy pattern; volumes/DBFS paths give no registry semantics at all.
*Decision rule:* "Governed model registry" ⇒ UC registry: `set_registry_uri("databricks-uc")` + `catalog.schema.model`; stages are replaced by versions + aliases.

**Q8 — C** · Domain 2
The corpus is polluted: boilerplate got chunked and embedded, so it competes with real content at retrieval time. Cleaning at ingestion (parse the HTML, strip nav/banner/footer) removes the noise at its source; more results, bigger models, or more overlap all preserve — or amplify — the junk.
*Decision rule:* Garbage in the index ⇒ fix EXTRACTION/FILTERING before touching retrieval or model parameters.

**Q9 — B** · Domain 3
Evaluation is the pre-deployment activity: curated dataset, `mlflow.genai.evaluate()`, acts as a release gate. Monitoring is post-deployment: the same scorers sampled over live traffic with alerting.
*Decision rule:* Evaluation = pre-deploy, curated data, gate · Monitoring = post-deploy, live traffic, alert. Same scorers can serve both.

**Q10 — D** · Domain 5
Mask mode redacts detected PII while letting the request proceed — satisfying both "keep answering" and "no raw PII to the LLM". Block mode rejects requests (violates the availability objective); post-hoc deletion means PII already reached the model; prompt instructions don't stop the PII from entering the context.
*Decision rule:* PII must not flow but service must continue ⇒ Mask; PII must never be processed at all and rejection is acceptable ⇒ Block.

**Q11 — C** · Domain 4
Databricks' recommendation for batch LLM inference is AI Functions / `ai_query()` over the full table in a single SQL query against a Databricks-hosted endpoint — parallelization, retries, and scaling are handled automatically. Per-row REST loops and manual micro-batching throttle throughput; exporting to an external provider abandons governance.
*Decision rule:* Millions of rows + scheduled/offline ⇒ `ai_query()`/AI Functions batch, one query over the whole dataset — never a client-side loop.

**Q12 — B** · Domain 1
Explicitly stating the schema and showing a valid example is the standard format-eliciting technique — it directly tells the model what parseable output must look like. Temperature and tone instructions don't specify structure; fine-tuning is enormous overkill for a formatting requirement.
*Decision rule:* Structured/parseable output ⇒ explicit schema + example in the prompt (or structured-output response format); never solve formatting with training.

**Q13 — A, C** · Domain 3
Two independent layers: platform-level safety filtering at the AI Gateway blocks harmful content regardless of prompt behavior, and a domain-constrained system prompt reduces the surface for unsafe generations in the first place. Temperature increases variance, removing rate limits is unrelated, and quarterly review is detection months after the harm.
*Decision rule:* Guardrail questions want LAYERS: gateway-level filtering + prompt-level constraints; monitoring alone is not prevention.

**Q14 — D** · Domain 6
AI Gateway inference tables automatically capture request/response payloads into a Unity Catalog Delta table — SQL-queryable, governed, populated within about an hour. Container logs and notebook autologging don't capture production payloads durably; emailing payloads is neither governed nor queryable.
*Decision rule:* "Audit every request/response of a deployed endpoint" ⇒ inference tables (AI Gateway payload logging) in UC.

**Q15 — C** · Domain 2
Contracts have meaningful structural boundaries; splitting on sections/clauses and keeping headers yields self-contained, semantically coherent chunks. Fixed tiny chunks sever clauses mid-sentence, whole-document chunks exceed embedding context and dilute similarity, and single sentences lose the surrounding legal context.
*Decision rule:* When documents have structure (headers/sections), chunk ON the structure; fixed-size splitting is the fallback for unstructured text.

**Q16 — B** · Domain 4
Automatic sync from a changing Delta table + Databricks-computed embeddings = Delta Sync index with managed embeddings; standard-endpoint Delta Sync requires Change Data Feed on the source. Direct Vector Access has no auto-sync, self-managed embeddings move embedding work to you, and full-text indexes drop semantic search entirely.
*Decision rule:* "Stays in sync automatically" ⇒ Delta Sync; "Databricks computes embeddings" ⇒ managed embeddings; remember the CDF prerequisite.

**Q17 — B** · Domain 3
Apply the constraint first: models A fails the <2 s latency requirement. Among the survivors (B, C, D), B has the highest quality at 0.84.
*Decision rule:* Filter by the hard constraint, THEN optimize the objective among survivors — never pick the global quality winner that violates the constraint.

**Q18 — C** · Domain 1
RAG ordering: retrieve first, assemble the prompt from question + retrieved context, then generate. Any order that calls the LLM before retrieval can't ground the answer; retrieving after generation is decoration.
*Decision rule:* Retriever → prompt (question + context) → LLM. Grounding requires context BEFORE generation.

**Q19 — D** · Domain 5
The license covers internal research, not redistribution to external customers — a legal/licensing decision that must precede engineering. Chunking granularity and paraphrasing prompts are technical fig leaves that don't change the usage rights.
*Decision rule:* Data-source licensing questions are resolved by verifying permitted USE, not by technical mitigations; when the license doesn't cover the use, exclude or renegotiate.

**Q20 — B** · Domain 1
Augmenting the prompt means enriching it with structured signals derived from the user and session — extracted order ID and classified intent injected into a template. Raw-message-only wastes available context; per-intent fine-tuning is unmaintainable; embeddings are for retrieval, not chat input.
*Decision rule:* Personalization/context questions ⇒ derive structured fields and inject into the prompt template at runtime.

**Q21 — A, B** · Domain 4
The Prompt Registry gives immutable versions with mutable aliases — promotion is an alias repoint and rollback is repointing back, with no redeploy; CI evaluation before moving the alias is the approval gate. Overwriting a JSON file destroys history (no rollback), baking prompts into images couples prompt and app lifecycles, and user-discovered regressions are not a gate.
*Decision rule:* Prompt promote/rollback/history ⇒ MLflow Prompt Registry versions + aliases; any option with "overwrite" loses rollback and is wrong.

**Q22 — A** · Domain 2
Retriever quality against labeled relevance data is measured with rank-based retrieval metrics — recall@k (did the relevant docs appear?) and precision@k (how much of the top-k is relevant?). BLEU and perplexity assess generated text/models, not retrieval; token counts measure nothing relevant.
*Decision rule:* Evaluating the RETRIEVER (not the answer) ⇒ recall@k / precision@k on labeled query→document pairs.

**Q23 — C** · Domain 6
Rate limits scoped to users/service principals cap the offending batch identity in queries- or tokens-per-minute while leaving the interactive app unaffected. Inference tables only observe, and traffic splitting distributes across models rather than restraining a consumer.
*Decision rule:* One consumer starving a shared endpoint ⇒ AI Gateway per-user/SP/group rate limits (QPM/TPM).

**Q24 — A** · Domain 3
`ChatDatabricks` (databricks-langchain) is the supported LangChain chat-model integration for Databricks endpoints, handling auth and the endpoint protocol. Raw REST with a PAT reinvents the integration with a credential anti-pattern; the OpenAI cloud client targets the wrong service; JDBC is for SQL.
*Decision rule:* LangChain + Databricks endpoints ⇒ the `databricks-langchain` components (ChatDatabricks, VectorSearchRetrieverTool, GenieAgent).

**Q25 — D** · Domain 4
Databricks Apps is the managed, in-workspace app hosting with SSO in front and an authenticated backend that can call the endpoint via the app's identity — no infrastructure and no exposed secrets. The S3 option ships a credential to every browser; notebooks and laptop Streamlit aren't a productized UI.
*Decision rule:* Interactive UI on Databricks with SSO and no infra ⇒ Databricks Apps; browser-held credentials disqualify an option instantly.

**Q26 — C** · Domain 1
The recommendation depends on the usage profile, so the data lookup must run first; the computation consumes it; formatting is last. Any order that computes before its inputs exist, or formats before there is content, breaks the dependency chain.
*Decision rule:* Order tools by DATA DEPENDENCY: fetch facts → reason/compute over them → format/respond.

**Q27 — B** · Domain 3
"What were MY Q3 bookings" is a governed structured-data query — Genie translates natural language to SQL over the warehouse, and slots in as a sub-agent beside the document RAG. Dumping CSVs into a vector index makes keyed lookups fuzzy; fine-tuning bakes volatile numbers into weights; prompt-stuffing aggregates goes stale immediately.
*Decision rule:* Unstructured knowledge → RAG; per-entity/aggregate values from tables → Genie/structured lookup; never fine-tune volatile facts.

**Q28 — A, C** · Domain 2
Record count = chunk count, a function of chunking only: bigger chunks split the same corpus into fewer pieces, and less overlap stops re-embedding duplicated text. Embedding dimensions/model size change bytes per vector, not the number of vectors; `num_results` is query-time only.
*Decision rule:* Vector COUNT is controlled by chunk size ↑ and overlap ↓; vector SIZE/storage by embedding dimension. Never mix the axes.

**Q29 — A** · Domain 4
Pay-per-token Foundation Model API endpoints are preconfigured in the workspace — zero setup, per-token billing, ideal for prototyping. Provisioned throughput is the production/committed-capacity option; self-managed GPU serving is the opposite of "zero infrastructure".
*Decision rule:* Prototype/sporadic ⇒ pay-per-token; production throughput guarantees or fine-tuned models ⇒ provisioned throughput.

**Q30 — B** · Domain 5
Prompt injection is countered in layers: filter inputs at the gateway, constrain behavior in the system prompt, and — decisively — limit what a hijacked agent could reach via least-privilege permissions. Model alignment alone and single-phrase blocklists are trivially bypassed.
*Decision rule:* Malicious-input questions ⇒ layered defense + least privilege; any single-mechanism answer (alignment alone, one blocklist) is wrong.

**Q31 — C** · Domain 3
Qualitative pre-launch assessment means systematic human review: representative prompts, explicit quality/safety criteria, recorded judgments — the Review App exists for exactly this. A lone metric, launching to users, or one developer's afternoon are not systematic assessment.
*Decision rule:* "Qualitatively assess before launch" ⇒ structured human review with defined criteria over a representative set.

**Q32 — A** · Domain 6
The property is deterministic and regex-checkable, so a custom `@scorer` function returning a boolean is exact, free, and reproducible. An LLM judge adds cost and nondeterminism to a mechanical check; Correctness needs ground truth and answers a different question; manual review doesn't scale.
*Decision rule:* Deterministically checkable property ⇒ code-based custom scorer; reserve LLM judges for subjective qualities.

**Q33 — C** · Domain 4
Databricks' documented pattern for self-managed durable conversational state is Lakebase, its managed Postgres — e.g., LangGraph checkpointing keyed by thread ID. In-memory dicts and container-local files vanish on restart/scale-out; vector indexes are for similarity search, not transactional session state.
*Decision rule:* Durable agent/session state ⇒ Lakebase (Postgres) or managed memory stores — never container memory/disk, never "online tables" (stale answer).

**Q34 — A, C** · Domain 3
The two decisive card attributes: the context window must fit the 6,000-token inputs (hard constraint), and the model must demonstrably suit the summarization task. Popularity counts, file counts, and vocabulary size don't determine fit.
*Decision rule:* Model-card selection = hard constraints first (context window, license, language), then task-capability evidence; ignore popularity metrics.

**Q35 — B** · Domain 1
The business goal is routing, so the pipeline output must be machine-actionable by the routing system: category + urgency + target queue. Essays, embeddings, and transcripts leave a human to do the routing the project was meant to remove.
*Decision rule:* Derive pipeline OUTPUTS from what the downstream consumer needs to act on the business goal — structured and actionable beats expressive.

**Q36 — D** · Domain 2
The pipeline is strictly ordered by dependency: parse → clean → chunk → write chunks (with unique ID and metadata) to a UC Delta table → build the Delta Sync index from that table. Every other option builds the index before its source exists or asks the index to do parsing it doesn't do.
*Decision rule:* Delta/UC RAG write sequence: parse → clean → chunk → Delta (id + metadata) → index. The Delta table always precedes the index.

**Q37 — B** · Domain 4
Lowest latency + continuously changing data are both standard-endpoint properties: storage-optimized adds ~250 ms per query and supports only triggered sync. 15M vectors sits comfortably within standard capacity, so nothing forces the trade.
*Decision rule:* Latency-critical or continuous-sync ⇒ standard; huge scale (100M+) with latency/freshness tolerance and cost pressure ⇒ storage-optimized (triggered only).

**Q38 — C** · Domain 3
Shifting a model from its baseline format to a desired one is prompt engineering: explicit format instructions plus a few-shot example of the exact target output. Temperature 0 makes the wrong format consistent; truncation mutilates output; a bigger model still hasn't been told the format.
*Decision rule:* Output-format gaps ⇒ instructions + few-shot examples, not sampling parameters or model size.

**Q39 — A** · Domain 6
An interactive assistant lives or dies on responsiveness and correctness under live traffic: latency percentiles, error rates, and sampled quality/safety scores. Throughput-per-night is the batch workload's metric set; training metrics don't apply to a served app.
*Decision rule:* Match metrics to the DEPLOYMENT MODE: interactive ⇒ latency percentiles + errors + sampled quality/safety; batch ⇒ throughput, completion, cost.

**Q40 — C** · Domain 5
Content that is factually wrong and dangerous must be fixed at the source: remove or replace it before indexing. Temperature, prompt exhortations, and chunk-size tweaks all leave the bad guidance retrievable.
*Decision rule:* Problematic source text ⇒ curate at ingestion (remove/replace/redact); prompts and parameters never sanitize a corpus.

**Q41 — A** · Domain 3
`ResponsesAgent` is the current MLflow authoring interface: wrap any framework's agent (LangGraph included) to get logging, tracing, evaluation, streaming, and Model Serving deployment. ChatModel is deprecated; a FastAPI VM app abandons the platform; a sklearn wrapper mismatches the interface entirely.
*Decision rule:* Custom-code agents on Databricks ⇒ wrap in ResponsesAgent (ChatModel/ChatAgent are the deprecated/previous generations).

**Q42 — A, C** · Domain 4
Managed MCP servers exist for exactly these two needs — the Genie MCP server and the UC functions MCP server — giving tool discovery, auth, and governance with zero servers to maintain. Custom wrappers and browser automation rebuild what's already managed; hardcoded PAT calls are the standing credential trap.
*Decision rule:* Managed MCP server exists ⇒ use it; external MCP for third-party servers (credentials in UC connections); custom MCP only when nothing covers the capability.

**Q43 — C** · Domain 1
A fixed set of five queues means the output is a label from a closed set: text classification. Generation and summarization produce prose, not routable labels; translation is irrelevant.
*Decision rule:* Output is a label from a fixed set ⇒ classification; prefer the most specific task category.

**Q44 — D** · Domain 3
4,000-token chunks fed to a 512-token embedding model get truncated: only the first ~512 tokens are represented, so most content is invisible to similarity search and recall collapses. `num_results`, temperature, and replicas don't touch the mismatch.
*Decision rule:* Chunk size must fit within the embedding model's context length; recall problems + oversized chunks ⇒ suspect truncation first.

**Q45 — A** · Domain 3
The Genie Conversation API is the programmatic path: start-conversation creates the thread, follow-up messages posted to the same conversation ID retain context, and clients poll message status until completion. Restarting per question discards context; scraping and raw SQL bypass Genie's NL-to-SQL entirely.
*Decision rule:* Programmatic Genie with multi-turn context ⇒ Conversation API, same conversation_id for follow-ups, poll for results.

---

## Scoring worksheet

Mark each question right/wrong, then tally by domain (multi-selects count as correct only if BOTH letters are chosen and nothing else).

| Domain | Questions | # correct / total | % |
|---|---|---|---|
| D1 Design Applications | 4, 12, 18, 26, 35, 43 | ___ / 6 | ___ |
| D2 Data Preparation | 2, 8, 15, 22, 28, 36 | ___ / 6 | ___ |
| D3 Application Development | 1, 6, 9, 13, 17, 20, 24, 27, 31, 34, 38, 41, 44, 45 | ___ / 14 | ___ |
| D4 Assembling & Deploying | 3, 7, 11, 16, 21, 25, 29, 33, 37, 42 | ___ / 10 | ___ |
| D5 Governance | 10, 19, 30, 40 | ___ / 4 | ___ |
| D6 Evaluation & Monitoring | 5, 14, 23, 32, 39 | ___ / 5 | ___ |
| **Overall** | | ___ / 45 | ___ |

**Readiness bands (overall %):**

| Score | Band | Action |
|---|---|---|
| < 70% | Not ready | Re-study weak domains from scratch before another mock |
| 70–79% | Risky | Targeted revision on every domain below 75%, then Mock 2 |
| 80–84% | Close | Drill decision rules + `08_exam_traps/`, retake missed topics |
| 85–89% | Exam ready | Light revision; schedule the exam |
| 90%+ | Strong | Sit the exam; skim `12_final_revision/` the day before |

**Recommended revision by domain:**

| Weak domain | Revise |
|---|---|
| D1 Design | `01_design_applications/` + `07_decision_tables/` (task-category and Agent Bricks tables) |
| D2 Data Prep | `02_data_preparation/` (chunking, extraction packages, retrieval metrics) |
| D3 App Dev | `03_application_development/` + `13_sources/research_agents_mcp_apps.md` (ResponsesAgent, Genie, guardrails, model selection) |
| D4 Deploying | `04_assembling_deploying/` + `13_sources/research_vector_search_serving.md` (VS config, MCP, Apps auth, prompt registry, ai_query) |
| D5 Governance | `05_governance/` (masking modes, licensing, layered guardrails) |
| D6 Eval/Monitoring | `06_evaluation_monitoring/` + `13_sources/research_mlflow_eval_monitoring.md` (judges/ground truth, inference tables, rate limits, scorers) |
