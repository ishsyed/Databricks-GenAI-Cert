# DATABRICKS EXAM TRAPS — Databricks Certified Generative AI Engineer Associate (March 2026)

36 traps spanning all six exam domains. Format per trap:

- **QUESTION SIGNAL** — the wording pattern in the stem/options that tells you the trap is being laid.
- **WRONG INSTINCT** — the plausible-sounding answer the exam wants you to pick.
- **CORRECT PRINCIPLE** — the grounded rule that gets the point.

Grounding: official March-2026 sample questions (`00_exam_strategy/OFFICIAL_SAMPLE_ANALYSIS.md`) and verified docs research (`RESEARCH_REPORT.md`, `13_sources/research_*.md`, fetched 2026-08-07). The exam's meta-pattern: every distractor is a *real* technique applied against the *wrong* constraint — these traps are the recurring mismatches.

---

## Domain 1 — Design Applications

### Trap 1 — Fine-tuning for frequently-changing data
- **QUESTION SIGNAL:** Data described as per-order, per-account, daily-updated, or "changes frequently"; one option says "fine-tune the model on this data."
- **WRONG INSTINCT:** "Fine-tuning teaches the model our data, so it will know the delivery dates / prices / statuses."
- **CORRECT PRINCIPLE:** Fine-tuning bakes facts into frozen weights — stale the moment data changes, and operationally absurd for per-entity values (official Q2 distractor C). Volatile facts → retrieval or a structured lookup; fine-tuning is for stable style, format, terminology, and task behavior.

### Trap 2 — RAG picked for keyed structured lookups
- **QUESTION SIGNAL:** The app *already receives an ID* (transaction_id, account_id) and fails on questions like "when will MY order arrive?"; one option adds more documents to the vector store.
- **WRONG INSTINCT:** "It's a knowledge gap — add shipping docs to the index."
- **CORRECT PRINCIPLE:** A value keyed by an ID is a table/tool lookup, not semantic retrieval — a vector store of shipping *policies* can never return *this order's* ETA (official Q2, answer B). RAG is for unstructured knowledge; Genie/feature tables/UC functions are for keyed facts.

### Trap 3 — Genie replaced by RAG-over-CSVs for structured questions
- **QUESTION SIGNAL:** Business users ask natural-language questions over *tables/metrics* ("revenue by region last quarter"); one option chunks and embeds the CSVs/tables into a vector index.
- **WRONG INSTINCT:** "RAG answers questions over company data, so embed the tables."
- **CORRECT PRINCIPLE:** Embedding rows destroys the ability to aggregate, filter, and join — NL-over-structured-data is exactly what a Genie space is for (curated tables, instructions, example queries → generated SQL on a warehouse, UC-governed). Unstructured prose → vector search; structured/tabular → Genie or SQL tools.

### Trap 4 — Huge-context model chosen unnecessarily
- **QUESTION SIGNAL:** Chunks or inputs are small (e.g. ≤512 tokens) with cost/latency stated as priorities; options escalate context window and model size (512 → 32k ctx, 0.13 GB → 14 GB).
- **WRONG INSTINCT:** "The biggest context window is the safest/most capable choice."
- **CORRECT PRINCIPLE:** Pick the SMALLEST model whose context length covers the actual input; extra context and dimensions buy nothing for small inputs and cost latency, memory, and vector storage (official Q4, answer A). Capability must be justified by the requirement, not by insurance.

### Trap 5 — Generic task category over the specific one
- **QUESTION SIGNAL:** "Compress a memo to one sentence" (or similar) with options like "text2text generation", "classification", "summarization".
- **WRONG INSTINCT:** "Text2text generation technically covers it."
- **CORRECT PRINCIPLE:** Choose the *most specific* matching NLP task (official Q5: summarization). Long→short faithful text = summarization; fixed label set = classification; pull fields = extraction; answer-from-context = QA. The umbrella term is the distractor when a precise category exists.

### Trap 6 — Multi-agent architecture for a single-agent problem
- **QUESTION SIGNAL:** One domain, one task family — but an option proposes a supervisor with several specialized sub-agents "for modularity/scalability".
- **WRONG INSTINCT:** "Multi-agent is the more advanced, future-proof architecture."
- **CORRECT PRINCIPLE:** Multi-agent (e.g. Agent Bricks Multi-Agent Supervisor) is for orchestrating *multiple existing* specialized agents/resources (Genie space + Knowledge Assistant + endpoints). For a single-domain task it adds latency, cost, per-subagent permission overhead, and debugging surface. Add a tool before adding an agent.

