# Domain 1 Concepts — Design Applications

Each major topic follows: CONCEPT → INTUITION → REAL SYSTEM EXAMPLE → DATABRICKS
IMPLEMENTATION → TRADE-OFF → EXAM SCENARIO → WHY OTHER ANSWERS ARE WRONG.

Audience: working engineer. We skip "what is a prompt" and go straight to the
engineering decisions the exam tests.

---

## §1. Format-eliciting prompt design [MUST KNOW]

### CONCEPT
A format-eliciting prompt constrains not just *what* the model says but the *shape* it
says it in — JSON with a fixed schema, a single label from an enum, a one-sentence
answer, markdown with required headings. The design levers, in increasing strength:

1. **Explicit format instruction** — "Respond ONLY with valid JSON matching this schema…"
2. **Output schema in the prompt** — show the exact keys/types; state "no additional keys,
   no prose, no markdown fences."
3. **Few-shot exemplars** — 1–3 input→output pairs *in the exact target format*. The
   strongest purely-prompt lever: models imitate demonstrated shape far more reliably
   than described shape.
4. **Enum constraint** — "Answer with exactly one of: `refund`, `billing`, `technical`,
   `other`." Closed sets beat open instructions.
5. **Prefill / response priming** — start the assistant turn with `{"category":` so the
   model completes rather than composes.
6. **Structured output enforcement** — move the constraint out of the prompt entirely
   into the serving layer (response_format / JSON schema enforcement, or on Databricks
   the `ai_query(..., responseFormat => ...)` / AI Functions structured-output path).
   Prompting *elicits*; enforcement *guarantees*.

### INTUITION
The model is a next-token engine; format compliance is just a distribution you can
sharpen. Instructions shift the distribution a little, examples shift it a lot, and
constrained decoding clamps it. So the design question is always: "how expensive is a
malformed output downstream?" Cosmetic → instruction is fine. Parsed by code → examples
plus schema. Feeding an automated pipeline → enforce, don't ask.

### REAL SYSTEM EXAMPLE
A regulated bank's complaint-intake pipeline: every inbound email must become
`{product, issue_type, severity, regulated_flag}` and land in a Delta table consumed by
a case-routing job. A "usually JSON" prompt with 2% prose leakage means 2% of complaints
silently fail parsing — an audit finding. The team ships a schema-in-prompt + two
exemplars + structured-output enforcement, and treats any parse failure as a hard error,
not a retry-with-apology.

### DATABRICKS IMPLEMENTATION
- Prompt text itself is versioned in the **MLflow Prompt Registry** (versions + aliases —
  see Domain 4), so a format change is a prompt promotion, not a redeploy.
- For SQL-native pipelines, **AI Functions** are pre-formatted task prompts:
  `ai_classify` (enum out), `ai_extract` (schema out), `ai_summarize` — the format
  elicitation is productized. https://docs.databricks.com/aws/en/large-language-models/ai-functions
- At document scale, **Agent Bricks Information Extraction** wraps `ai_extract` with a
  UI-defined JSON schema (string/int/float/boolean/enum/objects/arrays) and outputs one
  structured row per document. https://docs.databricks.com/aws/en/agents/agent-bricks/info-extraction
- In agent code, tool schemas themselves are format elicitation: a well-typed tool
  signature forces the model to emit arguments in shape.

### TRADE-OFF
- Instructions: free, portable, weakest. Few-shot: strong, but spends context tokens on
  every call and can silently anchor content (the model copies exemplar *values*, not
  just shape). Enforcement: guaranteed shape, but guarantees only syntax — a perfectly
  valid JSON object can still contain hallucinated values. Format guarantees are not
  correctness guarantees.
- Over-constrained prompts degrade reasoning: forcing terse JSON on a task that needs
  chain-of-thought hurts accuracy; the fix is "reason first, then emit the object" or a
  two-step chain (reason → format).

### EXAM SCENARIO
"A developer needs an LLM to return responses that downstream code parses as JSON.
Occasionally the model wraps output in explanatory sentences. What is the MOST reliable
prompt change?" → Add explicit schema + few-shot examples of bare JSON and instruct
"output only the JSON object" (or, if offered, use structured-output enforcement — the
strongest option always wins when reliability is the stated requirement).

