# Domain 1 Cheatsheet — Design Applications (one page)

## The ladder (climb only when a rung provably fails a stated requirement)
1. **Prompt-only** — one call does it; knowledge in model/prompt.
2. **Chain** — same fixed steps every request (router over N known routes = still a chain).
3. **RAG** — grounded answers over large/changing UNSTRUCTURED corpus; citations.
4. **Tool-using agent** — step sequence varies per request; gathers AND acts.
5. **Agent Brick** — task fits a named pattern + "least code/maintenance" ⇒ managed wins.
6. **Custom Agent Framework** — custom tools/control flow/framework/auth exceed Bricks.
7. **Multi-agent** — distinct existing specialists (Genie + KA + …) behind one door.

**Hard eliminators:** keyed-by-ID fact → structured lookup, NEVER RAG · volatile facts →
NEVER fine-tune · fixed path → never an agent · one domain → never multi-agent ·
managed fits all constraints → managed wins.

## Model tasks (pick the MOST SPECIFIC match)
long→short = **summarize** · fixed label set = **classify** · fields out = **extract** ·
answer a question = **QA** · new text = **generate** (only if nothing specific fits) ·
similarity/search vector = **embed** · reorder top-k = **rerank** (2nd stage, costs latency).

## Format elicitation (weak → strong)
instruction < schema-in-prompt < few-shot in exact shape < enum constraint < prefill <
**structured-output enforcement** (responseFormat / AI Functions). Machine-parsed output ⇒
enforce. Valid shape ≠ correct values. Low temperature for format work.

## Chain wiring (type-check it)
(query-rewrite) → **retriever** → **prompt template**(question+context) → **LLM** →
**output parser**. Parser last, retriever before template, LLM never before retrieval.
Query & index must use the SAME embedding model.

## Tool ordering
**gather → ground → generate → act** · dependency output feeds later input ·
cheap/narrowing first · **irreversible writes LAST + gate** (approval when risk/money/
access mentioned) · descriptions = the router's prompt (orthogonal, specific) ·
UC-function tools = governed/reusable (`EXECUTE`); code tools = fast/flexible-auth ·
MCP preference: managed → external (creds in UC connection) → custom (Databricks App).

## Agent Bricks (input → output)
- **Knowledge Assistant** (GA): UC files/tables/VS index → Q&A endpoint **with
  citations**; SME "Guidelines" feedback; gte-large/bge-large/qwen3-0.6b embeddings;
  >100 MB files skipped, office docs >500 pages excluded; Can Manage vs Can Query.
- **Information Extraction**: docs + JSON schema → **one structured row per doc**
  (built on `ai_extract`; string/int/float/bool/enum/object/array).
- **Multi-Agent Supervisor** (GA): existing Genie spaces/KAs/endpoints/UC fns/MCP →
  one endpoint; delegation + synthesis; **max 50 subagents**; users need permission on
  **each** subagent.
- **Custom LLM** (Beta): domain summarize/classify/transform/generate; ≥100 inputs for
  auto-opt; endpoint usable via `ai_query`.

## Bricks vs custom Agent Framework
"no code / fastest / minimal maintenance / SME feedback" + named pattern ⇒ **Brick**.
"LangGraph / internal REST tool / approval gate / loops / custom I/O / auth design" ⇒
**Framework**: **ResponsesAgent** (ChatModel DEPRECATED, ChatAgent = previous gen) →
`log_model(resources=[...])` → UC → `agents.deploy()` (endpoint + Review App + tracing +
inference tables). They compose — MAS can front custom endpoints.

## Business goal → contract first
Name INPUT type, OUTPUT type, consumer, and the ONE buried constraint before picking
anything. Machine consumer/batch → `ai_query`/AI Functions, no app. Human Q&A → RAG/KA.
Docs→table → IE. NL over tables → Genie. Multi-objective scenario ⇒ decompose into one
architecture per contract — resist the one-big-agent answer.
