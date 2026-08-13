# Domain 1 Decision Guide — Architecture Selection

The tables here are the answers to ~6 exam questions. Read the scenario, find the buried
constraint, land on a row. Every row: USE WHEN / AVOID WHEN / KEY TRADE-OFF / EXAM CLUE.

---

## 1. The 7-way decision boundary [MUST KNOW]

Climb the ladder only when the current rung provably fails a stated requirement.

### Rung 1 — Prompt-only (single model call)
- **USE WHEN:** one input → one output; knowledge is general or fully suppliable in the
  prompt; format achievable with instructions/few-shot.
- **AVOID WHEN:** answers need private/changing knowledge; multiple dependent steps;
  actions/side effects.
- **KEY TRADE-OFF:** cheapest, fastest, most deterministic to operate — zero grounding,
  zero freshness.
- **EXAM CLUE:** "rewrite / summarize / classify this text", no mention of company data
  or systems.

### Rung 2 — Chain (fixed multi-step, no retrieval)
- **USE WHEN:** the steps are known at design time and identical for every request
  (rewrite → generate → parse; classify → route to sub-prompt); typed output needs a
  parser stage.
- **AVOID WHEN:** the path varies per request (that's an agent); knowledge grounding is
  needed (add retrieval → rung 3).
- **KEY TRADE-OFF:** deterministic, auditable, easy to evaluate — inflexible; every new
  capability is a wiring change.
- **EXAM CLUE:** "the same three steps for every request", "then parse the output",
  "route to one of N sub-prompts" (an enumerable router is still a chain).

### Rung 3 — RAG (chain + retriever)
- **USE WHEN:** answers must be grounded in a large/changing *unstructured* private
  corpus; citations/freshness matter; corpus exceeds any context window.
- **AVOID WHEN:** the missing answer is a *specific value keyed by an ID* (→ structured
  lookup/tool — official Q2); the knowledge is small and static (→ put it in the
  prompt); the data is tabular (→ Genie).
- **KEY TRADE-OFF:** fresh, grounded, citable, updatable by re-indexing — adds retrieval
  infra, chunking decisions, and retrieval-quality failure modes.
- **EXAM CLUE:** "answer questions about our documentation/policies/manuals",
  "knowledge base changes weekly", "must cite sources".

### Rung 4 — Tool-using agent (single agent, dynamic path)
- **USE WHEN:** the required sequence of lookups/retrievals/actions *differs per
  request* and can't be enumerated; the app must both gather knowledge AND act.
- **AVOID WHEN:** the path is fixed (rung 2/3 cheaper, more deterministic); a managed
  Brick covers the pattern (rung 5).
- **KEY TRADE-OFF:** flexible, handles the long tail — non-deterministic, multi-call
  latency, needs tracing/eval investment, action tools add risk requiring gates.
- **EXAM CLUE:** "depending on the request, it may need to…", "check X, then if
  necessary Y", "look up the order AND file a replacement".

### Rung 5 — Agent Brick (managed declarative capability)
- **USE WHEN:** task matches a named pattern — doc Q&A w/ citations (Knowledge
  Assistant), docs → structured table (Information Extraction), domain text
  specialization (Custom LLM), orchestrating existing endpoints (Multi-Agent
  Supervisor) — and the scenario values speed / no code / low maintenance / built-in
  quality tuning.
- **AVOID WHEN:** custom tools, bespoke control flow, mandated frameworks, exotic I/O,
  human-approval gates — anything outside the declarative surface.
- **KEY TRADE-OFF:** fastest to production, auto-optimized, auto-evaluated — bounded
  customization; supported source types/embeddings only.
- **EXAM CLUE:** "least engineering effort", "no code", "business team", "minimal
  maintenance", "improve quality from SME feedback".

### Rung 6 — Custom Agent Framework (ResponsesAgent code)
- **USE WHEN:** agent-shaped requirements exceed Bricks: custom/business-API tools,
  authored control flow (loops, branches, human-in-the-loop), existing
  LangGraph/LangChain/OpenAI-SDK code, custom I/O, fine-grained auth
  (resources / AuthPolicy / OBO).
- **AVOID WHEN:** a Brick fits and nothing rules it out — "custom because we can" loses
  on every "minimize effort" question.
- **KEY TRADE-OFF:** full control + full MLflow integration (tracing, eval, Review App,
  `agents.deploy`) — you own the code, tests, eval wiring, and maintenance.
- **EXAM CLUE:** "already built with LangGraph", "must call our internal REST API",
  "requires an approval step", "full control".

### Rung 7 — Multi-agent (supervisor + specialists)
- **USE WHEN:** genuinely distinct specializations behind one entry point — typically
  structured (Genie) + unstructured (Knowledge Assistant) + action agents — with
  delegation and answer synthesis; the assets already exist as endpoints/spaces.
- **AVOID WHEN:** one domain/agent suffices (supervisor overhead for nothing); >50
  subagents (MAS cap); latency-critical single-task flows.
- **KEY TRADE-OFF:** composition and reuse of governed assets — extra routing hop, an
  eval problem per agent plus one for routing, per-subagent user permissions.
- **EXAM CLUE:** "questions span sales metrics AND policy documents", "one front door
  to several existing assistants", "delegates to the right specialist".

**Cross-cutting eliminators (memorize):**
- Keyed per-entity fact needed → structured lookup/table tool. RAG never fixes it (Q2).
- Volatile facts → never fine-tuning (weights are for style/format/domain language).
- Fixed path → never an agent. Single domain → never multi-agent.
- Managed capability satisfies all constraints → managed wins (sample meta-pattern #5).

---

## 2. Model-task selector [MUST KNOW]

| Requirement phrase | Task | NOT this (common distractor) |
|---|---|---|
| "condense / gist / brief / executive summary" | Summarization | Generation (umbrella-trap), extraction |
| "route / triage / categorize into N known buckets" | Classification | Generation; extraction (returns content, not your label) |
| "pull fields into a table / JSON" | Extraction | Summarization; classification (label ≠ field values) |
| "answer questions about/from X" | QA (usually + retrieval) | Summarization (no question present? then maybe) |
| "draft / compose / write new content" | Generation | — (only correct when nothing more specific fits) |
| "semantic search / similarity / clustering / dedupe" | Embedding | Generation; classification |
| "improve ordering/precision of retrieved results" | Reranking | Embedding (that's stage 1, not the reorder step) |

Rule: **most specific matching category wins** (official Q5). Embedding = fast
first-stage representation over millions; reranking = expensive second stage over the
retrieved top-k only.

---

## 3. Agent Bricks selector [MUST KNOW]

| Scenario shape | Brick | Input | Output | Eliminator |
|---|---|---|---|---|
| Employees ask questions over document sets; citations; SME feedback loop | **Knowledge Assistant** (GA) | UC volume files / UC tables / VS indexes (gte-large, bge-large, qwen3-0.6b embeddings; >100 MB files skipped, office docs >500 pages excluded) | Q&A endpoint with citations; Guidelines feedback | Data is tabular → Genie. Output is a table → IE |
| Many unlabeled docs → one structured row each | **Information Extraction** | UC table/volume + JSON schema (string/int/float/bool/enum/object/array) | Structured Delta table (built on `ai_extract`) | Interactive Q&A wanted → KA |
| Specialize model for domain summarization / classification / transformation / generation | **Custom LLM** (Beta) | Task description + labeled/unlabeled table or ≥3 examples (≥100 inputs for auto-optimization) | Endpoint (usable via `ai_query`) | New knowledge injection wanted → RAG/KA, not weights |
| One front door over existing agents/spaces/endpoints/tools | **Multi-Agent Supervisor** (GA) | Subagents + routing descriptions (Genie spaces, KAs, endpoints, UC functions, MCP servers, nested supervisors) | Single queryable endpoint; delegation + synthesis | ≤50 subagents; users need permission on EACH subagent; single domain → skip the supervisor |

Docs: https://docs.databricks.com/aws/en/generative-ai/agent-bricks/

---

## 4. Agent Bricks vs custom Agent Framework [MUST KNOW]

| Signal in scenario | Verdict |
|---|---|
| "least code / minimal maintenance / fastest / business analysts" + task fits a Brick | **Agent Brick** |
| "custom tools / internal REST API / approval gate / loops / our LangGraph agent / full control / custom inputs-outputs / on-behalf-of auth design" | **Custom Agent Framework** (ResponsesAgent → log w/ resources → UC → `agents.deploy`) |
| Both present | The stated *hard requirement* wins over the convenience preference — a Brick that can't call the mandated API is disqualified regardless of "minimal effort" |
| Mixed estate | They compose: MAS can front custom endpoints; custom supervisors can call KA endpoints. Per-component decision |

Interface currency check (frequent distractor): **ResponsesAgent** is current;
ChatAgent = previous generation; **ChatModel = deprecated** = wrong answer.

---

## 5. Tool definition & ordering rules [MUST KNOW]

1. **Dependency order is hard order** — a tool consuming another's output comes after it.
2. **Gather → ground → generate → act** — identify/lookup, then retrieve, then reason,
   then side effects.
3. **Cheap-and-narrowing before expensive-and-broad** — classify/lookup first to scope
   retrieval and big-model calls.
4. **Irreversible/write actions LAST**, gated (confirmation / human approval) when the
   scenario mentions risk, money, access, or compliance.
5. **Descriptions are the router's prompt** — orthogonal, specific tool descriptions;
   overlap causes thrashing; vagueness causes wrong selection.
6. **Tool transport on Databricks:** UC functions (governed, `EXECUTE`, reusable) vs
   agent-code tools (fast, flexible auth, unshareable); MCP managed → external (creds in
   UC HTTP connection) → custom (Databricks App), in that preference order (official Q9:
   never rebuild what a managed server provides; never hardcode keys).

---

## 6. Knowledge-source selector (Q2 pattern, restated for Domain 1) [MUST KNOW]

| The missing answers are… | Source to add |
|---|---|
| Specific values keyed by an ID (order ETA, bill date, entitlement) | Structured table / lookup tool (or Genie for NL access) — never the vector store |
| General explanatory knowledge (policies, manuals, how-tos) | Documents in the vector index (RAG / Knowledge Assistant) |
| Aggregations/metrics over governed tables | Genie space (NL → SQL) |
| Style, tone, format, domain phrasing | Prompting first; Custom LLM / fine-tuning only when prompting is exhausted |
| Live third-party data with an existing MCP server | External MCP (credential in the UC connection), not a scraper, not a cache table |