### WHY OTHER ANSWERS ARE WRONG
- "Raise temperature" — increases variance; format compliance needs *less* entropy, not more.
- "Ask the model to apologize and retry on failure" — treats a design defect as a runtime
  loop; adds latency and doesn't converge.
- "Fine-tune the model on JSON outputs" — real technique, wrong cost tier: fine-tuning is
  for when prompting is exhausted, and the scenario hasn't exhausted it. (Classic
  distractor: heaviest tool offered first.)
- "Parse with a more lenient regex" — moves the defect downstream; the objective tests
  *prompt* design.

---

## §2. Selecting model tasks for a business requirement [MUST KNOW]

### CONCEPT
Seven task categories the exam names, keyed by their I/O signature:

| Task | Input → Output | Trigger words in scenarios |
|---|---|---|
| **Summarization** | long text → short faithful text | "condense", "gist", "brief", "one sentence", "executive summary" |
| **Classification** | text → one label from a FIXED set | "route", "categorize", "triage", "flag", "which of N queues" |
| **Extraction** (NER / info extraction) | text → structured fields | "pull out", "populate a table", "fields", "into JSON/columns" |
| **Question Answering** | question (+ context) → answer | "answer questions about/from", "ask their documents" |
| **Generation** | instruction/spec → new free text | "draft", "compose", "write", "create content" |
| **Embedding** | text → dense vector | "semantic similarity", "search", "retrieve", "cluster", "dedupe" |
| **Reranking** | query + candidate list → reordered list | "improve ordering of retrieved results", "precision of top results" |

**Rule: pick the MOST SPECIFIC category that matches the I/O signature.** "Text
generation" is the umbrella; if a precise category fits, the umbrella is the distractor
(official sample Q5: memo → one-sentence gist = Summarization, not text2text generation).

### INTUITION
Business language hides the I/O signature; your job is to strip the verbs and look at
the shapes. "Help agents deal with long tickets faster" → long text in, short text out →
summarization. "Make sure legal sees contracts with indemnity clauses" → text in,
boolean/label out → classification (or extraction if they want the clause text itself).
Two shapes look alike and are deliberately confused by distractors:
- Classification vs extraction: classification returns a label *from a set you defined*;
  extraction returns *content from the document*.
- QA vs summarization: QA is query-driven (answer this question), summarization is
  document-driven (compress all of it).
- Embedding vs reranking: embedding is the *representation* used for fast candidate
  retrieval; reranking is a *second-stage scorer* over an already-retrieved candidate
  list. Embeddings scale to millions of docs; rerankers only ever see the top-k.

### REAL SYSTEM EXAMPLE
An engineering org's support stack uses five of the seven in one pipeline: inbound
tickets are **classified** into product queues; long threads are **summarized** for the
on-call; the summary and ticket are **embedded** into a Vector Search index; an internal
assistant does **QA** over that index; and a **reranker** reorders the top-50 retrieved
chunks before the QA model sees the top-5. Extraction runs nightly to pull
`{customer, component, error_code}` into a Delta table for trend dashboards.

### DATABRICKS IMPLEMENTATION
- SQL-scale batch: `ai_classify`, `ai_extract`, `ai_summarize`, `ai_query` (any model,
  any prompt) over Delta tables. https://docs.databricks.com/aws/en/large-language-models/ai-functions
- Extraction at document volume with a managed UI: **Agent Bricks Information
  Extraction** (built on `ai_extract`). QA over documents: **Agent Bricks Knowledge
  Assistant**. Text specialization (summarization/classification/transformation/
  generation tuned to your domain): **Agent Bricks Custom LLM**.
  https://docs.databricks.com/aws/en/generative-ai/agent-bricks/
- Embedding models are served on **Foundation Model APIs** (`databricks-gte-large-en`,
  `databricks-bge-large-en`); reranking is first-class in Vector Search
  (`databricks_reranker`, plus hybrid `query_type="HYBRID"`) — details in Domains 2/4.