### Trap 7 — Custom-coded agent when an Agent Brick fits
- **QUESTION SIGNAL:** "Minimal engineering effort / no code / fastest to production" + a task that is literally doc-Q&A-with-citations, doc→table extraction, or orchestration of existing endpoints.
- **WRONG INSTINCT:** "Real engineers build it with LangGraph for flexibility."
- **CORRECT PRINCIPLE:** Task matches a named Brick → Knowledge Assistant / Information Extraction / Multi-Agent Supervisor (auto-generated evaluation, auto-optimization, endpoint out of the box). Custom Agent Framework code is for requirements no Brick covers. "Least effort" + managed capability exists = the managed capability is the answer.

### Trap 8 — Tool ordering ignored in multi-stage reasoning
- **QUESTION SIGNAL:** An agent must "look up X, then use it to compute Y, then draft Z"; options list the right tools in the wrong dependency order (or run everything in parallel).
- **WRONG INSTINCT:** "Having the right tools is what matters; the LLM will figure out order."
- **CORRECT PRINCIPLE:** The S1 objective is *define and order* tools: outputs of one stage are inputs of the next (retrieve → ground → generate; look up → compute → format). Pick the option whose sequence respects data dependencies.

---

## Domain 2 — Data Preparation

### Trap 9 — Increasing embedding dimension (or shrinking the model) to reduce chunk COUNT
- **QUESTION SIGNAL:** "Vector index exceeds the record/row limit" or "150M embeddings, cap is 100M"; options include "switch to a smaller-dimension embedding model."
- **WRONG INSTINCT:** "Smaller embeddings = smaller index = fits under the limit."
- **CORRECT PRINCIPLE:** Dimension changes vector *size/storage bytes*; the number of records = number of *chunks*, a function of chunking only. Raise chunk size and/or reduce overlap to cut count (official Q1, answers A+B). Never mix the count axis with the size axis.

### Trap 10 — More overlap when vector count is excessive
- **QUESTION SIGNAL:** Too many vectors/rows; an option proposes increasing chunk overlap ("to preserve context").
- **WRONG INSTINCT:** "Overlap improves retrieval quality, so it can't hurt."
- **CORRECT PRINCIPLE:** Overlap duplicates text across chunks — MORE overlap = MORE chunks = more records and more storage (official Q1 distractor D). When count must drop: chunk size ↑, overlap ↓.

### Trap 11 — Extraction package mismatched to source format
- **QUESTION SIGNAL:** Sources are scanned images / image-only PDFs; options include BeautifulSoup, scrapy, pypdf, pytesseract.
- **WRONG INSTINCT:** "It's a PDF, so pypdf" / "any parsing library works."
- **CORRECT PRINCIPLE:** Match package to source format: pixels/scans → OCR (pytesseract; official Q3, answer C — pypdf returns empty strings on scans because there is no text layer); HTML → BeautifulSoup; crawling → scrapy; text-layer PDFs → pypdf/pdfplumber; DOCX → python-docx; mixed formats → unstructured. Databricks-native option: `ai_parse_document` for PDF parsing.

### Trap 12 — Boilerplate left in the corpus ("more data is better")
- **QUESTION SIGNAL:** RAG quality is poor; corpus is web pages/emails full of nav bars, footers, legal boilerplate; one option is "index everything — more context helps."
- **WRONG INSTINCT:** "Filtering risks losing information; embed it all."
- **CORRECT PRINCIPLE:** Extraneous content degrades retrieval — boilerplate chunks match queries spuriously and crowd out signal (an explicit S2 objective). Strip nav/footers/duplicates before chunking; curate the corpus to documents that answer the app's actual question types.

### Trap 13 — Chunking chosen without checking the embedding model's context window
- **QUESTION SIGNAL:** "Chunks up to 900 tokens" with an embedding model whose max context is 512.
- **WRONG INSTINCT:** "Bigger chunks carry more meaning; the model will cope."
- **CORRECT PRINCIPLE:** Chunks beyond the embedding model's context length get truncated — the tail is never embedded and can never be retrieved. Chunk size must fit the embedding context (official Q4's premise); pick chunking and embedding model *jointly*.

