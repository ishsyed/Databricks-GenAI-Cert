# DECISION_MATRIX — 22 Decision Matrices for the Databricks GenAI Engineer Associate (March 2026)

Every matrix uses the same four columns: **USE WHEN / AVOID WHEN / KEY TRADE-OFF / EXAM CLUE**.
Facts are grounded in `RESEARCH_REPORT.md` + the three `13_sources/research_*.md` files (docs verified 2026-08-07). Numbers that historically changed (index limits, VSU capacity, rate limits) are quoted as of that date — re-verify within 2 weeks of the exam.

**How to use these under exam pressure:** find the one buried decisive constraint in the scenario ("latency is the most critical metric", "least maintenance", "no long-lived tokens"), then read only the EXAM CLUE column to snap to a row.

---

## Matrix 1 — RAG vs Fine-tuning vs Prompting vs Tools/Structured Lookup [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Prompt engineering** | Behavior/format/tone change achievable with instructions or few-shot examples; fastest, cheapest first move | The model lacks the *knowledge* (facts not in weights) or the required facts change per user/request | Zero infra, instant iteration — but limited by context window and can't add knowledge | "Change the output format/style/tone", "cheapest/fastest fix first" |
| **RAG (vector retrieval)** | Answers depend on *unstructured* proprietary/changing documents (policies, manuals, wikis); freshness matters; citations needed | The answer is a specific value keyed by an ID (order status, bill date) — semantic search can't do keyed lookup; or facts are static + style-only | Fresh knowledge without retraining — but adds retrieval pipeline, index cost, retrieval-quality failure modes | "Company documents / knowledge base / changes frequently / must cite sources" |
| **Fine-tuning** | Stable domain *style, format, terminology, or task behavior*; distilling a big model into a smaller one; knowledge that rarely changes | Facts are volatile or per-entity (bakes stale facts into weights — official Q2 distractor); you need auditability of sources | Highest quality on narrow task, lower per-call cost — but expensive upfront, frozen at training time, retrain to update | "Consistent style/terminology/format across all outputs", "static domain language" |
| **Tools / structured lookup (Genie, UC function, feature table)** | The answer is a *specific value keyed by an ID* (transaction_id, account_id) or lives in structured/tabular data | Knowledge is unstructured prose; no key exists to look up by | Exact, always-fresh answers — but requires structured data and tool wiring | App "already receives account_id/transaction_id"; "fails on THIS order's delivery date" → lookup table, not more documents (official Q2, answer B) |

**Decision rule:** keyed fact → lookup; unstructured knowledge → RAG; stable behavior/style → fine-tune; everything else → try prompting first.

---

## Matrix 2 — Vector vs Keyword vs Hybrid Retrieval [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Vector (ANN, default `query_type="ann"`)** | Semantic/paraphrased natural-language queries; synonyms matter; lowest query-time work | Users search exact tokens — part numbers, SKUs, error codes, names — that embeddings blur | Meaning-matching, up to 10,000 results — but misses exact-identifier matches | "Users describe what they want in their own words" |
| **Keyword (BM25 full-text index — Beta, storage-optimized endpoints only)** | Pure exact-term/lexical matching, no embeddings wanted or needed | Queries are paraphrased/semantic; endpoint is standard (full-text lives on storage-optimized only) | No embedding cost at all — but zero semantic understanding | "Exact keyword match only, no embeddings required" |
| **Hybrid (`query_type="HYBRID"`, BM25 + vector via Reciprocal Rank Fusion)** | Mixed query styles: semantic questions AND exact identifiers ("XR-2200-B"); recall is the priority and some latency headroom exists | "Latency is the most critical metric" — hybrid adds per-query work (official Q6 turns it OFF); note hybrid caps `num_results` at 200 (vs 10,000 ANN) | One-parameter recall boost (GA) — paid for in query-time latency | "Semantic queries fine, exact part numbers fail" → hybrid; "latency most critical" → hybrid OFF |

---