### TRADE-OFF
Per-category cost profile matters in scenarios: classification/extraction want small,
cheap, *consistent* models (low temperature, high volume); generation wants larger
models; reranking adds per-query latency (see official Q6 — never turn it on when
latency is the critical metric); embeddings are paid at *indexing* time plus a small
query-time cost, making them cheap at inference relative to their retrieval value.

### EXAM SCENARIO
"A compliance team must identify which of 12 policy categories each incoming document
violates, if any." → Classification (fixed label set, one label out). If the question
instead said "record WHICH SENTENCES violate policy," it becomes extraction.

### WHY OTHER ANSWERS ARE WRONG
- "Generation" — no new content is being authored; umbrella-category trap.
- "Summarization" — output is a label, not compressed text.
- "QA" — no user question exists; the pipeline is document-driven.
- "Embedding" — embeddings alone never produce labels; they'd need a classifier on top,
  which is more moving parts than the requirement demands.

---

## §3. Selecting chain components for desired input and output [MUST KNOW]

### CONCEPT
A **chain** is a fixed, developer-authored DAG of components; the LLM fills in steps but
never chooses the path (that's what distinguishes a chain from an agent). Component
vocabulary the exam expects:

- **Prompt template** — parameterized prompt; merges user input + retrieved context.
- **LLM / chat model** — the generation step.
- **Retriever** — query → relevant documents (wraps a vector index).
- **Embedding model** — text → vector (used by the retriever and by indexing).
- **Output parser** — raw model text → typed structure (JSON, enum, list).
- **Document loader / text splitter** — ingestion-side components (Domain 2 owns the
  strategy, Domain 1 owns knowing they exist and where they sit).
- **Memory / state** — prior turns injected into the prompt (persistent state → Lakebase,
  Domain 4).
- **Router** — a classification step that dispatches to one of several sub-chains. A
  router inside a chain is still deterministic wiring: the *set of routes* is fixed at
  design time.

**Chain design = work backwards from the output.** Required output type → output parser →
what the prompt must elicit → what context the prompt needs → retriever/lookup/memory →
what the input must contain.

### INTUITION
Think of a chain as typed plumbing. Every exam question about "which components, in what
order" is a type-checking exercise: user question (str) → [retriever needs a query] →
docs (list) → [prompt template needs question + docs] → prompt (str) → [LLM] → text →
[parser] → your output type. If a component's input type isn't produced by the previous
component, the order is wrong — that's how you eliminate options fast.

### REAL SYSTEM EXAMPLE
An internal API-docs assistant returns `{answer, cited_urls[]}`. Chain: user question →
query-rewrite prompt (strips greeting, expands acronyms from a glossary) → retriever
over the docs index → prompt template merging question + top-5 chunks + "cite URLs from
context only" → LLM → JSON output parser → response. When product managers asked for
"also search Jira," that became a *second retriever + a router*, not an agent — the
routes were enumerable, so deterministic wiring stayed the right call.

### DATABRICKS IMPLEMENTATION
- `databricks-langchain` provides the Databricks-native components: `ChatDatabricks`
  (FMAPI/serving-endpoint LLM), `DatabricksEmbeddings`, `DatabricksVectorSearch` (as
  retriever), `GenieAgent`, `UCFunctionToolkit`. (Domain 3 covers usage; Domain 1 tests
  selection.)
- Chains are logged as MLflow models (pyfunc / models-from-code), registered in UC, and
  served — the chain is *one* model artifact with declared resources.
- The retriever's index is **Mosaic AI Vector Search**; the embedding model must match
  the one used at indexing time — a classic component-selection trap: query-time and
  index-time embedding models are ONE choice, not two.

### TRADE-OFF
Chain vs agent: a chain's fixed path is cheaper, faster, deterministic, auditable, easy
to evaluate — but it cannot handle requests outside its wiring. Add a component for
every new need and complexity grows linearly and visibly. An agent collapses that wiring
into tool-choice at runtime — flexible, but non-deterministic, slower (multiple LLM
round-trips), and harder to evaluate. The exam rewards the *cheapest architecture that
satisfies the stated I/O*: if the steps are known and fixed, chain beats agent.

### EXAM SCENARIO
"Users submit a free-text question; the app must respond with an answer grounded in the
company wiki, as JSON with `answer` and `sources`. Which component order?" →
retriever → prompt template (question + retrieved context) → LLM → output parser.

### WHY OTHER ANSWERS ARE WRONG
- Orders placing the LLM before the retriever — the generation step must *receive*
  context; retrieval-after-generation grounds nothing (the answer is already written).
- Orders with the output parser before the LLM — parsers consume model output; type
  error.
- "Add an agent with a search tool" — satisfies the I/O but buys nondeterminism and
  latency for a fixed, known path; wrong when a fixed chain suffices.
- "Embed the entire wiki into the prompt" — context-window abuse; cost and relevance
  both fail at corpus scale.

---

## §4. Translating business goals into pipeline inputs and outputs [MUST KNOW]

### CONCEPT
Before choosing any architecture, write the pipeline contract:
1. **Input**: what arrives, in what type, from whom/where (user free text? a document
  stream? an `account_id`?).
2. **Output**: what must exist afterward, in what type, consumed by whom (a chat answer?
  a Delta table row? a routed ticket?).
3. **Constraints**: latency, cost, volume, accuracy, governance — one of these is the
  buried decisive constraint in every exam question.

The I/O contract *determines* the architecture; the architecture never determines the
contract. Interactive human consumer → chat/QA shape. Machine consumer → structured
output, batch shape. Per-entity keyed facts in the output → a structured lookup must be
an input source (official Q2).

### INTUITION
Most wrong architectures come from skipping this step and pattern-matching on the domain
("documents → RAG!"). Force yourself to name the output type first. If the output is
"one row per document with these five fields," you've specified batch extraction — no
chat, no retrieval, no agent. If the output is "an answer to an arbitrary employee
question," you've specified QA over knowledge — now retrieval earns its place.

### REAL SYSTEM EXAMPLE
Business goal: "Reduce time our underwriters spend reading commercial-lease contracts."
Interviewing the consumer reveals the real output: a *table* — `{parties, term,
renewal_option, indemnity_flag, rent_schedule}` per contract — feeding an existing
underwriting dashboard. Input: PDFs landing in a UC volume daily. That contract
specifies Agent Bricks Information Extraction (batch, schema out), and rules out the
chatbot the team originally assumed they wanted. The second goal — "let underwriters ask
follow-up questions about any clause" — is a *separate* pipeline (QA → Knowledge
Assistant) with its own contract. One business goal often decomposes into two pipelines
with different shapes; the exam loves making you notice that.