### Trap 14 — Retrieval relevance vs generation quality confusion
- **QUESTION SIGNAL:** "Answers are wrong/hallucinated — which metric/fix?"; options mix retrieval metrics (RetrievalRelevance, recall) with generation metrics (RetrievalGroundedness, Correctness) or jump straight to changing the LLM/prompt.
- **WRONG INSTINCT:** Treating the RAG pipeline as one blob — fix the generator when answers are bad.
- **CORRECT PRINCIPLE:** Diagnose in stages: retrieval judges (`RetrievalRelevance`, `RetrievalSufficiency`) tell you whether the right context arrived; generation judges (`RetrievalGroundedness`, `RelevanceToQuery`, `Correctness`) tell you what the LLM did with it. Irrelevant context → fix chunking/embeddings/index; relevant context but ungrounded answer → fix prompt/model.

### Trap 15 — Reranker used to fix recall (or retriever expected to give final precision)
- **QUESTION SIGNAL:** "The correct document is never in the top-50 candidates" with option "add a reranker"; or "top-10 ordering is poor" with option "increase num_results".
- **WRONG INSTINCT:** "Reranking improves retrieval quality across the board."
- **CORRECT PRINCIPLE:** A reranker only reorders what the first stage fetched (the built-in `databricks_reranker` overfetches ~50 docs) — it cannot recover documents retrieval never returned. Recall problems → chunking/embedding/hybrid/index fixes; precision-at-top-k problems → reranker.

---

## Domain 3 — Application Development

### Trap 16 — Better/bigger LLM to fix poor retrieval
- **QUESTION SIGNAL:** RAG evaluation shows retrieved chunks are irrelevant; an option upgrades the generation model ("switch to the frontier model").
- **WRONG INSTINCT:** "A smarter model will see through the noise."
- **CORRECT PRINCIPLE:** No generator can cite context it never received; garbage in stays garbage. Retrieval-stage failures are fixed at the retrieval stage (chunking, embedding model, hybrid search, metadata filtering, reranking). Upgrade the LLM only when eval shows retrieval is fine and generation is the bottleneck.

### Trap 17 — Prompt-hardcoding facts instead of fixing data/architecture
- **QUESTION SIGNAL:** An option writes business facts into the system prompt ("tell it delivery takes 14 days").
- **WRONG INSTINCT:** "Simplest fix — just tell the model the answer."
- **CORRECT PRINCIPLE:** Hardcoded guesses are wrong data, not architecture (official Q2 distractor D). Facts belong in governed sources (tables, indexes) the app queries; prompts define behavior, not per-entity data.

### Trap 18 — Guardrails via prompt-only ("please don't...") when platform guardrails exist
- **QUESTION SIGNAL:** "Block harmful content / prevent PII leakage on the endpoint"; one option adds a system-prompt instruction, another configures AI Gateway.
- **WRONG INSTINCT:** "Instruct the model to refuse — that's what system prompts are for."
- **CORRECT PRINCIPLE:** Prompt instructions are bypassable and unauditable. The platform answer is AI Gateway guardrails: Safety filtering toggle + PII detection with None/Block/Mask on input AND output (caveat: output guardrails not supported for embeddings models or streaming). Defense sits at the gateway, not in the model's goodwill.

### Trap 19 — Deprecated authoring interface (ChatModel) as "current"
- **QUESTION SIGNAL:** "Which interface should you use to author the agent?" with ChatModel, ChatAgent, ResponsesAgent all present.
- **WRONG INSTINCT:** Recognizing ChatModel from an older tutorial and picking it.
- **CORRECT PRINCIPLE:** Lineage: ChatModel (+ SplitChatMessageRequest/StringResponse) = deprecated → ChatAgent = previous generation → **MLflow `ResponsesAgent`** (OpenAI Responses schema; `predict`/`predict_stream`, streaming, multi-agent, tool-calling messages) = the current recommendation the March-2026 exam expects.

