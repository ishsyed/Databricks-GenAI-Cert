# FLASHCARDS — Databricks Certified Generative AI Engineer Associate (March 2026)

172 cards. Decision rules over definitions. Organized by exam domain, with a final
meta-deck of exam-language rules. Use active recall: read FRONT, answer aloud, flip.
Cards marked ★ encode rules taken directly from the 10 official sample questions —
know these cold.

Sources: official Mar-2026 exam guide + `RESEARCH_REPORT.md` + the three
`13_sources/research_*.md` files (docs verified 2026-08-07).

---

## Domain 1 — Design Applications (14%)

### Card 1 ★
**FRONT:** Long text in → one short faithful sentence out. Which NLP task category?
**BACK:** **Summarization.** Not "text2text generation" (umbrella term — too generic when a precise category exists), not classification (outputs a label), not sentence splitting. Rule: always pick the MOST SPECIFIC matching task category.

### Card 2
**FRONT:** Route incoming support emails into 6 fixed queues. Task category?
**BACK:** **Text classification** — output is a label from a fixed set, not generated text.

### Card 3
**FRONT:** Pull {merchant, amount, date} from receipts into JSON. Task category?
**BACK:** **Information extraction / structured generation (NER-style)** — fields pulled out of text. Not summarization (no compression), not classification (no fixed label set).

### Card 4
**FRONT:** Decision rule for mapping a business ask to an NLP task?
**BACK:** Long→short text = summarization · label from fixed set = classification · fields out = extraction · answer from provided context = QA · free text out = generation. Most specific category wins.

### Card 5
**FRONT:** You need the model to always emit valid JSON matching a schema. What prompt technique + what API feature?
**BACK:** Format-eliciting prompt (explicit schema + example output in the prompt) and, on Databricks, `responseFormat` with `json_schema` in `ai_query` / structured outputs on the endpoint. Prompt alone is the "design" answer; structured output is the "enforce" answer.

### Card 6
**FRONT:** When do you pick Agent Bricks over writing a custom agent with the Agent Framework?
**BACK:** When the task fits a named Agent Bricks pattern: doc Q&A with citations (Knowledge Assistant), doc→structured-table (Information Extraction), specialize a model for domain text (Custom LLM), orchestrate existing agents/endpoints (Multi-Agent Supervisor). Custom logic / custom tools / external frameworks → Agent Framework code (ResponsesAgent).

### Card 7
**FRONT:** Q&A chatbot over a folder of PDFs, must cite sources, minimal engineering effort. Which Agent Bricks capability?
**BACK:** **Knowledge Assistant** — RAG over UC-volume files / UC tables / Vector Search indexes, answers with citations, improved via SME natural-language Guidelines feedback. Creates a queryable agent endpoint.