### DATABRICKS IMPLEMENTATION
Contract-first mapping to product surfaces:
- Free-text Q&A over docs → Knowledge Assistant / RAG chain → serving endpoint.
- Docs → structured table → Information Extraction / `ai_extract` → Delta table.
- Existing table → per-row LLM output → `ai_query()` batch inference (Domain 4).
- NL question → SQL answer over governed tables → Genie space (+ Conversation API when
  embedded in an app/agent). https://docs.databricks.com/aws/en/genie/conversation-api
- Mixed structured + unstructured answers → multi-agent (supervisor + Genie + KA), §6.

### TRADE-OFF
Tight contracts (enum outputs, fixed schemas) are testable and cheap to evaluate but
brittle to requirement drift; loose contracts (free text) absorb drift but resist
evaluation and invite scope creep. Exam heuristic: when a scenario emphasizes
*measurability, audit, or downstream automation*, prefer the architecture with the
tighter output contract.

### EXAM SCENARIO
"An insurer wants to speed claims triage. Adjusters currently read each claim narrative
and assign one of five handling tracks; management wants consistency and an audit
trail." → Input: claim narrative (text). Output: one of five tracks (enum label) + the
audit trail requirement ⇒ classification pipeline writing to a governed Delta table —
not a chatbot, not RAG.

### WHY OTHER ANSWERS ARE WRONG
- "RAG assistant adjusters can chat with" — output shape mismatch: the goal needs a
  label per claim, not conversational answers; consistency requirement contradicts
  free-form generation.