### Trap 20 — Model chosen on hype/size instead of experiment metrics
- **QUESTION SIGNAL:** A metrics table comparing models on the app's own eval (quality, latency, cost); one option picks the largest/newest model despite a smaller one meeting the bar.
- **WRONG INSTINCT:** "The biggest model scores highest, take it."
- **CORRECT PRINCIPLE:** The S3/S6 objectives ask for the best model *given the metrics and requirements*: smallest model that meets the quality threshold within latency/cost budget wins (right-sizing is the documented cost lever). Read the constraint row, not the leaderboard row.

### Trap 21 — LLM-judge accepted as ground truth with no human alignment
- **QUESTION SIGNAL:** Human ratings are noisy or missing; an option crowns an LLM judge "as the source of truth" to replace them.
- **WRONG INSTINCT:** "LLM judges are consistent — more reliable than disagreeing humans."
- **CORRECT PRINCIPLE:** An uncalibrated judge is just a different noise source — with no human-aligned reference you can't even measure its error (official Q10 distractor A). Sequence: rubric → SME calibration → trustworthy labels → THEN align/validate an LLM judge on those labels to scale.

### Trap 22 — Conversation memory in ephemeral state (or "online tables")
- **QUESTION SIGNAL:** Multi-turn agent must remember prior turns across sessions/replicas; options include in-memory Python dicts, experiment artifacts, "online tables", Lakebase.
- **WRONG INSTINCT:** "Keep a chat-history list in the agent object" — or citing 2024-era "online tables".
- **CORRECT PRINCIPLE:** Serving replicas are stateless; durable conversational state needs a persistent store. Current answers: **Lakebase** (managed Postgres; documented pattern = LangGraph checkpointing with thread IDs) for self-managed state, or **managed agent memory** (Beta; UC-securable memory stores with scopes/paths) for long-term memory. "Online tables" is the stale answer.

---

## Domain 4 — Assembling and Deploying Applications

### Trap 23 — PATs (or any long-lived token) in the frontend
- **QUESTION SIGNAL:** A web/JS app must call a serving endpoint; options embed a PAT or API key in browser JavaScript "scoped read-only" or "rotated monthly".
- **WRONG INSTINCT:** "A restricted PAT is fine for an internal tool."
- **CORRECT PRINCIPLE:** Nothing long-lived ever ships to a browser (official Q8: PAT-in-JS is the canonical wrong answer). The pattern: UI → authenticated Databricks App backend → endpoint, using the app's auto-injected OAuth SP credentials or per-user OBO via the downscoped `x-forwarded-access-token`. Every security question has one client-side-credential trap — find it and eliminate it.

### Trap 24 — Secrets hardcoded instead of Databricks Secrets / UC connections
- **QUESTION SIGNAL:** An external API key for a tool/MCP server; options put it in code, notebook, env var in the repo, or config file.
- **WRONG INSTINCT:** "An env var isn't hardcoding."
- **CORRECT PRINCIPLE:** Credentials live in **Databricks Secrets** (referenced at runtime; official Q9, answer E) or, for external MCP/HTTP services, **UC HTTP connections / MCP Service securables** where Databricks stores credentials and handles OAuth refresh so the agent never sees them. Anything that puts the literal key in code/repo/logs is wrong.

### Trap 25 — Custom infrastructure when a managed capability exists
- **QUESTION SIGNAL:** "Minimize maintenance/operational overhead" + an option to build a wrapper service, scraper, cron pipeline, or custom MCP server for something Databricks offers managed.
- **WRONG INSTINCT:** "Build it ourselves for control."
- **CORRECT PRINCIPLE:** Managed exists and satisfies the requirement → managed wins (official Q9: managed MCP by type/identifier beats a custom wrapper; browser-automation and cache-table options are fragile rebuilds). Custom is correct ONLY when no managed/external option covers the capability — e.g. an internal legacy service → custom MCP on Databricks Apps.

### Trap 26 — Standing serving endpoint where batch `ai_query()` fits
- **QUESTION SIGNAL:** "Classify/summarize N million rows nightly/weekly"; options build a REST endpoint plus a driver loop calling it row-by-row.
- **WRONG INSTINCT:** "Deploy the model to an endpoint, then iterate over the table."
- **CORRECT PRINCIPLE:** Table-scale offline inference = `ai_query()` / AI Functions in SQL — submit the whole dataset in ONE query; serverless handles parallelization, retries, scaling; `failOnError=false` for per-row fault tolerance; schedule via Workflows/Lakeflow. Manual micro-batching against an online endpoint reduces throughput and adds infrastructure.