## Matrix 3 — Retriever vs Reranker [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Retriever alone (ANN/hybrid first stage)** | Latency budget is tight; retrieval quality already adequate; high QPS | Top-k ordering is poor even though the right chunks are *somewhere* in the candidates | Fast, cheap, scales — precision of final ordering limited by embedding similarity | "Sub-100 ms search-bar", "high QPS", "latency critical" |
| **+ Built-in reranker (`databricks_reranker`, `reranker=` param on `similarity_search`)** | RAG agents at low–moderate QPS (~5 QPS baseline) where LLM latency dominates anyway; ~15% quality improvement wanted with zero extra infra; can rerank on text + metadata columns | Strict interactive latency (<100 ms) — it overfetches ~50 docs and reranking takes <1 s (~250 ms short chunks); that budget doesn't fit a search bar | Second-stage precision for one parameter — paid in per-query latency | "Improve relevance without changing index/embeddings, latency tolerant" → built-in reranker |
| **Custom cross-encoder on Model Serving (e.g. ms-marco-TinyBERT)** | Need reranking under a tight latency budget the built-in can't meet, or custom rerank logic | The managed reranker suffices (don't build what exists) | Full control + speed tuning — you own deployment and maintenance | "<100 ms budget but reranking still required" → lightweight cross-encoder on custom serving (documented fallback) |

**Role of reranking (S2 objective):** retriever optimizes *recall* over the whole index; reranker re-scores a small candidate set for *precision* at top-k. Fix recall problems in the retriever/chunking, ordering problems in the reranker.

---

## Matrix 4 — Chunking Strategies [MUST KNOW]

| Strategy | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Fixed-size (+ overlap)** | Homogeneous unstructured text; quick baseline; predictable chunk count and token budget | Documents have meaningful structure (headers, sections) that fixed windows cut mid-thought | Simple + predictable — splits semantic units arbitrarily | "Simplest approach", "uniform plain text" |
| **Recursive (split on paragraphs → sentences → chars)** | General-purpose default for prose; wants natural boundaries while respecting a max token size | Highly structured docs where section semantics matter more than paragraph breaks | Respects local boundaries cheaply — still structure-blind above paragraph level | "Preserve paragraph/sentence boundaries" |
| **Section/structure-aware (split on headers, Markdown/HTML structure)** | Docs with explicit structure: manuals, contracts, HTML/Markdown with headings; metadata (section title) should ride along for filtering | Unstructured text with no reliable markers | Chunks align with author's semantic units + yields filterable metadata — needs parseable structure | "Technical documentation with sections/headers", "keep section titles as metadata" |
| **Semantic (embedding-similarity boundaries)** | Topic drift within long unstructured text; quality worth extra compute | Cost/latency-sensitive pipelines; corpus is huge (embedding-pass expensive) | Best boundary quality — most expensive to compute, less predictable sizes | "Chunk boundaries should follow topic shifts" |
| **Parent-child (small chunks retrieve, parent context generates)** | Precise retrieval needs small chunks BUT the LLM needs surrounding context to answer well | Simple corpus where one granularity works; index-size constrained (stores both levels) | Retrieval precision + generation context — extra storage and lookup complexity | "Retrieval hits are precise but answers lack context" → retrieve child, feed parent |

**Constraint that overrides all rows:** max chunk tokens must fit the *embedding model's context length* (official Q4) — and chunk size drives vector COUNT (see Matrix 5 note). Docs' starting points: 256/512/1024-byte experiments.

---