- "Fine-tune a model to write triage reports" — generation where the contract says
  enum; also the heavier tool before prompting/classification is exhausted.
- "Dashboard of claim volumes" — no model task at all; ignores the goal.

---

## §5. Defining and ORDERING tools for multi-stage reasoning [MUST KNOW]

### CONCEPT
When one model call can't satisfy the goal, you decompose into **tools** — knowledge
tools (retrievers, SQL/Genie, lookup APIs, web/MCP resources) and action tools
(create ticket, send notification, write a row, call a business API). Two design duties
the exam names explicitly:

1. **Define** each tool: name, description (this is *prompt engineering for the
   router* — the model chooses tools by reading descriptions), typed input schema,
   output shape. Vague descriptions → wrong tool choice; overlapping descriptions →
   thrashing.
2. **Order** them. The canonical ordering logic:
   - **Gather before ground, ground before generate, generate before act.**
     (Identify/lookup → retrieve context → reason/compose → take the action.)
   - **Dependencies dictate order**: a tool whose input is another tool's output comes
     after it (customer_id → get_account → account_tier → get_entitlements).
   - **Cheap/filtering before expensive/broad**: classify or look up first to narrow
     scope before invoking retrieval or a big model.
   - **Irreversible actions LAST**, after all validation — and gated (approval,
     confirmation) when the scenario mentions risk or compliance.

In a chain, order is hardcoded. In an agent, "ordering" means declaring dependencies and
sequencing guidance in tool descriptions/system prompt — the LLM proposes the sequence,
your design makes the correct sequence the natural one.

### INTUITION
Tool ordering is topological sort plus cost-awareness plus blast-radius control. Read
any scenario's tool list and ask three questions: which tool's output feeds another's
input (hard order)? which is cheapest and narrows the problem (do early)? which has side
effects (do last, gated)? Those three questions solve every ordering question on the exam.

### REAL SYSTEM EXAMPLE
A regulated internal IT-ops agent handles "my database access stopped working":
1. `get_user_identity` (who is asking — everything depends on it),
2. `lookup_access_grants` (structured lookup keyed by user — cheap, factual),
3. `search_runbooks` (retrieval — only now do we know *what* to search for),
4. `diagnose` (reasoning over gathered facts),
5. `create_access_request` (the action — last, and requiring human approval because
   granting access is an audited, security-relevant change).
Swapping 2 and 3 wastes retrieval on an unscoped query; putting 5 anywhere earlier
files requests on unverified diagnoses.

### DATABRICKS IMPLEMENTATION
- **UC functions as tools** — SQL/Python functions governed by Unity Catalog; agent
  identity needs `EXECUTE`. Exposed via the managed MCP UC-functions server
  (`/api/2.0/mcp/functions/{catalog}/{schema}`) or `UCFunctionToolkit`.
  https://docs.databricks.com/aws/en/generative-ai/agent-framework/create-custom-tool
- **Retrievers as tools** — Vector Search index via its managed MCP server or
  `DatabricksVectorSearch`.
- **Genie as a tool** — NL-over-structured-data via the managed Genie MCP server or
  `GenieAgent`; the supervisor pattern's standard structured-data arm.
- **MCP servers** — managed (Vector Search, UC functions, Genie) / external (UC HTTP
  connection holds the credential) / custom (Databricks App) — the tool *transport*;
  selection rules in Domain 4. https://docs.databricks.com/aws/en/generative-ai/mcp/
- Built-in code tool: `system.ai.python_exec` (sandboxed).
- Tool-choice quality is observable in **MLflow Tracing** spans (Domain 6 evaluates it —
  ToolCallCorrectness needs ground truth).

### TRADE-OFF
More tools = more capability but a harder routing problem (and in Multi-Agent
Supervisor, a hard cap of 50 subagents/tools). Fewer, well-described, orthogonal tools
beat many overlapping ones. UC-function tools: governed, reusable, audited — but a
serverless round-trip; agent-code tools: faster, flexible per-user auth — but ungoverned
and unshareable (the docs state exactly this trade-off). Action tools multiply risk:
every scenario that includes writes wants validation-before-action and often
human-in-the-loop.