### Trap 27 — Storage-optimized picked on corpus size alone when latency is critical
- **QUESTION SIGNAL:** "100M vectors" + "latency is the most critical metric" (or high QPS); options pair storage-optimized with the big number.
- **WRONG INSTINCT:** "100M is huge → storage-optimized is the big-data option."
- **CORRECT PRINCIPLE:** Standard endpoints hold ~320M vectors @768-dim — 100M fits comfortably. Storage-optimized trades ~+250 ms latency, triggered-only sync, and no high-QPS support for ~1B capacity and ~7× cheaper vectors (official Q6, answer C: standard). The latency/QPS/freshness sentence decides; size only forces storage-optimized near a billion vectors or when cost dominates with relaxed latency.

### Trap 28 — Hybrid search + reranking piled on under a strict latency budget
- **QUESTION SIGNAL:** "Improve accuracy, but latency must not degrade" / "upfront development cost acceptable"; options toggle hybrid + reranking ON.
- **WRONG INSTINCT:** "Hybrid and reranking improve quality — always enable them."
- **CORRECT PRINCIPLE:** Both cost *query-time* latency (reranking ~250 ms–1 s over ~50 overfetched docs; hybrid adds BM25+RRF work). The accuracy lever that costs nothing per query is a better (fine-tuned) embedding model — paid upfront (official Q6). Map each lever to WHERE its cost lands; spend only where the scenario allows.

### Trap 29 — Resources not declared at log time (auth "fixed" with tokens in code)
- **QUESTION SIGNAL:** A deployed agent gets 403s calling its vector index/endpoint; options paste a PAT into agent code vs declaring dependencies.
- **WRONG INSTINCT:** "Give the agent a token so it can authenticate."
- **CORRECT PRINCIPLE:** Declare dependent resources at `mlflow.pyfunc.log_model(..., resources=[DatabricksVectorSearchIndex(...), DatabricksServingEndpoint(...)])` — deployment then provisions auto-rotated short-lived credentials (automatic auth passthrough). A RAG agent declares BOTH its index and its LLM endpoint. Auth errors in a deployed agent → first check the logged `resources`. Per-user enforcement → `AuthPolicy` + `ModelServingUserCredentials` (inside `predict`, not `__init__`).

### Trap 30 — Git-only prompt lifecycle (or overwrite-in-place "versioning")
- **QUESTION SIGNAL:** "Promote prompts dev→staging→prod with version history and rollback"; options: Git branches, JSON overwritten by CI, Delta table overwrite, MLflow Prompt Registry.
- **WRONG INSTINCT:** "Git IS version control — branches per environment."
- **CORRECT PRINCIPLE:** Git versions files but has no runtime indirection: promotion requires redeploy, rollback couples prompts to app releases. Prompt Registry = immutable versions + mutable aliases (`prompts:/catalog.schema.name@production`); promote/rollback = repoint alias, zero redeploy (official Q7, answer B). Any option containing "overwrite" destroys history → instantly wrong.

### Trap 31 — Model registered to the workspace registry with stages, not UC
- **QUESTION SIGNAL:** "Register and manage the chain/agent"; options mention workspace registry Staging/Production stage transitions.
- **WRONG INSTINCT:** Following older MLflow tutorials: `transition_model_version_stage("Production")`.
- **CORRECT PRINCIPLE:** Current pattern: `mlflow.set_registry_uri("databricks-uc")`, register as `catalog.schema.model` (needs USE CATALOG/USE SCHEMA/CREATE MODEL), manage rollout with **aliases** (`@Champion`, loaded via `models:/name@alias`) — stages are the legacy workspace-registry concept. UC adds ACLs, lineage, cross-workspace sharing.

---

## Domain 5 — Governance

### Trap 32 — Masking/PII at the wrong layer (or app-code regex instead of platform controls)
- **QUESTION SIGNAL:** "Prevent PII exposure" — from *serving traffic* vs from *source tables*; options include custom regex in app code, UC column masks, AI Gateway PII detection.
- **WRONG INSTINCT:** One-size answer (always gateway, or always regex-in-app).
- **CORRECT PRINCIPLE:** Match the layer: data-at-rest/query-time → **UC column masks / row filters** (SQL UDFs), at scale via **ABAC** tag-driven policies; serving requests/responses → **AI Gateway PII detection (None/Block/Mask)** + Safety filter. Hand-rolled app-code scrubbing is the unaudited, bypassable distractor.