## Matrix 5 — Small vs Large Embedding Model [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Small (e.g. ctx 512, 0.13 GB, 384-dim)** | Chunks fit its context length; cost/latency prioritized over quality — smallest sufficient model WINS (official Q4, answer A) | Chunks exceed its context window (truncation destroys recall) | Cheapest to serve, smallest vectors → less storage + faster ANN — quality ceiling lower | "Cost and latency more important than quality" + chunk size ≤ its context |
| **Large (e.g. ctx 32k, multi-GB, 1024–4096-dim)** | Quality explicitly prioritized; long chunks require the context length; retrieval eval shows the small model is the bottleneck | The extra context/dimensions buy nothing (512-token chunks don't need a 32k window); latency-sensitive serving | Better representations — more latency, memory, and vector storage (bigger dims = slower similarity search) | "Quality is the top priority" or "chunks up to N tokens" where only the big model's context covers N |

**Two axes never to mix (official Q1):** embedding **dimension** controls vector *size/storage per record*; **chunking** controls vector *count*. A smaller embedding model never reduces record count. Databricks-hosted embedding options: GTE Large (En), BGE Large (En), Qwen3-Embedding-0.6B (preview; `databricks-qwen3-embedding-0-6b` is the recommended managed-embeddings production model on standard endpoints). Storage-optimized endpoints require dimension divisible by 16; platform max dimension 4096.

---

## Matrix 6 — Small vs Large LLM [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Small LLM (mini/nano/8B class)** | Narrow, well-specified tasks: classification, extraction, summarization, routing; high volume; cost/latency bound; can be specialized via fine-tuning/Custom LLM | Complex multi-step reasoning, broad open-ended generation where quality evals show it failing | Cheapest per token, fastest — lower reasoning ceiling | "Simple classification/extraction at scale", "minimize cost per request" |
| **Large LLM (frontier class)** | Complex reasoning, multi-tool agentic orchestration, hard generation tasks; experiment metrics show smaller models fail the quality bar | The task is narrow and a small model already meets the metric — "best model" = best *for the requirement*, not biggest | Highest capability — highest cost + latency | "Multi-step reasoning / supervisor agent" or metrics table where only the large model clears the threshold |

**Decision rule:** right-size from *measured* eval metrics; pick the smallest model that meets the quality requirement (this is also the documented cost lever). A bigger LLM never fixes bad retrieval (see Trap 5).

---

## Matrix 7 — Standard vs Storage-Optimized Vector Search [MUST KNOW — official Q6 territory]

Current documented numbers (verified 2026-08-07):

| Dimension | Standard | Storage-optimized |
|---|---|---|
| Max capacity/endpoint | ~**320M** vectors @768-dim (~160M @1536, ~80M @3072) | ~**1B** vectors @768-dim |
| Vectors per VSU @768-dim | 2M | 64M (32× density; ~7× cheaper per vector) |
| Query latency | low | ~**+250 ms** added |
| High QPS | yes | **no** |
| Sync | continuous or triggered | **triggered only** |
| Indexing speed | baseline | 10–20× faster |
| Filter syntax | dict-based | SQL-like string |
| Embedding dim | ≤4096 | must be divisible by 16 |

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Standard endpoint** | Latency-critical and/or high-QPS serving; near-real-time freshness needed (continuous sync); corpus ≤ ~320M @768d | Corpus approaches ~1B vectors; cost per vector is the dominant concern with relaxed latency | Fast + fresh — 32× less vector density per VSU (costlier at huge scale) | "Latency is the most critical metric" → standard EVEN at 100M vectors (official Q6, answer C) |
| **Storage-optimized endpoint** | Very large corpora (~10M+ where latency tolerable, up to ~1B); cost-per-vector matters; batch/scheduled refresh is fine (triggered sync) | Latency-critical or high-QPS workloads; continuous freshness required | ~7× cheaper + 10–20× faster indexing — +250 ms latency, triggered-only sync, no high-QPS | "900M vectors, nightly refresh, cost-sensitive, relaxed latency" |

**The trap:** corpus size alone never decides. 100M vectors fits standard; the latency sentence decides.

---

## Matrix 8 — Managed vs Self-Managed Embeddings (Delta Sync index) [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Databricks-managed embeddings** (supply text column + embedding endpoint; Databricks computes + syncs) | Least code/maintenance; standard pipeline text→index; want embeddings recomputed automatically on source changes | You need a custom/external embedding model Databricks can't call, or embeddings already exist upstream | Zero embedding-pipeline code — locked to endpoint-callable models | "Least operational overhead", "automatically keep index in sync from a text column" |
| **Self-managed embeddings** (you precompute `array<float>` column; sync still automatic) | Custom embedding model or preprocessing; embeddings produced by an existing pipeline; need full control over embedding computation | You'd rather not own the embedding job; note you **cannot convert to managed later** | Full control — you own compute + consistency of query-time vs index-time embeddings | "Custom fine-tuned embedding model", "embeddings already computed in the Delta table" |
| *(contrast)* **Direct Vector Access index** | Programmatic direct read/write of vectors, no source Delta table sync | You want automatic sync at all (it has none) | Total control — no sync, you manage all updates | "No Delta table / push vectors via API" |

---

## Matrix 9 — Online Inference (endpoint) vs Batch `ai_query()` [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Online: Model Serving endpoint (REST)** | Interactive/user-facing apps; per-request low latency; streaming; unpredictable arrival of single requests | Work is "run the model over this whole table nightly" — an always-on endpoint idles between jobs | Millisecond serving + autoscaling — cost of standing capacity for spiky offline work | "Chatbot / interactive / real-time / streaming responses" |
| **Batch: `ai_query()` / AI Functions in SQL** | Offline enrichment of tables (classify/summarize/extract over millions of rows); scheduled pipelines (Workflows/Lakeflow/Structured Streaming); serverless — no pre-provisioned compute | Interactive per-request serving with a UI waiting | Whole-table SQL in one query, auto parallelization/retries/scaling, `failOnError=false` for row-level fault tolerance, `responseFormat` for structured JSON — not for real-time | "Process an entire Delta table", "SQL pipeline", "no infrastructure to manage" → `ai_query`, not a hand-rolled endpoint loop |

**Sub-rules:** submit the full dataset in ONE query (manual micro-batching reduces throughput); for batch prefer Databricks-hosted `databricks-`-prefixed endpoints (fully managed) — with provisioned throughput recommended for large production batch; task-specific AI Functions (`ai_classify`, `ai_translate`, `ai_parse_document`…) before generic `ai_query`.

---

## Matrix 10 — FM API Pay-Per-Token vs Provisioned Throughput vs External Models [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Pay-per-token** | Getting started, dev/test, demos, sporadic or low-volume traffic; zero setup (preconfigured per-model endpoints) | Production needing throughput/latency guarantees (shared-tier limits ~2 QPS for chat models); fine-tuned models | No commitment, per-token billing — no performance guarantees | "Prototype / proof of concept / intermittent usage / easiest way to start" |
| **Provisioned throughput** | Production workloads needing high throughput, performance guarantees, **fine-tuned/custom models**, or extra security/compliance; large production batch | Tiny/spiky workloads (paying reserved hourly capacity to idle) | Reserved tokens/sec at fixed hourly fee — pay for capacity whether used or not | "Production SLA", "guaranteed performance", "serve our fine-tuned model" |
| **External models** | Route to third-party-hosted LLMs (OpenAI, Anthropic, …) through Databricks for central governance: one credential store, AI Gateway rate limits/guardrails/usage tracking, fallbacks + traffic splitting (external-only features) | The equivalent Databricks-hosted model satisfies the need (data stays in-platform) | Provider choice + centralized governance — data leaves to the provider; per-provider terms | "Company already uses OpenAI/Anthropic API, wants governance/rate limits without changing provider" |

*(Also exists: priority pay-per-token mode for latency-sensitive workloads without provisioning.)*

---

## Matrix 11 — Agent Brick vs Custom Agent (Agent Framework code) [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Agent Bricks (declarative: KA / MAS / IE / Custom LLM)** | Task fits a named pattern: doc Q&A with citations, doc→structured-table extraction, orchestrating existing endpoints, text-task specialization; want auto-generated evaluation + auto-optimization, no code | Custom logic, custom tools, custom orchestration graphs, external framework requirements, bespoke I/O schemas | Fastest to value, platform tunes quality/cost — bounded flexibility | "No/low code", "minimize engineering effort", "automatically optimized", task matches a Brick |
| **Custom agent (Python + MLflow ResponsesAgent)** | Full control: arbitrary tools, LangGraph/LangChain/OpenAI SDK/LlamaIndex, custom state, custom orchestration; then log → UC register → `agents.deploy()` | A Brick already covers it (building what exists = maintenance you were told to avoid) | Unlimited flexibility with MLflow tracing/eval/deploy integration — you own the code and its upkeep | "Complex custom requirements", "specific framework", "custom multi-step logic" |

*(Prototype tier below both: AI Playground for no-code experimentation.)*

---

## Matrix 12 — Single-Agent vs Multi-Agent [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Single agent (+ tools)** | One domain/task family; a tool-calling agent with a few tools covers it; simplest thing that meets the requirement | Genuinely distinct specialized capabilities that already exist as separate agents/endpoints must be combined | Simpler, cheaper, easier to evaluate and debug — one context, one model call chain | Default choice; "add a tool" beats "add an agent" |
| **Multi-agent (supervisor + specialized sub-agents)** | Multiple existing specialized agents/resources (Genie space for structured data + Knowledge Assistant for docs + endpoints); routing/delegation + result synthesis needed | Problem is single-domain — multi-agent adds latency, cost, and debugging surface for nothing | Specialization + reuse of governed assets — coordination overhead, per-subagent permissions | "Combine our existing Genie space and doc assistant", "route questions to the right specialist" |

**Databricks implementations:** Agent Bricks Multi-Agent Supervisor (max 50 subagents; end users need explicit permission on each subagent) or code-first supervisor with `GenieAgent` (databricks-langchain) / LangGraph + Genie Conversation API.

---

## Matrix 13 — Knowledge Assistant vs Multi-Agent Supervisor vs Information Extraction [MUST KNOW]

| Agent Brick | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Knowledge Assistant (GA)** | Q&A chatbot over your documents (UC volumes: txt/pdf/md/ppt/doc…; UC tables; vector search indexes) with **citations**; improve via SME natural-language Guidelines feedback | Structured/SQL questions (that's Genie); doc→table transformation; orchestration of other agents | RAG app without building the pipeline — retrieval design is managed for you (indexes must use databricks-gte-large-en / bge-large-en / qwen3-embedding-0-6b embeddings) | "Chatbot over our documents with cited sources, minimal engineering" |
| **Multi-Agent Supervisor (GA)** | Orchestrate multiple existing agents/tools: Genie spaces, Knowledge Assistants, endpoints, UC functions, MCP servers | Single-domain task; sub-agents don't exist yet (build them first) | Delegation + synthesis across governed assets — max 50 subagents, users need permission on each | "One assistant that routes between our SQL Genie space and our doc assistant" |
| **Information Extraction** | Transform many unlabeled text docs into a **structured UC table** (one row of schema'd fields per doc) — contracts→terms, invoices→line items; built on `ai_extract` | Interactive Q&A (no chat), orchestration; freeform generation | Batch doc→table at scale with a defined JSON schema (string/int/float/bool/enum/objects/arrays) — not conversational | "Extract fields from thousands of PDFs into a Delta table" |

*(Fourth Brick, Custom LLM — Beta: specialize a model for summarization/classification/transformation/generation from examples; not one of the three the S1 objective names.)*

---

## Matrix 14 — Agent Framework (MLflow ResponsesAgent) vs Raw LangChain/LangGraph [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Mosaic AI Agent Framework (wrap in MLflow `ResponsesAgent`)** | Deploying on Databricks: log → register to UC → `agents.deploy()` gives Model Serving endpoint, auto auth passthrough (declared `resources`), Review App, real-time tracing, inference tables, monitoring | Never really "avoided" on-platform — it *wraps* any framework rather than replacing it | Platform integration (governance, auth, observability) for one interface (`predict`/`predict_stream`, OpenAI Responses schema) | "Deploy the agent with logging/tracing/auth on Databricks" — the answer includes ResponsesAgent (ChatModel is deprecated, ChatAgent is previous-gen) |
| **Raw LangChain/LangGraph (authoring layer)** | Authoring orchestration logic, memory graphs, tool routing — `mlflow.langchain.autolog()` traces both; LangGraph checkpointing on Lakebase for durable state | Using it as the *deployment* answer on Databricks (no UC governance, no managed auth, no Review App by itself) | Rich ecosystem for agent logic — deployment/governance is on you unless wrapped | "Which framework builds the graph" vs "how to productionize" — LangChain builds, ResponsesAgent + `agents.deploy` ships |

**Not either/or:** the documented pattern is LangGraph/LangChain *inside* a ResponsesAgent wrapper.

---

## Matrix 15 — Managed vs External vs Custom MCP [MUST KNOW — official Q9 territory]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Managed MCP server (Databricks-hosted)** | The capability is one Databricks already serves: Vector Search (`/api/2.0/mcp/vector-search/...`, newer `ai-search`), UC functions (`/api/2.0/mcp/functions/{catalog}/{schema}`), Genie (`/api/2.0/mcp/genie/{space_id}`) — zero setup, UC-enforced permissions, OAuth scopes | The tool you need isn't a Databricks resource | No maintenance at all — limited to the offered set | "Minimize maintenance" + a Databricks data/tool source → configure managed server by type/identifier (official Q9) |
| **External MCP server (third-party)** | A remote/third-party MCP server exists for the API you need; credentials (API key/OAuth) stored in **UC HTTP connections / Databricks Secrets — never code** (newest docs: MCP Service UC securable, `EXECUTE` grant; Databricks handles OAuth/token refresh so the agent never sees credentials) | No server exists for that system (then custom); or a managed server covers it | Reuse the ecosystem — trust + credential governance handled via UC connection | "Third-party service offers an MCP server, requires an API key" → external + key in Secrets/UC connection (official Q9) |
| **Custom MCP server (host on Databricks Apps)** | No managed/external server covers it (e.g. internal legacy SOAP/REST service); must implement HTTP-compatible transport (streamable HTTP; stdio-only won't work); app name starts with `mcp-` for Playground discovery | Anything a managed/external server already does — custom = the maintenance burden the question forbids | Any capability, UC/Apps-governed — you build and maintain it | "Internal proprietary system, no existing server" → custom on Apps; otherwise custom is the DISTRACTOR |

---

## Matrix 16 — Databricks Apps vs Model Serving Endpoint [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Databricks Apps** | Interactive **user-facing UI** (Streamlit/Dash/Gradio; Node.js React/Angular/Svelte/Express): chat frontends, dashboards, review tools; SSO login, per-user identity via `x-forwarded-access-token` (OBO) or app SP identity; serverless hosting in the workspace | Programmatic API consumption by other services; the "app" is really just an inference API | Full web app + auth handled, no separate infra — hourly compute while running; it *fronts* a serving endpoint rather than replacing it | "Employees need a UI / chatbot interface with corporate login" (official Q8: app backend calls the endpoint — never tokens in the browser) |
| **Model Serving endpoint** | Programmatic REST inference: agents, RAG chains, models consumed by services, `ai_query`, other apps; autoscaling incl. scale-to-zero; `agents.deploy()` target | A human needs a UI (an endpoint has none) | Scalable governed API (CAN QUERY permission model, AI Gateway features) — no user interface | "Expose the agent as an API", "called by downstream systems" |

**Standard architecture:** UI on Apps → app backend (SP or OBO) → Model Serving endpoint. They compose; the exam trap is picking one to do the other's job.

---

## Matrix 17 — User Identity (On-Behalf-Of) vs App/System Identity [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **User identity (on-behalf-of-user)** | Results must respect *each viewer's* UC permissions (per-user rows/tables/spaces); Apps: declared OAuth scopes + downscoped `x-forwarded-access-token` + user consent prompt; Model Serving agents: `AuthPolicy(user_auth_policy=UserAuthPolicy(api_scopes=[...]))` + `ModelServingUserCredentials` **inside `predict`, not `__init__`** (identity known only at runtime) | Background/scheduled jobs with no user in the loop; uniform-access use cases where per-user enforcement adds nothing | Fine-grained per-user governance — needs admin enablement, scope declarations, consent | "Answers must respect each user's permissions", "only rows the viewer may see" |
| **App/system identity (dedicated service principal)** | Uniform access on behalf of the app: shared caches, background processing, calling a shared endpoint for all users equally; Apps auto-inject `DATABRICKS_CLIENT_ID`/`SECRET` OAuth creds; agents declare `resources=[...]` at `log_model` time → auto short-lived credentials | Per-user data isolation is required — the SP sees everything it's granted, over-exposing data to some viewers | Simple, no per-user consent — one identity's permissions apply to ALL users | "Same access for every user", "background job"; grant the app SP CAN QUERY / SELECT explicitly |

**Never:** PATs or any long-lived token in frontend/browser/code — the auto-injected OAuth or OBO token flow is always the answer (official Q8).

---

## Matrix 18 — Evaluation vs Monitoring [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Evaluation (pre-deploy / offline)** | Before release or after any change: run `mlflow.genai.evaluate(data, predict_fn, scorers)` over a **curated eval dataset** (UC table, `inputs`+`expectations`, ≤2,000 rows) as a quality **gate**; compare candidates; regression-test in CI/CD | You need to observe *live traffic* behavior/drift (evaluation only sees the test set) | Controlled, repeatable, can use ground truth — only as good as the dataset's coverage | "Before deploying", "compare two versions", "did the change regress quality", "gate the release" |
| **Monitoring (post-deploy / online)** | Endpoint is live: production monitoring runs **registered scorers on sampled real traces** (`Safety().register(...).start(sampling_config=ScorerSamplingConfig(sample_rate=...))`); inference tables + tracing capture traffic; **alert** on degradation, drift, cost, safety | You haven't shipped yet (nothing to monitor) | Real usage, real distribution — sampled, no ground truth for live requests, findings arrive after users saw them | "Deployed / in production / live traffic / detect degradation over time / alert" |

**Continuity:** the SAME judges/scorers run in both (dev `evaluate()` → prod monitoring) — consistent quality bar. Monitoring findings (bad traces) get curated *back* into the eval dataset via `merge_records(traces)`.

---

## Matrix 19 — Human Rater vs LLM Judge vs Deterministic Scorer [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Human (SME) review** | Ground truth creation (Expectations), calibrating/validating LLM judges, high-stakes or genuinely subjective judgments; tooling: Review App labeling sessions + label schemas | Scoring every trace at scale (cost/latency); raters disagree wildly → fix the **rubric + calibrate** first, never average (official Q10) | Gold-standard judgment — expensive, slow, needs a clear rubric to be consistent | "Experts disagree" → rubric+calibration; "create ground truth" → SMEs via Review App |
| **LLM judge (built-in or Guidelines)** | Scale subjective quality dimensions (relevance, groundedness, safety, guideline adherence) across many traces; after human-aligned validation; production monitoring at a sample rate | No calibration against human judgment exists and stakes are high (uncalibrated judge = noise); trivially checkable properties (waste of tokens) | Human-like judgment at machine scale — costs LLM calls, needs alignment, itself imperfect | "Score 10,000 responses for relevance automatically" |
| **Deterministic custom scorer (`@scorer` function)** | Objectively checkable properties: exact match, format/JSON validity, latency, contains-required-string, tool-call counts; free and perfectly reliable; works in eval AND prod monitoring (class-based `Scorer` subclasses do NOT work in prod monitoring) | The dimension is subjective (no formula for "helpful") | Zero cost, zero variance — only for computable properties | "Verify output is valid JSON / under N ms / cites a source" → code, not a judge |

---

## Matrix 20 — Ground-Truth vs Ground-Truth-Free Evaluation [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Ground-truth judges: `Correctness`, `RetrievalSufficiency` (+ `ToolCallCorrectness`)** | You have (or SMEs can curate) `expectations` — `expected_response`/`expected_facts` (Databricks recommends `expected_facts`: easier to curate); questions like "is the answer factually right", "did retrieval contain all needed facts" | No labeled expectations exist — these judges cannot run (picking them anyway is the trap); live production traffic (no labels) | Strongest correctness signal — costs SME labeling effort | "Eval dataset includes expected answers" → Correctness/RetrievalSufficiency |
| **Ground-truth-free judges: `RelevanceToQuery`, `RetrievalRelevance`, `RetrievalGroundedness`, `Safety`, `Guidelines`, `ToolCallEfficiency` (+ all session-level judges)** | No labels available; production monitoring on live traces; dimensions checkable from inputs/outputs/trace alone (is it relevant? grounded in retrieved context? safe? follows guidelines?) | You specifically need factual-correctness-vs-reference (only ground truth answers that) | Runs anywhere, immediately — verifies groundedness *in the context*, not truth *of the world* | "No ground truth / no labeled data / monitor live traffic" → these five |

**Memorize the short list:** ONLY Correctness, RetrievalSufficiency, ToolCallCorrectness need `expectations`. Everything else runs label-free.

---

## Matrix 21 — Inference Tables vs MLflow Tracing vs Usage Tables vs Agent Monitoring [MUST KNOW]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Inference tables (AI Gateway payload logging)** | Log every **request/response payload** of a serving endpoint to a UC Delta table (`status_code`, `execution_time_ms`, `databricks_request_id`); audit, debugging, building retrain/eval corpora by joining labels | You need *step-level internals* (spans, tool calls, retrieval) — payloads are endpoint-boundary only; near-real-time needs (~1 h landing, 1 MiB payload cap) | Complete I/O audit trail, SQL-queryable — no visibility inside the agent | "Log all requests and responses of the deployed endpoint" |
| **MLflow Tracing** | Step-level observability: spans for each LLM call, retrieval, tool call, latency per step; debugging *why* an answer was wrong; autolog (`mlflow.langchain.autolog()` etc.); prod storage in UC Delta (OTel format, recommended, unlimited) vs experiment (~100k cap) | You only need endpoint-level I/O accounting | Full execution X-ray, substrate for judges/monitoring — more detailed than needed for pure audit | "See intermediate steps / which tool was called / where latency went" |
| **Usage (system) tables: `system.serving.endpoint_usage`, `system.serving.served_entities`, `system.billing.usage`** | **Token counts** per request, usage/cost attribution (`usage_context`, custom tags), account-level spend analysis; account-admin queryable | You need content (payloads/spans) — usage tables hold metrics/metadata, not text | Cost/usage accounting — no payloads at all | "Track token consumption / attribute cost per team" |
| **Agent/production monitoring (Beta)** | Continuous **quality** assessment of live traffic: registered scorers (judges) run on sampled traces (`ScorerSamplingConfig(sample_rate=...)`, ≤20 scorers/experiment), results attached as Feedback assessments (~15–20 min), dashboards | Pre-deploy comparisons (that's `mlflow.genai.evaluate`); exhaustive scoring of all traffic (it samples by design) | Automated live quality signal — sampling + LLM-judge cost | "Continuously assess quality/safety of the live agent" |

**One-line separator:** payloads → inference tables · steps → tracing · tokens/cost → usage tables · live quality scores → agent monitoring.

---

## Matrix 22 — Prompts in Git vs MLflow Prompt Registry [MUST KNOW — official Q7 territory]

| Option | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| **Git files only** | Prompts are static config reviewed with code; changes are rare and naturally coupled to code releases; no non-engineer editing needed | You need runtime promotion/rollback WITHOUT redeploy, environment aliases, UC access control/audit, or lineage to eval runs — Git versions *files*, apps pinned to a commit must rebuild+redeploy to change a prompt | Familiar PR review — no runtime alias indirection; prompt lifecycle welded to app lifecycle | "Track prompt files alongside code" (and that's ALL) — Git-only is the DISTRACTOR whenever promote/rollback appears (official Q7) |
| **MLflow Prompt Registry (UC)** | dev→staging→prod promotion with gates; instant rollback; version history with commit messages; A/B tests; non-engineers edit via UI; lineage to experiments/evals/traces; UC-named `catalog.schema.prompt`, needs `mlflow[databricks]>=3.1.0` | Truly trivial single-prompt scripts where registry setup outweighs benefit | **Immutable versions + mutable aliases**: `register_prompt()` / `load_prompt("prompts:/cat.sch.name@production")` / `set_prompt_alias()`; promotion = repoint alias, rollback = repoint back — **no code change, no redeploy**; `{{var}}` double-brace templates | "Promote across environments / version history / instant rollback" → Registry + aliases; any option that says **"overwrite"** destroys history and is wrong |

---

*Companion files: `08_exam_traps/EXAM_TRAPS.md` (trap library) and `00_exam_strategy/OFFICIAL_SAMPLE_ANALYSIS.md` (the 10 official samples these matrices are calibrated against).*