### EXAM SCENARIO
"An agent supporting field technicians must: check the customer's installed product
version, find known issues for that version, and open an RMA if the device is
confirmed faulty. Order the tools." → `get_install_record(customer_id)` →
`search_known_issues(version)` → (reason/confirm fault) → `create_rma(...)` last.
The lookup precedes retrieval because retrieval's query *depends on* the version; the
write is last because it's irreversible.

### WHY OTHER ANSWERS ARE WRONG
- Any order with `create_rma` first/middle — action before validation; irreversible
  side effect on an unconfirmed diagnosis.
- `search_known_issues` before the install lookup — retrieval without its key input;
  the query can't be scoped to a version yet (dependency violation).
- "One mega-tool that does all three" — destroys observability, reuse, and gating;
  multi-stage reasoning is the point of the objective.
- "Let the model call tools in any order it prefers, with no descriptions" — tool
  definition IS the design surface; undefined ordering is the failure the objective
  exists to prevent.

---

## §6. Agent Bricks — the managed capabilities [MUST KNOW]

Docs: https://docs.databricks.com/aws/en/generative-ai/agent-bricks/

### CONCEPT
Agent Bricks is Databricks' **declarative** agent platform: you describe the task and
point at your data; the platform builds, auto-optimizes (including auto-generated LLM
judges and synthetic evals), and hosts the agent as an endpoint. The exam names three
capabilities (plus Custom LLM as the fourth):

| Brick | Task shape | Input | Output |
|---|---|---|---|
| **Knowledge Assistant** (GA) | Q&A over documents (RAG) **with citations** | UC-volume files (txt/pdf/md/ppt(x)/doc(x); >100 MB files skipped, office docs >500 pages excluded), UC tables, or Vector Search indexes built with `databricks-gte-large-en` / `databricks-bge-large-en` / `databricks-qwen3-embedding-0-6b` | Agent endpoint answering questions with citations; improved via SME natural-language **Guidelines** feedback |
| **Multi-Agent Supervisor** (GA) | Orchestrate existing agents/tools: task delegation + result synthesis | Subagents: Genie spaces, Knowledge Assistants, agent/serving endpoints, UC functions, MCP servers, vector indexes, nested supervisors — each with a **description used for routing** | One queryable endpoint fronting the team. Limits: **max 50 subagents**; end users need **explicit permission on EACH subagent** |
| **Information Extraction** | Unlabeled documents → **structured table** (one row per doc) per a defined JSON schema (string/int/float/boolean/enum/objects/arrays); built on `ai_extract` | UC table/volume of text + target schema | Structured Delta table |
| **Custom LLM** (Beta) | Specialize a foundation model for domain **text tasks**: summarization, classification, transformation, content generation; auto prompt-optimization (≥100 inputs), may use fine-tuning | Task description + labeled table / unlabeled table / ≥3 manual examples + guidelines | Endpoint usable via `ai_query`, pipelines, Playground |

Permissions vocabulary worth recognizing: Knowledge Assistant separates **Can Manage**
(configure/quality) from **Can Query** (endpoint only).

### INTUITION
Each Brick is a *productized architecture* from earlier sections: Knowledge Assistant =
the whole RAG pipeline (§3) as a product; Information Extraction = the batch extraction
pipeline (§2/§4) as a product; Multi-Agent Supervisor = the tool-orchestration layer
(§5) as a product; Custom LLM = task-specialization (prompt-opt → fine-tune) as a
product. So Brick selection is just task-shape recognition — the same skill as §2, one
level up.

### REAL SYSTEM EXAMPLE
An enterprise engineering org: HR policy PDFs + engineering handbooks → **Knowledge
Assistant** ("what's our on-call comp policy?" with citations, SMEs correcting via
Guidelines). Supplier contracts → **Information Extraction** into a procurement Delta
table. Sales metrics live in governed tables behind a **Genie space**. One internal
"Ask Corp" entry point → **Multi-Agent Supervisor** routing between the Knowledge
Assistant (unstructured) and Genie (structured), synthesizing when a question needs
both ("did our support costs rise after the policy change in March?").