### Trap 33 — Licensing/provenance of source data ignored because "it's just RAG context"
- **QUESTION SIGNAL:** Corpus includes scraped web content, third-party licensed docs, or user data; options ship it because "the model only retrieves, it doesn't train."
- **WRONG INSTINCT:** "We're not training on it, so licensing doesn't apply."
- **CORRECT PRINCIPLE:** Serving retrieved text IS redistribution/derivative use — an explicit S5 objective. Verify license/terms per source; for problematic text use compliant alternatives (licensed corpora, internal docs, summaries/links where permitted, or exclusion). Governance rides UC: sources in governed tables/volumes with ACLs, lineage, and audit.

### Trap 34 — Prompt-injection / malicious input "solved" by trusting the model
- **QUESTION SIGNAL:** Users may submit jailbreaks/hostile inputs; options rely on "the model is aligned" or a single system-prompt warning.
- **WRONG INSTINCT:** "Modern models refuse bad requests on their own."
- **CORRECT PRINCIPLE:** Layered, deterministic controls: AI Gateway safety filtering + PII guardrails on the endpoint, rate limits (QPM/TPM per user/SP/group) to throttle abuse, least-privilege identity (downscoped OBO tokens — a hijacked agent can't exceed its scopes), and `Safety` scoring in evaluation and production monitoring to detect what gets through.

---

## Domain 6 — Evaluation and Monitoring

### Trap 35 — Evaluation/monitoring confusion (one substituted for the other)
- **QUESTION SIGNAL:** "BEFORE deploying, how do we verify quality?" vs "the DEPLOYED endpoint — detect degradation over time"; options swap the two.
- **WRONG INSTINCT:** "We monitor in prod, that covers evaluation" (or "we evaluated pre-launch, we're done").
- **CORRECT PRINCIPLE:** Evaluation = pre-deploy, offline, curated dataset with optional ground truth, acts as a *gate* (`mlflow.genai.evaluate(data, predict_fn, scorers)`). Monitoring = post-deploy, live sampled traffic, no ground truth, acts as an *alert* (registered scorers + `ScorerSamplingConfig` on traces; inference tables/tracing capture traffic). Same scorers flow dev→prod; bad prod traces flow back into the eval dataset. Timeline word ("before"/"live") decides.

### Trap 36 — Ground-truth judge chosen when no ground truth exists
- **QUESTION SIGNAL:** "No labeled data / no expected answers / score live production traffic" — and `Correctness` or `RetrievalSufficiency` appears among the options.
- **WRONG INSTINCT:** "Correctness is what we care about, so use the Correctness judge."
- **CORRECT PRINCIPLE:** Only `Correctness`, `RetrievalSufficiency` (and `ToolCallCorrectness`) require `expectations` (`expected_response`/`expected_facts`) — without labels they cannot run. Label-free judges: `RelevanceToQuery`, `RetrievalRelevance`, `RetrievalGroundedness`, `Safety`, `Guidelines`. "No ground truth" eliminates the ground-truth judges instantly.

### Trap 37 — Averaging inconsistent SME ratings
- **QUESTION SIGNAL:** Multiple experts rate the same outputs with wildly different scores; options: average them, keep unanimous only, replace with an LLM judge, or fix the rubric.
- **WRONG INSTINCT:** "Average the four ratings — the noise cancels out."
- **CORRECT PRINCIPLE:** Disagreement means the *measurement instrument* is under-specified, not that truth is the mean. Averaging launders noise into a stable-looking, meaningless number; unanimous-only filtering discards exactly the hard cases (official Q10, answer B). Define rubrics, calibrate raters on shared examples, then feed aligned judgments to `mlflow.genai.evaluate()`.

### Trap 38 — Groundedness mistaken for correctness
- **QUESTION SIGNAL:** "RetrievalGroundedness passes but answers are factually wrong" (or vice versa).
- **WRONG INSTINCT:** "Grounded = correct."
- **CORRECT PRINCIPLE:** `RetrievalGroundedness` checks the answer is supported by the *retrieved context* (anti-hallucination, no labels needed). If the context itself is wrong or stale, a perfectly grounded answer is still false — that's `Correctness` (vs ground truth) or a corpus-quality problem. Grounded-in-context ≠ true-in-the-world.

### Trap 39 — LLM judge burned on deterministically checkable properties
- **QUESTION SIGNAL:** "Verify output is valid JSON / under 500 chars / contains a citation / latency < 2 s"; options spin up a `Guidelines` LLM judge.
- **WRONG INSTINCT:** "GenAI evaluation means LLM judges for everything."
- **CORRECT PRINCIPLE:** Objectively computable properties → a custom `@scorer` function (returns bool/float/str/`Feedback`) — free, deterministic, zero variance, and it also runs in production monitoring (note: class-based `Scorer` subclasses are NOT supported in prod monitoring; use the decorator form from a notebook). Judges are for subjective dimensions only.

### Trap 40 — Wrong observability surface for the question asked
- **QUESTION SIGNAL:** "Track token usage per team" vs "log request/response payloads" vs "see which tool the agent called" vs "continuously score live quality" — options shuffle inference tables, tracing, usage tables, and Agent Monitoring.
- **WRONG INSTINCT:** "Inference tables log everything, pick them for all four."
- **CORRECT PRINCIPLE:** Payloads/audit → **AI Gateway inference tables** (UC Delta, ~1 h landing, 1 MiB cap). Step-level internals (spans, retrieval, tools) → **MLflow Tracing** (UC Delta/OTel recommended for prod). Token counts/cost attribution → **usage system tables** (`system.serving.endpoint_usage`, `system.billing.usage`). Automated live quality scoring → **production/Agent Monitoring** (sampled scorer runs). Match the noun in the question to the surface.

### Trap 41 — Cost "controlled" by intuition instead of platform levers
- **QUESTION SIGNAL:** "LLM spend is too high" with options like "ask users to send fewer requests" or "switch everything to the biggest provisioned endpoint".
- **WRONG INSTINCT:** Vague or maximal answers over concrete platform levers.
- **CORRECT PRINCIPLE:** The documented levers: right-size the model (smallest adequate); pay-per-token for sporadic vs provisioned throughput for sustained production; batch via `ai_query`/AI Functions (serverless, no idle compute); AI Gateway **rate limits** (QPM/TPM per user/group/endpoint) as hard caps; judge `sample_rate` tuning in monitoring; visibility via usage/billing system tables + budgets/alerts. Note: no built-in serving response-cache exists — don't pick a "Databricks prompt cache" option.

### Trap 42 — Stale API surface: `mlflow.evaluate(model_type="databricks-agent")` / `@metric`
- **QUESTION SIGNAL:** Options quoting MLflow-2-era agent evaluation: `mlflow.evaluate(..., model_type="databricks-agent")`, `extra_metrics=[...]`, `@metric`, `databricks.agents.evals`, request/response/expected_response columns.
- **WRONG INSTINCT:** Recognizing the older tutorial syntax as authoritative.
- **CORRECT PRINCIPLE:** MLflow 3 is the exam-current surface: `mlflow.genai.evaluate(data, predict_fn, scorers)`; `@scorer`; `from mlflow.genai.scorers import Correctness, Safety, ...`; data columns `inputs`/`outputs`/`expectations` with retrieval context read from the trace; labeling via `mlflow.genai.labeling` (Review App). When old and new syntax both appear, new wins.

---

## Cross-domain meta-traps (how the exam thinks)

- **One buried constraint decides everything.** "Latency is their most critical metric", "least lines of code", "minimize maintenance", "no long-lived tokens", "no ground truth" — find the sentence first; it eliminates 2–3 options before you weigh anything (pattern across all 10 official samples).
- **Every distractor is real.** No fake technology appears; wrong answers are correct techniques pointed at the wrong constraint (reranking under latency pressure, fine-tuning for volatile facts, averaging under disagreement).
- **"Managed exists" beats "build it".** Least code/overhead phrasing → the managed Databricks capability (Bricks, managed MCP, AI Functions, Gateway, Registry) is the intended answer.
- **Security options always contain one client-side-credential trap.** Eliminate it on sight.
- **Multi-selects want two INDEPENDENT levers** (Q1: chunk size ↑ + overlap ↓; Q9: managed MCP + external-with-Secrets) — not two phrasings of the same lever.