### Card 8
**FRONT:** Thousands of contracts → one table row per contract with parties, dates, terms. Which Agent Bricks capability?
**BACK:** **Information Extraction** — unlabeled documents → structured table per a defined JSON schema (built on `ai_extract`). Not Knowledge Assistant (that's Q&A, not batch doc→table).

### Card 9
**FRONT:** You already have a Genie space, a Knowledge Assistant, and a custom agent endpoint. Business wants ONE assistant that routes to all three. Which capability?
**BACK:** **Multi-Agent Supervisor** — orchestrates up to **50** subagents (Genie spaces, Knowledge Assistants, serving endpoints, UC functions, MCP servers). End users need explicit permission on EACH subagent.

### Card 10
**FRONT:** Specialize a foundation model for domain-specific summarization style using ~500 labeled examples, no code. Which capability?
**BACK:** **Custom LLM** (Agent Bricks, Beta) — takes a task description + labeled/unlabeled UC table (or ≥3 manual examples); auto-optimizes prompts (needs **≥100 inputs** for optimization) and may use fine-tuning. Deploys as an endpoint usable from `ai_query`.

### Card 11
**FRONT:** Knowledge Assistant knowledge-source limits worth remembering?
**BACK:** UC-volume files (txt, pdf, md, ppt/pptx, doc/docx); files **>100 MB skipped**; office docs **>500 pages excluded**; or UC tables; or Vector Search indexes built with `databricks-gte-large-en`, `databricks-bge-large-en`, or `databricks-qwen3-embedding-0-6b`.

### Card 12
**FRONT:** Multi-stage reasoning: agent must (1) look up account, (2) query usage, (3) draft an email. What design principle for tools?
**BACK:** Define one tool per discrete capability with clear names/descriptions and order the chain by data dependency — the output of each stage is the input of the next. The LLM picks tools from descriptions; ambiguous or overlapping tools cause mis-routing.

### Card 13
**FRONT:** Chain component selection rule: when does a pipeline need a retriever component at all?
**BACK:** Only when the answer depends on knowledge NOT reliably in the model or the prompt inputs. If all required data arrives as structured input fields, a prompt template + LLM (no retriever) is the simpler correct chain.

### Card 14
**FRONT:** Business goal: "answers must reflect our current price list, updated daily." What does this imply for pipeline inputs?
**BACK:** A frequently refreshed data source retrieved at query time (Delta-synced index or structured lookup) — NOT fine-tuning and NOT static prompt text. Volatile facts never go into weights.

### Card 15 ★
**FRONT:** App receives `transaction_id`, answers billing questions well but fails "when will my order arrive?" Fix?
**BACK:** Add a **structured lookup table keyed by transaction_id** (feature/function table with delivery date). A value keyed by an ID is a lookup problem — not more vector-store documents (policy text ≠ this order's ETA), not fine-tuning (volatile per-order facts), not a prompt heuristic ("add 14 days").

### Card 16 ★
**FRONT:** When IS adding documents to the vector store the right fix for wrong answers?
**BACK:** When failures concern **general explanatory knowledge** (policies, manuals, product docs) that's absent from the corpus — unstructured knowledge, not ID-keyed values.

### Card 17
**FRONT:** RAG vs fine-tuning vs structured lookup — one-line decision rule?
**BACK:** ID-keyed / per-entity / volatile value → **structured lookup (table/tool)**. Unstructured knowledge that changes → **RAG**. Style, format, domain language, task specialization → **fine-tuning**. Fine-tuning is NEVER the answer for facts that change.

### Card 18
**FRONT:** A prompt produces a decent baseline answer but you need a specific tone + structure + refusal behavior. Cheapest lever?
**BACK:** Prompt engineering — system prompt with role, output format, explicit constraints, few-shot examples. Escalate to fine-tuning only when prompting demonstrably can't reach the bar (and quality data exists).

### Card 19
**FRONT:** AI Playground vs Agent Bricks vs custom code — where does each sit?
**BACK:** **AI Playground** = no-code prototyping/model comparison. **Agent Bricks** = declarative, auto-optimized agents for named patterns. **Custom Python agents** (LangGraph/LangChain/OpenAI SDK + ResponsesAgent) = full control for complex requirements. "Fastest / no code / auto-optimized" ⇒ Bricks; "full control / custom orchestration" ⇒ code.

### Card 20
**FRONT:** What input does the Multi-Agent Supervisor need per subagent to route well?
**BACK:** A clear **description of each subagent's domain/capability** — routing is driven by these descriptions. Vague descriptions = misrouted queries.

---

## Domain 2 — Data Preparation (14%)

### Card 21 ★
**FRONT:** 150M embeddings, index caps at 100M records. Which TWO changes reduce record count?
**BACK:** **Increase chunk size** and **decrease chunk overlap.** Record count = number of chunks. Smaller embedding model changes vector SIZE (dimension/bytes), not COUNT — count unchanged.

### Card 22 ★
**FRONT:** The chunk-count arithmetic in one formula?
**BACK:** chunks ≈ corpus_tokens / (chunk_size − overlap). Chunk size ↑ ⇒ count ↓. Overlap ↑ ⇒ effective stride ↓ ⇒ count ↑. Embedding dimension appears NOWHERE in this formula.

### Card 23
**FRONT:** Which axis does embedding dimension control, and which does chunking control?
**BACK:** Dimension → vector SIZE (storage bytes per row, ANN speed). Chunking → vector COUNT (rows). Never mix the axes: a 384-dim model does not fix a row-limit breach.

### Card 24
**FRONT:** 128-token chunks with 50% overlap make the index 4× larger than needed. Two fixes?
**BACK:** Raise chunk size toward the embedding model's context limit; cut overlap to ~10–15%.

### Card 25 ★
**FRONT:** Sources are scanned .jpeg/.png images. Extraction package?
**BACK:** **pytesseract** (OCR). BeautifulSoup/pyquery parse HTML markup; scrapy crawls sites. None read pixels.

### Card 26
**FRONT:** Extraction package per source format — the full mapping?
**BACK:** Images/scans → pytesseract (OCR) · HTML → BeautifulSoup · site crawling → scrapy · PDFs WITH text layer → pypdf/pdfplumber · DOCX → python-docx · many mixed formats → `unstructured`. On-platform PDF parsing → `ai_parse_document`.

### Card 27
**FRONT:** pypdf returns empty strings from vendor-invoice PDFs. Why, and what instead?
**BACK:** The PDFs are scans with no embedded text layer. Use an OCR path (pytesseract / OCR-capable library / `ai_parse_document`).

### Card 28
**FRONT:** HTML product pages full of nav/footer boilerplate are polluting retrieval. Fix?
**BACK:** Parse with BeautifulSoup and STRIP nav/header/footer/boilerplate BEFORE chunking. Extraneous repeated content degrades RAG quality (retriever matches boilerplate, wastes context tokens).

### Card 29
**FRONT:** What content should you filter out of documents before chunking? (list)
**BACK:** Navigation menus, headers/footers, legal boilerplate repeated per page, ads, markup artifacts, duplicate pages. Anything high-frequency and low-information — it wins similarity matches without answering questions.

### Card 30
**FRONT:** Pipeline order: raw documents → queryable Delta source for a Delta Sync index?
**BACK:** Extract (per-format parser) → clean/filter → chunk → write to a **Delta table in UC** with an id + text column (+ metadata columns) → **enable Change Data Feed** (standard endpoints) → create Delta Sync index on it.

### Card 31
**FRONT:** Which table property must the source Delta table have for a Delta Sync index on a STANDARD endpoint?
**BACK:** **Change Data Feed enabled.** (Also: UC-enabled workspace, serverless compute, CREATE TABLE privilege on the schema; `_id` is a reserved column name.)

### Card 32
**FRONT:** Chunking rule for structure-rich documents (contracts with sections, manuals with headings)?
**BACK:** Chunk along **document structure** (sections/headings/paragraphs) rather than fixed windows; keep chunk ≤ the embedding model's context length; keep semantically complete units together. Structure-aware chunking beats blind fixed-size splitting.

### Card 33
**FRONT:** What is the constraint from the embedding model on chunk size?
**BACK:** Max chunk tokens must be ≤ the embedding model's **context length** — otherwise chunks are truncated and content is silently lost from the index.

### Card 34
**FRONT:** Name two "advanced" chunking strategies and when to use each.
**BACK:** **Parent-document / small-to-big**: embed small chunks for precise matching, return the larger parent section for context. **Semantic chunking**: split at meaning boundaries (embedding-similarity shifts) for unstructured prose. Also: overlapping windows for continuity; metadata-enriched chunks (titles/headers prepended) for better matching.

### Card 35
**FRONT:** Retrieval evaluation metrics — the ones to know and what they measure?
**BACK:** **Recall@k** — fraction of relevant docs retrieved in top k (primary retriever metric). **Precision@k** — fraction of top k that is relevant. **MRR/NDCG** — rank-position quality. In MLflow: `RetrievalRelevance` (no ground truth), `RetrievalSufficiency` (needs ground truth), document-level judges over trace retriever spans.

### Card 36
**FRONT:** Role of re-ranking in retrieval design?
**BACK:** Second-stage precision: overfetch candidates with fast ANN, then a cross-encoder rescores query+document pairs and reorders so the truly relevant docs sit in the few slots that fit the LLM context. Trades **added query latency** for precision.

### Card 37
**FRONT:** Databricks built-in reranker — name, mechanics, numbers?
**BACK:** `databricks_reranker`, passed as a `reranker` argument to `similarity_search`; auto-overfetches **~50 docs**, reranks in **<1 s** (~250 ms short chunks), ~**15% quality gain**, suited to RAG at low/moderate QPS (~5 QPS). NOT for <100 ms search bars — deploy a lightweight cross-encoder on custom serving for those.

### Card 38
**FRONT:** Which retrieval-quality lever do docs call "your biggest lever"?
**BACK:** **Metadata filtering** — can cut the search space 90%+ before ANN even runs. Cheap, precise, and improves both speed and relevance.

### Card 39
**FRONT:** Doc chunk-size starting points suggested by Databricks retrieval-quality docs?
**BACK:** Try 256 / 512 / 1024 (bytes/tokens as starting grid) and evaluate — chunk size is an empirical knob validated by retrieval evaluation, not a constant.

### Card 40
**FRONT:** When identifying source documents for a RAG app, what's the test for "does this belong in the corpus"?
**BACK:** Does it contain the **unstructured knowledge needed to answer target user questions**? Coverage of question domains, freshness, and authority — not "everything we have". Missing-domain failures → add docs; ID-keyed failures → structured lookup instead.

### Card 41
**FRONT:** Where do chunk metadata columns (source doc, section, date, product) pay off downstream? (2 places)
**BACK:** (1) **Metadata filters** at query time (narrow search space per user/product/date); (2) **citations/attribution** in answers and eval (which doc did this come from). Write them into the Delta table alongside the chunk text.

---

## Domain 3 — Application Development (30%)

### Card 42 ★
**FRONT:** Chunks ≤512 tokens; cost + latency beat quality. Embedding model options escalate ctx length AND size. Pick?
**BACK:** The **smallest model whose context length covers the chunk size** (512 ctx, 0.13 GB, 384-dim). Extra context/dimensions buy nothing for 512-token chunks and cost latency, memory, vector storage.

### Card 43
**FRONT:** Chunks up to 900 tokens, latency-sensitive. Models: X(ctx 512, tiny), Y(ctx 1024, small), Z(ctx 8192, huge). Pick and why.
**BACK:** **Y.** X truncates 900-token chunks (silent data loss); Z overpays in latency/cost. Rule: smallest model with ctx ≥ max chunk tokens.

### Card 44
**FRONT:** Why does a 4096-dim embedding model raise cost even if its inference latency matches a 384-dim model?
**BACK:** ~10× vector storage per row and slower ANN similarity search at query time — dimension is a standing tax on the index, forever.

### Card 45
**FRONT:** Embedding models currently on Databricks FMAPI pay-per-token?
**BACK:** **GTE Large (En)**, **BGE Large (En)**, **Qwen3-Embedding-0.6B** (public preview). Production recommendation for managed-embedding standard endpoints: `databricks-qwen3-embedding-0-6b` on provisioned throughput.

### Card 46
**FRONT:** Model selection from a model card / hub metadata — which fields decide?
**BACK:** Context length (fits your prompt+retrieval?), task suitability (chat/instruct vs base vs code), size (latency/cost), license (commercial use allowed?), benchmark scores relevant to YOUR task, language coverage. Match card facts to app attributes; ignore leaderboard rank per se.

### Card 47
**FRONT:** Choosing "the best model from experiment metrics" — the rule?
**BACK:** Pick the model that best satisfies the **stated business constraint**, not the best average score: if latency is the constraint, best quality under the latency budget; if quality gates, smallest/cheapest model above the quality bar. Read which metric the scenario privileges.

### Card 48
**FRONT:** Reasoning-heavy multi-step agent task vs high-volume simple classification — model size rule?
**BACK:** Multi-step reasoning/tool orchestration → larger frontier model. High-volume simple task (classify, extract, summarize short text) → smallest model that passes evaluation. "Smallest model adequate for the task" is the Databricks cost framing.

### Card 49
**FRONT:** Qualitative assessment of LLM responses — which dimensions do you check before any metric exists?
**BACK:** Faithfulness/groundedness (supported by context?), relevance (answers the question?), safety/toxicity, format compliance, tone. This "vibe check" precedes formal eval and seeds guidelines/rubrics.

### Card 50
**FRONT:** Augmenting a prompt from user input — what do you inject beyond the raw question?
**BACK:** Extracted fields (IDs, product names), detected intent, user/session context, and retrieved chunks — each in clearly delimited sections of the template. Structure beats concatenation: label the sections so the model knows what's context vs question.

### Card 51
**FRONT:** Guardrail layers for an LLM app on Databricks — name the stack.
**BACK:** (1) **AI Gateway guardrails** — safety filter + PII detection (None/Block/Mask) on requests/responses at the endpoint; (2) **system-prompt instructions** (scope, refusals); (3) **UC permissions** limiting what tools/data the agent can reach; (4) **`Safety` scorer** in eval + production monitoring. Defense in depth — gateway is the platform answer for "block harmful content with no code".

### Card 52
**FRONT:** Prompt-injection / malicious-input defenses on the exam?
**BACK:** Gateway safety guardrails, input validation/intent classification before tools run, least-privilege tool + data access (UC), and never letting retrieved/user text override the system prompt. There is no single magic filter — the correct option pairs gateway guardrails with least privilege.

### Card 53
**FRONT:** Current recommended MLflow authoring interface for agents, and its lineage?
**BACK:** **`ResponsesAgent`** (OpenAI Responses schema-compatible). Lineage: `ChatModel` (+SplitChatMessageRequest/StringResponse) **deprecated** → `ChatAgent` (previous gen) → **ResponsesAgent** (current). Any answer proposing ChatModel is stale.

### Card 54
**FRONT:** What do you implement on a ResponsesAgent subclass, and what does it wrap?
**BACK:** `predict()` and `predict_stream()`. It wraps an agent written in ANY framework (LangGraph, LangChain, OpenAI SDK, plain Python) to standardize I/O; gives streaming deltas, multiple messages incl. intermediate tool calls, `custom_inputs`/`custom_outputs`.

### Card 55
**FRONT:** Why wrap a working LangGraph agent in ResponsesAgent at all?
**BACK:** Standard schema unlocks the Databricks toolchain: MLflow logging, tracing, `agents.deploy()` serving, Review App, evaluation, monitoring — all expect the standard interface.

### Card 56
**FRONT:** Multi-agent needs to answer natural-language questions over governed structured data. Which component and how?
**BACK:** **Genie space** as a subagent — via `GenieAgent` (databricks-langchain), the Genie **Conversation API**, or the managed Genie **MCP server**. Genie generates SQL over curated tables on a SQL warehouse; UC enforces per-identity table access.

### Card 57
**FRONT:** Genie Conversation API — the call sequence?
**BACK:** `POST .../spaces/{id}/start-conversation` (initial question) → **poll** `GET .../messages/{message_id}` every 1–5 s (statuses IN_PROGRESS → COMPLETED/FAILED) → `GET .../query-result/{attachment_id}` for rows. Follow-ups: `POST .../conversations/{id}/messages` keeps context. It is a **polling** API, not streaming.

### Card 58
**FRONT:** What does a Genie space's data team curate to make Genie reliable?
**BACK:** Trusted tables, text instructions (business definitions), example SQL queries, and trusted assets (parameterized queries/UC functions). Genie quality is a curation problem, not a bigger-model problem.

### Card 59
**FRONT:** Evaluation vs monitoring — the phase rule?
**BACK:** **Evaluation** = pre-deploy: curated dataset, `mlflow.genai.evaluate()`, acts as a quality GATE. **Monitoring** = post-deploy: live traffic, sampled scorers on traces, inference tables, ALERTS on drift/regression. Same scorers can serve both; the phase and data source differ.

### Card 60
**FRONT:** LangChain integration package for Databricks, and its key classes?
**BACK:** `databricks-langchain` — `ChatDatabricks` (endpoint-backed chat model), `DatabricksEmbeddings`, `VectorSearchRetrieverTool` (works with the built-in reranker with no code change), `GenieAgent`, `UCFunctionToolkit`.

### Card 61
**FRONT:** Chunking strategy revision driven by evaluation: retrieval recall is high but answers miss surrounding context. Change?
**BACK:** Chunks too small/fragmented — increase chunk size or adopt parent-document retrieval (small chunks matched, parent returned). Inverse: retrieval imprecise / chunks contain multiple topics → decrease chunk size / structure-aware splits.

### Card 62
**FRONT:** Where do intermediate tool-calling steps of an agent surface for debugging?
**BACK:** **MLflow Tracing** — the trace's spans record each LLM call, retrieval, and tool invocation with inputs/outputs/latency. Enable with `mlflow.langchain.autolog()` (covers LangGraph too) or `@mlflow.trace` for custom code.

### Card 63
**FRONT:** One-line autolog calls worth knowing, and their coverage quirk?
**BACK:** `mlflow.openai.autolog()` (also captures Databricks FMAPI via the OpenAI client), `mlflow.langchain.autolog()` (LangChain AND LangGraph), plus anthropic/dspy/bedrock/autogen. Multiple can combine into one cohesive trace.

### Card 64
**FRONT:** `custom_inputs` / `custom_outputs` on ResponsesAgent — when do they appear as the right answer?
**BACK:** When the app must pass **extra non-message data** (user context, filters, flags) into or out of an agent without abusing the message list.

### Card 65
**FRONT:** Foundation Model API flavors and when each is right?
**BACK:** **Pay-per-token** — zero setup, per-token billing; dev/test, sporadic, low volume (~2 QPS shared tier). **Provisioned throughput** — reserved capacity, hourly fee; production, throughput/latency guarantees, fine-tuned models, compliance. **External models** — third-party LLMs (OpenAI/Anthropic) governed centrally via Databricks with Gateway features.

### Card 66
**FRONT:** Requirement: serve a fine-tuned Llama variant in production. Which serving flavor?
**BACK:** **Provisioned throughput** — pay-per-token serves only the preconfigured shared models; provisioned throughput supports fine-tuned/custom variants of supported architecture families, with performance guarantees.

### Card 67
**FRONT:** "Latency-sensitive but can't justify provisioned throughput" — what exists between the two?
**BACK:** **Priority pay-per-token ("priority mode")** — consistent performance for latency-sensitive workloads without provisioning.

### Card 68
**FRONT:** Guardrail requirement: "block requests containing customer SSNs before they reach ANY model on the endpoint." Config?
**BACK:** AI Gateway **PII detection on input, mode Block** (Mask would redact and continue; Block rejects). Configured on the serving endpoint's Gateway settings — zero app code.

### Card 69
**FRONT:** Two caveats on AI Gateway output guardrails?
**BACK:** Output guardrails are **not supported for embeddings models or for streaming** responses.

### Card 70
**FRONT:** The system prompt asks the model to answer only from provided context. What eval scorer verifies this behavior?
**BACK:** `RetrievalGroundedness` — checks the response is supported by retrieved context (anti-hallucination), no ground truth needed (reads the trace).

### Card 71
**FRONT:** What decides between hybrid search ON vs OFF in an app? (two-sided rule)
**BACK:** ON when queries contain **exact tokens** — SKUs, error codes, names — that pure semantic search misses, and latency headroom exists (hybrid adds per-query work). OFF when latency is the critical metric and semantic-only recall is adequate.

---

## Domain 4 — Assembling and Deploying Applications (22%)

### Card 72
**FRONT:** Canonical agent path from code to endpoint (March-2026 exam answer)?
**BACK:** Author (ResponsesAgent) → `mlflow.pyfunc.log_model(python_model="agent.py", resources=[...])` (models-from-code) → `mlflow.register_model(...)` to **Unity Catalog** → **`databricks.agents.deploy(uc_model_name, version)`** → Model Serving endpoint.

### Card 73
**FRONT:** What does `agents.deploy()` create besides the endpoint? (5 things)
**BACK:** Short-lived credentials for declared resources · **Review App** for stakeholder feedback · real-time **MLflow tracing** to an experiment · **inference tables** (request/response logging) · production monitoring (beta). Also supports `scale_to_zero_enabled` and zero-downtime version rollout.

### Card 74 ★
**FRONT:** Deployed RAG agent gets 403s calling its vector index, works in the notebook. First thing to check?
**BACK:** The **`resources` declared at `log_model` time** — automatic auth passthrough only provisions short-lived credentials for resources declared at logging. A RAG agent must declare BOTH `DatabricksVectorSearchIndex` AND the `DatabricksServingEndpoint` it calls.

### Card 75
**FRONT:** Name the resource classes for auth passthrough (the common six).
**BACK:** From `mlflow.models.resources`: `DatabricksVectorSearchIndex`, `DatabricksServingEndpoint`, `DatabricksSQLWarehouse`, `DatabricksFunction`, `DatabricksGenieSpace`, `DatabricksTable` (also UCConnection, App, Lakebase).

### Card 76
**FRONT:** Agent must see only the data the QUERYING USER may see. Mechanism at logging + in code?
**BACK:** **On-behalf-of-user auth**: log with `auth_policy=AuthPolicy(system_auth_policy=SystemAuthPolicy(resources=[...]), user_auth_policy=UserAuthPolicy(api_scopes=[...]))`; in code build `WorkspaceClient(credentials_strategy=ModelServingUserCredentials())` — **inside `predict`**, not `__init__` (user identity is only known at runtime). Token is downscoped to declared scopes.

### Card 77
**FRONT:** System auth (resources) vs user auth (OBO) — when is each the right answer?
**BACK:** **System/app identity**: shared resources every user may use (the LLM endpoint, a shared index). **OBO/user identity**: per-user data entitlements — "answers must respect the user's permissions". Exam phrase "user permissions must be preserved" ⇒ OBO.

### Card 78
**FRONT:** What must a logged RAG model include for a valid, reviewable deployment? (the log_model checklist)
**BACK:** Flavor/interface (pyfunc / models-from-code), dependencies (`pip_requirements`), **input_example**, **signature** (auto-inferred for ResponsesAgent), `resources` for auth, and registration target `catalog.schema.model`. Missing signature/deps = deployment-time failure.

### Card 79
**FRONT:** Register a model to UC — the two code routes + naming rule?
**BACK:** `mlflow.set_registry_uri("databricks-uc")`, then either `registered_model_name="cat.schema.model"` in `log_model()`, or `mlflow.register_model(model_uri, "cat.schema.model")`. Three-level name required; each registration = new **version**; stages don't exist in UC — use **aliases**.

### Card 80
**FRONT:** UC model alias — set it, load by it, and why?
**BACK:** `client.set_registered_model_alias("cat.sch.model", "Champion", 1)`; load `models:/cat.sch.model@Champion`. Aliases are **mutable pointers to immutable versions** — promotion/rollback = repoint alias, no code change.

### Card 81
**FRONT:** UC privileges to register vs to load a model?
**BACK:** Register: `USE CATALOG` + `USE SCHEMA` + **`CREATE MODEL`**. Load/use: `EXECUTE` on the model (+ USE on catalog/schema).

### Card 82
**FRONT:** Custom pyfunc with pre/post-processing — when is it the answer over plain flavor logging?
**BACK:** When serving must run code around the model: input parsing/validation, prompt assembly, output filtering/formatting. Subclass `mlflow.pyfunc.PythonModel`, implement `load_context` + `predict`, log with dependencies. "Endpoint must transform request/response" ⇒ custom pyfunc.

### Card 83 ★
**FRONT:** Standard vs storage-optimized Vector Search — the numbers table.
**BACK:** Standard: ~**320M** vectors @768d cap (160M @1536, 80M @3072), **2M**/VSU, low latency, high-QPS OK, continuous OR triggered sync. Storage-optimized: ~**1B** @768d, **64M**/VSU (32×), **+~250 ms** latency, **10–20× faster indexing**, **triggered sync only**, no high-QPS, SQL-string filters, up to ~7× cheaper per vector.

### Card 84 ★
**FRONT:** "Latency is the most critical metric", 100M vectors, accuracy welcome if latency unharmed. Endpoint + levers?
**BACK:** **STANDARD** endpoint (100M fits under 320M; storage-optimized adds ~250 ms), **hybrid OFF, reranker OFF** (both cost query-time latency), accuracy via a **fine-tuned/custom embedding model** — its cost lands upfront in development, zero at query time. (Official Q6, answer C.)

### Card 85
**FRONT:** The lever→cost-location map for retrieval accuracy?
**BACK:** Fine-tuned embeddings → **upfront** cost, zero query-time. Hybrid search → **query-time latency**. Reranking → **query-time latency**. Storage-optimized → **latency + freshness** traded for scale/cost. Choose levers whose cost lands where the scenario says cost is acceptable.

### Card 86
**FRONT:** 900M SKUs, nightly catalog refresh, cost-sensitive, relaxed latency. Config?
**BACK:** **Storage-optimized** endpoint, **triggered sync** (nightly), hybrid ON acceptable. This is the mirror-image of official Q6 — same knobs, opposite constraint.

### Card 87
**FRONT:** Delta Sync index — managed vs self-managed embeddings?
**BACK:** **Managed**: you give a text column + embedding endpoint; Databricks computes embeddings and keeps them synced. **Self-managed**: you precompute an `array<float>` column; sync of rows still automatic. Cannot convert self-managed → managed later.

### Card 88
**FRONT:** Delta Sync vs Direct Vector Access index?
**BACK:** **Delta Sync**: auto-syncs from a source Delta table (the default RAG answer). **Direct Vector Access**: you push/read vectors via API, NO automatic sync — for custom pipelines managing their own updates.

### Card 89
**FRONT:** Continuous vs triggered sync — cost/freshness/availability rule?
**BACK:** **Continuous**: seconds-fresh, provisioned compute stays up (higher cost), STANDARD endpoints only. **Triggered**: manual/scheduled, cheaper, the ONLY mode on storage-optimized. "Docs update nightly" ⇒ triggered; "must reflect changes in seconds" ⇒ continuous (⇒ standard endpoint).

### Card 90
**FRONT:** Vector Search limits: max dim, indexes/endpoint, max results, row size, source column?
**BACK:** Max embedding dimension **4096** · **50 indexes per endpoint** (consolidate for cost) · results: **10,000** ANN / **200** hybrid & full-text · row ≤ **100 KB** · embedding-source column ≤ **32,764 bytes** · query text ≤ 32,764 chars · storage-optimized dims must be **divisible by 16**.

### Card 91
**FRONT:** Hybrid search — mechanism and the one-parameter enable?
**BACK:** Semantic ANN + **BM25** keyword, fused by **Reciprocal Rank Fusion**; `query_type="HYBRID"` on `similarity_search()` (also `"ann"` default, `"FULL_TEXT"` beta = BM25-only index on storage-optimized). ANN algorithm underneath: HNSW, L2 distance.

### Card 92
**FRONT:** Filter syntax difference between endpoint types?
**BACK:** **Standard**: dict — `{"price <": 200}`, `{"title NOT": "Hercules"}`. **Storage-optimized**: SQL-like string — `'price < 200'`, `'title IN ("Ares","Athena")'`, LIKE with `%`. A question showing a filter string implies storage-optimized.

### Card 93
**FRONT:** Three ways to query a Vector Search index?
**BACK:** Python SDK (`databricks-vectorsearch`, `index.similarity_search(...)`), REST `POST /api/2.0/vector-search/indexes/{name}/query`, and SQL **`vector_search()`** table function.

### Card 94
**FRONT:** VSU billing facts worth a mark?
**BACK:** Billing unit = Vector Search Units; min 1 VSU; scales with index size; billing starts at index creation, stops **24 h after last index deletion**; consolidate up to 50 small indexes per endpoint rather than one endpoint each.

### Card 95 ★
**FRONT:** `ai_query()` signature essentials?
**BACK:** `ai_query(endpoint, request[, returnType][, failOnError][, modelParameters][, responseFormat][, files])`. Caller needs **CAN QUERY** on the endpoint. Works against FMAPI (incl. pay-per-token), external models, and custom endpoints.

### Card 96
**FRONT:** In a 10M-row batch job, one bad row must not kill the query. Which ai_query flag?
**BACK:** **`failOnError => false`** — returns a STRUCT of `response` + `errorMessage` per row instead of failing the whole query. `responseFormat` with `json_schema` gives schema-compliant structured output.

### Card 97
**FRONT:** Batch inference best practice per current docs (3 rules)?
**BACK:** (1) Prefer task-specific **AI Functions** (`ai_classify`, `ai_translate`, `ai_parse_document`…), `ai_query` for custom prompts; (2) **submit the full dataset in ONE query** — AI Functions handle parallelization/retries/scaling, manual mini-batching hurts throughput; (3) prefer **Databricks-hosted `databricks-*` endpoints** for batch (managed capacity) over hand-provisioned endpoints.

### Card 98
**FRONT:** Batch scoring of a table vs real-time chat — deployment surface for each?
**BACK:** Batch/table → **`ai_query` in SQL** (serverless, no standing endpoint of your own). Real-time/interactive → **Model Serving endpoint** (agents via `agents.deploy`). "Score 5M rows nightly" is never a real-time-endpoint answer.

### Card 99
**FRONT:** Persistent multi-turn conversation state for a custom agent — the current-answer stack?
**BACK:** **Lakebase** (managed Postgres OLTP) — documented pattern: **LangGraph checkpointing backed by Lakebase** with thread IDs. Long-term cross-session memory → **managed agent memory** (Beta): UC-securable memory stores with scopes/paths. "Online tables" and DIY Delta state are the stale answers.

### Card 100
**FRONT:** Managed agent memory (Beta) — governance facts?
**BACK:** Memory stores are **Unity Catalog securables** (privileges CREATE/READ/WRITE MEMORY STORE); entries keyed by **scope** (user/group isolation, `user_client` auto-binds end-user id) + hierarchical path; short-term session memory binds a store to conversations via the `databricks-openai` client.

### Card 101 ★
**FRONT:** Prompt promotion dev→staging→prod with history + instant rollback. Mechanism?
**BACK:** **MLflow Prompt Registry**: immutable **versions** + mutable **aliases**. Promote = `set_prompt_alias` repoints `staging`/`production`; rollback = repoint back; apps load `prompts:/cat.schema.name@production` so NO redeploy. Any option that says "overwrite" has no rollback and is wrong. Git branches version files but have no runtime alias indirection (redeploy required).

### Card 102
**FRONT:** Prompt Registry — storage, APIs, template syntax?
**BACK:** Stored in **Unity Catalog** (`catalog.schema.prompt_name`; needs CREATE FUNCTION/EXECUTE on schema). APIs under `mlflow.genai`: `register_prompt`, `load_prompt`, `search_prompts`, `set_prompt_alias`, `delete_prompt_alias`. Templates use **double braces** `{{question}}`; `.format(question=...)`; `to_single_brace_format()` for LangChain.

### Card 103
**FRONT:** Prod regression traced to yesterday's prompt change — fastest safe recovery?
**BACK:** Repoint the `production` **alias** to the previous prompt version. No code deploy, seconds to execute, fully audited.

### Card 104
**FRONT:** CI/CD for a RAG app — what gets tested/promoted, and how, per component?
**BACK:** **Prompts**: registry versions + alias promotion, eval gate before repointing. **Models/agents**: UC versions + aliases, `mlflow.genai.evaluate()` as the CI quality gate. **Index updates**: pipeline writes Delta → sync (triggered in a job step); validate retrieval evals post-sync. **Components**: unit-test tools/parsers; scenario-eval the chain.

### Card 105 ★
**FRONT:** MCP — the three integration types and the selection rule?
**BACK:** **Managed** (Databricks-hosted: Vector Search, UC functions, Genie — zero setup) · **External** (third-party MCP server; credentials held by Databricks, never in code) · **Custom** (your own server hosted on **Databricks Apps**). Rule: managed exists → use it; third-party server exists → external + stored credential; build custom ONLY when neither covers the need. Never rebuild, never hardcode keys. (Official Q9: managed by type/identifier + external with key in **Databricks Secrets**.)

### Card 106
**FRONT:** Managed MCP server URL patterns (exam-era trio)?
**BACK:** Vector Search: `https://<ws>/api/2.0/mcp/vector-search/{catalog}/{schema}/{index}` (now `ai-search`, old prefix still works) · UC functions: `/api/2.0/mcp/functions/{catalog}/{schema}/{function}` · Genie: `/api/2.0/mcp/genie/{space_id}`. All OBO auth, UC-enforced permissions.

### Card 107
**FRONT:** Where does an EXTERNAL MCP server's API key live?
**BACK:** Held by Databricks, never by the agent: exam-sample phrasing = **Databricks Secrets referenced from the MCP config**; current docs = **UC HTTP connection / MCP Service securable** stores the credential and handles OAuth/token refresh — "the agent never sees them". NEVER in code, env-hardcoded, or the browser.

### Card 108
**FRONT:** Custom MCP server on Databricks — hosting requirements?
**BACK:** Host as a **Databricks App**; must implement an HTTP-compatible transport (**streamable HTTP** — stdio-only servers won't work); reachable at `https://<app-url>/mcp`; governed by Apps permissions + OAuth; app name should start with `mcp-` for AI Playground discovery.

### Card 109
**FRONT:** `databricks-mcp` client library — the two calls to know?
**BACK:** `DatabricksMCPClient.list_tools()` (discovery, handles Databricks auth) and `get_databricks_resources(server_url)` — returns the resource objects to declare in `log_model` for auth passthrough when deploying the MCP-using agent.

### Card 110 ★
**FRONT:** Databricks Apps — what identity does an app itself have?
**BACK:** A **dedicated service principal per app** (not reusable across apps). OAuth client credentials auto-injected as env vars **`DATABRICKS_CLIENT_ID` / `DATABRICKS_CLIENT_SECRET`**; the SDK picks them up. The SP needs **explicit grants on every resource** (CAN USE warehouse + SELECT on tables; CAN QUERY on endpoints).

### Card 111 ★
**FRONT:** Databricks Apps on-behalf-of-user — mechanism?
**BACK:** Databricks forwards the user's **downscoped access token** in the **`x-forwarded-access-token`** HTTP header; the app declares **OAuth scopes** (defaults iam read scopes; add `sql`, `genie`, `model-serving`...); users see a **consent prompt** on first access; admins can restrict allowed scopes.

### Card 112 ★
**FRONT:** Browser UI must call an agent endpoint with no long-lived tokens in the client, per-user permissions enforced. Architecture?
**BACK:** UI → **authenticated app backend** (Databricks App: SSO in front) → endpoint. Backend holds credentials (app SP and/or OBO). NEVER: PAT in JavaScript, API key embedded in a public endpoint, public bucket. "Per-user permissions" ⇒ user identity (OBO), not just app identity. (Official Q8, answer A.)

### Card 113
**FRONT:** Why are PATs the wrong answer in every Apps/agent auth question?
**BACK:** Long-lived, not downscoped, bypass the per-user consent/scope model, leak via code/browser/logs, and route-optimized endpoints don't even accept them. Correct patterns: app SP OAuth (auto-injected), OBO forwarded tokens, `resources`/`auth_policy` passthrough for agents.

### Card 114
**FRONT:** Interactive UI selection: Databricks App vs Slack/Teams bot vs Review App?
**BACK:** **App**: custom UI in-workspace, SSO, per-user auth (Streamlit/Dash/Gradio; React/Angular/Svelte/Express). **Slack/Teams**: meet users in existing chat tools (webhook/bot wiring to the endpoint). **Review App**: NOT a product UI — it's the SME feedback/labeling surface that ships with `agents.deploy`.

### Card 115
**FRONT:** Route optimization on serving endpoints — the three gotchas?
**BACK:** (1) Custom model + feature serving endpoints ONLY — not FMAPI/external; (2) must be enabled **at creation** (`route_optimized: true`), can't retrofit; (3) **OAuth tokens only — PATs not supported**. Purpose: higher QPS, stabler lower latency.

### Card 116
**FRONT:** Vector Search production auth tip that shows up as a distractor-killer?
**BACK:** **Service-principal OAuth tokens** recommended for production queries — "up to 100 msec faster" than PATs.

---

## Domain 5 — Governance (8%)

### Card 117
**FRONT:** PII controls — the two documented layers and when each applies?
**BACK:** **Serving path**: AI Gateway **PII detection** (None/Block/Mask) on endpoint requests/responses. **Data path**: **UC column masks** (SQL UDF transforms column values) + **row filters**, scaled via **ABAC policies** on governed tags. Exam: masking as a guardrail at serving = Gateway; masking data at rest/query-time = UC masks.

### Card 118
**FRONT:** "Mask PII in responses but keep answering" vs "reject any request containing PII" — Gateway modes?
**BACK:** Mask → **Mask** mode (redacts, continues). Reject → **Block** mode. `None` disables. Available on both input (requests) and output (responses); output side unsupported for embeddings/streaming.

### Card 119
**FRONT:** Column mask vs row filter in UC?
**BACK:** **Column mask**: SQL UDF transforms the VALUE of a column per-querier (e.g. redact email). **Row filter**: SQL UDF decides row VISIBILITY. Both query-time, policy attached to the table; ABAC attaches them at catalog/schema scale via governed tags.

### Card 120
**FRONT:** Guardrails against malicious/adversarial inputs — the exam-shaped answer?
**BACK:** AI Gateway **safety filtering** on the endpoint + least-privilege UC access for the agent identity + input validation in the app. The distractor is always "prompt the model to behave" alone — instructions are not a security boundary.

### Card 121
**FRONT:** A source dataset's license forbids commercial redistribution. What's the governed answer?
**BACK:** **Exclude it** (or license it properly) — legal/licensing review of every corpus source is a data-prep gate. Also check model licenses (some model cards restrict commercial use). "It's only used for retrieval" does NOT waive licensing.

### Card 122
**FRONT:** Problematic source text (PII, copyrighted, toxic) is needed for coverage. Alternatives?
**BACK:** Redact/mask the problematic fields before indexing · substitute licensed or synthetic equivalents · restrict via UC permissions to entitled users · drop the source. Pick the least-destructive option that removes the legal/PII exposure.

### Card 123
**FRONT:** Who can query AI Gateway usage system tables, and what's in them?
**BACK:** **Account admins**: `system.serving.endpoint_usage` (per-request **token counts**, request metadata; tokens estimated as (len+1)/4 when the model doesn't report) and `system.serving.served_entities` (endpoint/model metadata). `usage_context` (≤10 KiB map) attributes usage to end users/projects for chargeback.

### Card 124
**FRONT:** Where do eval datasets, prompts, models, memory stores, and traces all live for governance?
**BACK:** **Unity Catalog** — ACLs, lineage, audit for every GenAI asset: models (`cat.sch.model`), prompts (`cat.sch.prompt`), eval datasets (UC tables), traces (UC Delta, OTel format), memory stores (UC securables). "Governed / audited / access-controlled" ⇒ the UC-backed option.

---

## Domain 6 — Evaluation and Monitoring (12%)

### Card 125 ★
**FRONT:** Which built-in judges REQUIRE ground truth (`expectations`)?
**BACK:** **`Correctness`** (expected_response/expected_facts), **`RetrievalSufficiency`**, and **`ToolCallCorrectness`**. Everything else — `RelevanceToQuery`, `RetrievalRelevance`, `RetrievalGroundedness`, `Safety`, `Guidelines`, `ToolCallEfficiency`, all session-level judges — runs WITHOUT ground truth.

### Card 126 ★
**FRONT:** "No labeled data exists yet" — which quality judges can you still run on a RAG app?
**BACK:** `RelevanceToQuery`, `RetrievalRelevance`, `RetrievalGroundedness`, `Safety`, `Guidelines` — the no-ground-truth set. You CANNOT run `Correctness` or `RetrievalSufficiency` until expectations exist.

### Card 127
**FRONT:** `mlflow.genai.evaluate()` — the four arguments and data schema?
**BACK:** `data` (rows of `inputs` / optional `outputs` / optional `expectations`), `predict_fn` (app function, must emit one trace — `@mlflow.trace` if needed), `scorers=[...]`, optional `model_id` to link the app version. Old form `mlflow.evaluate(model_type="databricks-agent", extra_metrics=…)` is DEPRECATED.

### Card 128
**FRONT:** MLflow 2 → 3 rename table (the four that get tested)?
**BACK:** `mlflow.evaluate` → **`mlflow.genai.evaluate`** · `@metric` → **`@scorer`** · data columns request/response/expected_response → **inputs/outputs/expectations** (retrieved context read from the **trace**) · `judges.correctness()` etc. → `Correctness()` scorer classes / `judges.is_correct()` callables.

### Card 129
**FRONT:** Why does Databricks recommend `expected_facts` over `expected_response` for Correctness?
**BACK:** A minimal fact list is easier for SMEs to curate and judge against than one canonical full answer — multiple phrasings can all be correct.

### Card 130
**FRONT:** Custom scorer — decorator, signature, return types?
**BACK:** `@scorer` from `mlflow.genai.scorers`; optional named args `inputs, outputs, expectations, trace`; return `bool` / `int` / `float` / `str` / `Feedback(value, rationale)` / `list[Feedback]`. Class-based `Scorer` subclasses exist BUT are **not supported for production monitoring** — the `@scorer` function form (defined in a Databricks notebook) works in both eval and monitoring.

### Card 131
**FRONT:** Judge model override syntax?
**BACK:** `Correctness(model="databricks:/databricks-gpt-5-mini")` — any judge's backing LLM can be swapped (cost/quality lever for judging).

### Card 132
**FRONT:** Eval datasets in MLflow 3 — creation + constraints?
**BACK:** `mlflow.genai.datasets.create_dataset(uc_table_name="cat.sch.tbl")` → **UC table** (versioned, governed); `merge_records()` from dicts/DataFrames/**traces** (`mlflow.search_traces` → curate real failures). Limits: **2,000 rows** per dataset, **20 expectations** per record, needs CREATE TABLE on the schema.

### Card 133
**FRONT:** Production monitoring (Beta) — the two-step scorer pattern?
**BACK:** `judge = Safety().register(name=...)` then `judge.start(sampling_config=ScorerSamplingConfig(sample_rate=0.7, filter_string=...))`. Runs against an MLflow experiment; results attach as **Feedback assessments on traces** (~15–20 min); max **20 scorers per experiment**.

### Card 134
**FRONT:** Cost lever for LLM-judge monitoring in production?
**BACK:** **`sample_rate`** — 1.0 for critical/cheap checks (Safety), 0.05–0.2 for expensive LLM judges; plus `filter_string` to target traffic slices. Same scorers as dev eval → consistent quality bar across lifecycle.

### Card 135 ★
**FRONT:** Four SMEs give wildly different ratings on identical responses. Fix?
**BACK:** **Define clear rubrics and calibrate the SMEs** on shared examples, THEN feed aligned judgments into evaluation. Never: average the scores (launders noise), keep only unanimous cases (biases toward easy examples), or crown an LLM judge as truth (uncalibrated — no ground truth to validate it). Disagreement = broken measurement instrument, not bad raters. (Official Q10, answer B.)

### Card 136
**FRONT:** After SME calibration succeeds but SME time is the bottleneck — NOW what?
**BACK:** An **LLM judge aligned to the calibrated human labels** scales the scoring; humans audit samples. The order matters: calibrate humans first, then align the judge.

### Card 137
**FRONT:** Assessments on traces — the two types?
**BACK:** **Feedback** — judgment of the actual output ("was this good?"), from users/SMEs/judges. **Expectation** — ground truth ("what SHOULD it be") — exportable into eval datasets. Both attach to traces (or spans) via the Review App or `mlflow.log_feedback()`.

### Card 138
**FRONT:** Review App — two modes, and how SME labeling is organized?
**BACK:** Interactive chat ("vibe checks") + **labeling sessions**: an MLflow Run organizing traces for assigned experts with chosen **label schemas** (`create_label_schema` — type `expectation` or `feedback`; categorical/numeric/text widgets), created via `mlflow.genai.labeling.create_labeling_session()` → shareable URL; labels sync back as assessments.

### Card 139
**FRONT:** Trace vs span?
**BACK:** **Trace** = one full request execution end-to-end. **Span** = one step inside it (LLM call, retrieval, tool call) with its own inputs/outputs/latency. Judges like RetrievalRelevance read the retriever spans.

### Card 140
**FRONT:** Production trace storage — two options and the recommendation?
**BACK:** (1) **UC Delta tables (recommended)** — unlimited, **OpenTelemetry format**, SQL-queryable, governed; (2) MLflow experiment — capped ~**100K traces**, limited querying. AI Gateway inference tables can ALSO store traces for deployed agents.

### Card 141 ★
**FRONT:** Inference tables — what, where, and the three operational numbers?
**BACK:** Auto-capture EVERY request/response of a serving endpoint into a **UC Delta table**. Logs land within **~1 hour**; payloads > **1 MiB** excluded; at-least-once (duplicates possible); streaming responses aggregated; logging stops past 500K files/table. Columns: request/response JSON, status_code, execution_time_ms, databricks_request_id, date/timestamp.

### Card 142
**FRONT:** Legacy inference tables vs AI Gateway-enabled — which to pick?
**BACK:** **AI Gateway-enabled** is now recommended (custom models, foundation models, agents; different schema). Legacy = endpoint-config path; pay-per-token FM endpoints aren't covered by legacy. Migration = disable legacy, enable via Gateway.

### Card 143
**FRONT:** Uses of inference tables (the exam triple)?
**BACK:** (1) Monitoring/drift dashboards over real traffic; (2) debugging with status codes + latencies + payloads; (3) building eval/retraining corpora by joining responses with ground-truth labels. It's the "log everything my endpoint does with no code" answer.

### Card 144 ★
**FRONT:** AI Gateway feature set (the six)?
**BACK:** **Usage tracking** (system tables) · **inference tables** (payload logging) · **guardrails** (safety + PII None/Block/Mask) · **rate limiting** (QPM/TPM) · **fallbacks** (external models only) · **traffic splitting** (external models). One config surface on the endpoint, no app code.

### Card 145 ★
**FRONT:** Gateway rate limits — units, scopes, maxima, conflict rule?
**BACK:** Units **QPM or TPM** (TPM not for custom models/agents). Scopes: endpoint-global, per-user default, specific user, **service principal**, **user group**. Max **20 limits** per endpoint, ≤**5 group** limits. Both QPM and TPM set → the **more restrictive** wins.

### Card 146 ★
**FRONT:** Gateway fallbacks — scope and trigger?
**BACK:** **External model endpoints ONLY**; up to **2 fallbacks**; trigger on **429 or 5xx**; request falls to the next served entity in order; a 0%-traffic entity can be fallback-only. Traffic splitting = percentage routing across served entities (A/B, canary).

### Card 147
**FRONT:** Cost-control levers list (rank the big five)?
**BACK:** (1) Right-size the model (smallest that passes eval); (2) pay-per-token vs provisioned throughput matched to load profile; (3) batch via `ai_query`/AI Functions serverless (no idle compute); (4) Gateway **rate limits** as hard caps + budgets/`system.billing.usage` for attribution; (5) judge `sample_rate` + prompt/context trimming. NOTE: no built-in response cache exists — "enable the prompt cache" is a fake option.

### Card 148
**FRONT:** "Small model scored 0.78, large scored 0.81, large costs 8×" — the metrics-driven size rule?
**BACK:** Take the small model unless the scenario explicitly gates on the quality delta. Metrics exist to justify the SMALLEST adequate architecture; a marginal gain never justifies an 8× cost multiple unless quality is stated as paramount.

### Card 149
**FRONT:** Key metrics per deployment scenario — match metric families to concerns?
**BACK:** Quality → judge pass rates (groundedness/relevance/correctness). Latency → p50/p95 endpoint latency, execution_time_ms. Cost → token counts (endpoint_usage), DBUs. Reliability → status codes, fallback counts. Safety → Safety judge rate, guardrail block counts. Pick the metric that matches the scenario's stated risk.

### Card 150
**FRONT:** Where does SME feedback physically flow, end to end?
**BACK:** Review App labeling session → **assessments on traces** → expectation labels exported to a **UC eval dataset** → `mlflow.genai.evaluate()` regression gate → (optionally) judge alignment. Feedback that never becomes dataset rows is wasted.

---

## Meta-deck — Exam language & tactics

### Card 151 ★
**FRONT:** Every official sample hides ONE decisive constraint mid-scenario. What's the reading protocol?
**BACK:** Find the buried constraint FIRST ("latency is their most critical metric", "least lines of code", "minimize maintenance", "no long-lived tokens") — it eliminates 2–3 options instantly. Distractors are real techniques mismatched to that constraint.

### Card 152
**FRONT:** "Least operational overhead / least maintenance" decodes to…?
**BACK:** The **managed Databricks capability**: managed MCP over custom, Agent Bricks over custom code, Delta Sync over Direct Access, managed embeddings over self-managed, serverless `ai_query` over provisioned pipelines, Gateway config over app code.

### Card 153
**FRONT:** "Least amount of code / minimal code" decodes to…?
**BACK:** The built-in/one-parameter path: pytesseract for OCR (one call), `query_type="HYBRID"` (one param), built-in reranker (one arg), AI Functions in SQL, Agent Bricks UI. Never a hand-rolled framework.

### Card 154
**FRONT:** "Lowest latency" decodes to…?
**BACK:** Standard endpoint (not storage-optimized) · hybrid/reranker OFF · smallest adequate model · provisioned throughput or route optimization for serving · accuracy only via upfront-cost levers (fine-tuned embeddings).

### Card 155
**FRONT:** "Most cost-effective" decodes to…?
**BACK:** Smallest adequate model · pay-per-token for sporadic, provisioned for steady-high · storage-optimized for huge low-QPS indexes · triggered sync · batch via serverless ai_query · consolidate indexes per endpoint · sample_rate down on judges.

### Card 156
**FRONT:** "Frequently updated data" vs "updated nightly" decode to…?
**BACK:** Frequently/near-real-time → **continuous sync** ⇒ standard endpoint. Nightly/weekly → **triggered sync** (fine on storage-optimized). And volatile facts NEVER go into fine-tuning.

### Card 157
**FRONT:** "High QPS" decodes to…?
**BACK:** Standard vector search endpoint (storage-optimized doesn't support high-QPS) · provisioned throughput serving · route optimization (custom endpoints). Pay-per-token shared tier (~2 QPS) is a wrong answer at high QPS.

### Card 158
**FRONT:** "Ground truth unavailable" decodes to…?
**BACK:** Use the no-ground-truth judges (RelevanceToQuery, RetrievalRelevance, RetrievalGroundedness, Safety, Guidelines) — and eliminate any option running Correctness/RetrievalSufficiency.

### Card 159
**FRONT:** "User permissions must be preserved / respect per-user access" decodes to…?
**BACK:** **On-behalf-of-user auth** (AuthPolicy + ModelServingUserCredentials for agents; x-forwarded-access-token + scopes for Apps; OBO on managed MCP/Genie). App/SP identity alone over-exposes.

### Card 160
**FRONT:** "Without exposing long-lived tokens / credentials in the client" decodes to…?
**BACK:** Backend-mediated calls with OAuth: app SP (auto-injected client id/secret), OBO forwarded tokens, `resources` passthrough. Any option with a PAT, browser-held key, or hardcoded secret is the planted trap — eliminate on sight.

### Card 161
**FRONT:** "Rollback required / version history / promote across environments" decodes to…?
**BACK:** Immutable **versions + mutable aliases** — Prompt Registry for prompts, UC registry for models. "Overwrite" anywhere in an option = no rollback = wrong.

### Card 162
**FRONT:** "Batch workload / entire table / nightly scoring" decodes to…?
**BACK:** **`ai_query` / AI Functions in SQL**, whole table in one query, serverless; `failOnError=false` for resilience. Not a real-time endpoint loop, not manual mini-batching.

### Card 163
**FRONT:** "Quality more important than latency" vs "latency more important than quality" decode to…?
**BACK:** Quality-first: larger model, hybrid + reranking ON, richer context — spend query-time budget. Latency-first: smallest adequate model, rerank/hybrid OFF, standard endpoint, upfront-cost accuracy levers only.

### Card 164
**FRONT:** Multi-select questions ("choose TWO") — the independence check?
**BACK:** Correct pairs are **two independent levers on the SAME goal** (chunk size ↑ AND overlap ↓; managed MCP AND external-with-secret). Wrong pairs: one lever restated twice, or a lever aimed at a different axis (embedding dimension for a count problem).

### Card 165
**FRONT:** "Production ready" decodes to…?
**BACK:** UC-registered (versioned, permissioned), signature + deps + input example logged, resources declared, provisioned throughput / SP OAuth, Gateway (guardrails, rate limits, inference tables), monitoring + eval gate in CI. NOT: notebook-served, PATs, hardcoded prompts.

### Card 166
**FRONT:** "SMEs disagree" / "ratings inconsistent" decodes to…?
**BACK:** Rubric + calibration FIRST. The three planted traps: average the scores, drop non-unanimous cases, replace humans with an unaligned LLM judge.

### Card 167
**FRONT:** "Answers must cite sources" decodes to…?
**BACK:** **Knowledge Assistant** (citations built-in) or RAG chain returning source metadata from retrieval — never a bare LLM, never fine-tuning.

### Card 168
**FRONT:** "Natural-language questions over structured/tabular data" decodes to…?
**BACK:** **Genie space** (text-to-SQL over curated tables) — not RAG over CSV dumps, not fine-tuning on table rows.

### Card 169
**FRONT:** "Exact part numbers / error codes / SKUs missed by search" decodes to…?
**BACK:** **Hybrid search** (BM25 catches exact tokens) — before fine-tuning anything, if latency headroom exists.

### Card 170
**FRONT:** "Track token usage per team / chargeback" decodes to…?
**BACK:** Gateway **usage tracking** → `system.serving.endpoint_usage` (+ `usage_context` for attribution) and `system.billing.usage` with custom tags. Not inference tables (payloads, not billing rollups).

### Card 171
**FRONT:** "Which requests were made and what did the model answer last Tuesday?" decodes to…?
**BACK:** **Inference tables** (payload log in UC Delta) — that's the request/response audit answer; usage tables hold token counts, not payloads.

### Card 172
**FRONT:** Guessing policy + time budget for the real exam?
**BACK:** No penalty for wrong answers — **never leave a blank**. 45 questions / 90 min = 2 min/question; flag anything > 2.5 min and return; first pass ~60–70 min, second pass for flags, final sweep to ensure every question has an answer.