### DATABRICKS IMPLEMENTATION
Configuration is UI/declarative — no agent code, no chunking decisions, no
retriever tuning (Knowledge Assistant's "Instructed Retriever" is managed). Every Brick
deploys as an endpoint queryable from AI Playground / Python / curl and sits under UC
governance. Auto-generated evaluation ships with the Brick (judges + synthetic evals) —
you improve quality by giving feedback/guidelines, not by editing pipelines.
KA: https://docs.databricks.com/aws/en/generative-ai/agent-bricks/knowledge-assistant
MAS: https://docs.databricks.com/aws/en/agents/agent-bricks/multi-agent-supervisor
IE: https://docs.databricks.com/aws/en/agents/agent-bricks/info-extraction
Custom LLM: https://docs.databricks.com/aws/en/generative-ai/agent-bricks/custom-llm

### TRADE-OFF
You trade **control for speed and managed quality**: no custom orchestration logic, no
external frameworks, no arbitrary code steps, opinionated data-source support. When
requirements fit the named pattern, Bricks win on time-to-production, maintenance, and
built-in eval. When requirements *don't* fit (custom tools, bespoke routing logic,
framework mandates, exotic I/O), forcing them into a Brick is the wrong answer — see §7.

### EXAM SCENARIO
"A legal team has 40,000 vendor contracts in a UC volume and needs
{party, effective_date, termination_clause, liability_cap} in a table for analytics —
with minimal engineering effort." → **Information Extraction** (docs → schema →
structured table; "minimal effort" ⇒ managed Brick).

### WHY OTHER ANSWERS ARE WRONG
- **Knowledge Assistant** — Q&A shape, not batch doc→table; you'd be chatting with
  contracts instead of populating analytics.
- **Custom Agent Framework pipeline** — real capability, but maximal engineering effort
  against a "minimal effort" constraint with a managed Brick that exactly fits.
- **Fine-tuning** (Custom LLM) — extraction schemas don't require weight changes; and
  Custom LLM targets text-task specialization, not doc→table structuring.
- **Genie** — Genie answers NL questions over *already-structured* tables; here the
  structure is the thing being created.

---

## §7. Agent Bricks vs custom Agent Framework code [MUST KNOW]

### CONCEPT
The docs position a spectrum: **AI Playground** (no-code prototyping) → **Agent Bricks**
(declarative, auto-optimized) → **custom Python agents** with Mosaic AI Agent Framework
(LangGraph / LangChain / OpenAI SDK / LlamaIndex, wrapped in MLflow **ResponsesAgent**,
with tracing/eval/deploy integration; "full control and flexibility").
https://developers.databricks.com/docs/agents/overview
https://docs.databricks.com/aws/en/generative-ai/agent-framework/author-agent

**Choose Agent Bricks when** the task matches a named pattern (doc Q&A, doc→table,
text specialization, orchestrating existing endpoints) AND the scenario stresses speed,
low code, low maintenance, or built-in quality tuning.

**Choose custom Agent Framework when** the scenario contains any of:
- custom tools / business-API actions a Brick can't invoke,
- bespoke orchestration/control flow (loops, human-in-the-loop gates, conditional
  branches you must author),
- a mandated external framework (LangGraph etc.) or existing agent code to reuse,
- custom I/O schemas (`custom_inputs`/`custom_outputs`), streaming behavior you control,
- fine-grained auth design (system `resources` vs per-user `AuthPolicy`/OBO).

### INTUITION
Same managed-vs-custom judgment you already apply to Delta Live Tables vs hand-rolled
Spark. The exam signal words map cleanly: "quickly / no code / minimal maintenance /
business team" → Bricks; "full control / custom logic / our LangGraph agent / specific
tool sequence / approval step" → Agent Framework. When both could work, the official
style guide is explicit: *managed capability wins unless a stated requirement rules it
out* (sample-question meta-pattern #5).

### REAL SYSTEM EXAMPLE
A pharma company's regulatory-affairs agent must: retrieve from a validated document
index, call an internal safety-signal API, require a human reviewer's approval before
filing any response letter, and log every intermediate step for auditors. Three of
those four (custom API tool, human gate, bespoke control flow) are outside any Brick's
declarative surface → LangGraph agent wrapped in ResponsesAgent, resources declared at
log time, deployed with `agents.deploy()` (Review App + tracing + inference tables come
along). Meanwhile the same company's "ask the SOP library" bot is a Knowledge Assistant
— no code was ever justified there.

### DATABRICKS IMPLEMENTATION
Custom path (exam-era canonical): author against **ResponsesAgent** (ChatModel is
deprecated; ChatAgent is the previous generation) → `mlflow.pyfunc.log_model`
(models-from-code, `resources=[...]` for auth passthrough) → register to UC →
`databricks.agents.deploy()` → Model Serving endpoint + Review App + tracing +
inference tables. https://docs.databricks.com/aws/en/generative-ai/agent-framework/deploy-agent
Note the hybrid: a custom supervisor can *call* a Knowledge Assistant endpoint as a
subagent, and a Multi-Agent Supervisor can front custom agent endpoints — Bricks and
Framework compose; "vs" is a per-component decision, not per-company.

### TRADE-OFF
Bricks: fastest, auto-eval, auto-optimized, near-zero maintenance — bounded
customization. Framework: unbounded customization — you own the code, the eval harness
wiring, the orchestration bugs, and the upgrade treadmill. Cost asymmetry the exam
probes: choosing custom where a Brick fits burns engineering time (wrong on "minimize
effort" questions); choosing a Brick where requirements exceed it forces workarounds
(wrong on "must call our internal API / must gate on approval" questions).

### EXAM SCENARIO
"A team already has a LangGraph agent that calls three internal REST APIs and needs to
deploy it on Databricks with tracing and evaluation. What should they use?" → Wrap it
in MLflow **ResponsesAgent** (Agent Framework), log/register/deploy — Bricks cannot host
arbitrary LangGraph code; the Framework exists precisely to productionize any-framework
agents.

### WHY OTHER ANSWERS ARE WRONG
- "Rebuild it as a Knowledge Assistant" — KA is doc-QA only; it can't express three REST
  API tools.
- "Multi-Agent Supervisor with the APIs as subagents" — MAS orchestrates *existing
  agents/endpoints/UC assets*, it doesn't wrap arbitrary REST APIs as code tools; and
  the requirement is to deploy existing code, not re-orchestrate.
- "AI Playground" — prototyping surface, not a deployment path.
- "ChatModel interface" — deprecated; the current authoring interface is ResponsesAgent.

---

## §8. The 7-way decision boundary — summary [MUST KNOW]

Full treatment with USE WHEN / AVOID WHEN tables in `decision_guide.md`. The ladder,
cheapest first — climb only when the current rung provably fails a requirement:

1. **Prompt-only** — one model call satisfies the I/O; knowledge is in the model or in
   the prompt.
2. **Chain** — multiple *fixed* steps (rewrite → generate → parse); path known at design
   time.
3. **RAG (chain + retrieval)** — answers must be grounded in a changing/large private
   corpus; knowledge is unstructured documents.
4. **Tool-using agent** — the needed *sequence of steps varies per request*; model picks
   tools (lookups, retrieval, actions) at runtime.
5. **Agent Brick** — the task matches a named managed pattern; speed/low-maintenance is
   valued. (Orthogonal check applied at every rung: "does a Brick already do this?")
6. **Custom Agent Framework** — agent-shaped, but with custom tools/orchestration/
   frameworks/auth that exceed Bricks' declarative surface.
7. **Multi-agent** — genuinely distinct specializations (e.g., structured Genie +
   unstructured KA + action agents) behind one entry point; a supervisor delegates and
   synthesizes.

Guardrail memory hooks: keyed per-entity facts → structured lookup, never RAG (official
Q2). Volatile facts → never fine-tuning. Fixed known path → never an agent. Single
domain → never multi-agent.
