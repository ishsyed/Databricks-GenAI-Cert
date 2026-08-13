# Domain 3 — Application Development (30% of the exam, ~13–14 of 45 questions)

The heaviest domain on the exam — nearly one question in three. This is the "build it right"
domain: given a working prototype (or a broken one), pick the correct framework component,
prompt fix, model, embedding model, guardrail, agent interface, or multi-agent shape. The
questions read like code review and incident triage, not like trivia. Almost every distractor
is a real technique applied against the scenario's one decisive constraint (latency, cost,
"no ground truth available", "must not leak PII", "least maintenance").

## Objectives covered (Section 3 of the March 2026 exam guide — 13 objectives)

| # | Objective | Where taught |
|---|---|---|
| 3.1 | Select appropriate LangChain (or similar framework) tools/components for a use case | `concepts.md` §1 |
| 3.2 | Qualitatively assess LLM responses for quality and safety issues | `concepts.md` §3 |
| 3.3 | Select a chunking strategy based on model constraints and retrieval-evaluation results | `concepts.md` §5 (embedding side; pipeline side in `02_data_preparation/`) |
| 3.4 | Augment prompts with context from user input (key fields, terms, intents) | `concepts.md` §2 |
| 3.5 | Create a prompt that adjusts an LLM's baseline response toward the desired output | `concepts.md` §2 |
| 3.6 | Implement LLM guardrails to prevent negative outcomes | `concepts.md` §6 |
| 3.7 | Select the best LLM based on the attributes of the application | `concepts.md` §4 |
| 3.8 | Select an embedding model's context length based on documents, queries, and strategy | `concepts.md` §5 |
| 3.9 | Select a model from a model hub/marketplace using metadata and model cards | `concepts.md` §4 |
| 3.10 | Select the best model from experiment metrics | `concepts.md` §4 |
| 3.11 | Use MLflow + Mosaic AI Agent Framework to develop agentic systems | `concepts.md` §7 |
| 3.12 | Distinguish the evaluation phase from the monitoring phase | `concepts.md` §8 |
| 3.13 | Build multi-agent systems, incl. Genie Spaces / Conversation API for structured data | `concepts.md` §9 |

The two highest-yield sub-topics, per the official samples: the **embedding model
smallest-sufficient rule** (official Q4) and the **task-category taxonomy feeding model
selection** (official Q5). The two most-tested "new stack" areas: **ResponsesAgent +
`databricks.agents.deploy()`** and **evaluation vs monitoring** (which also anchors Domain 6).

## Files in this folder

| File | What it is | When to use it |
|---|---|---|
| `concepts.md` | Full teaching material — CONCEPT → INTUITION → REAL SYSTEM → DATABRICKS IMPLEMENTATION → TRADE-OFF → EXAM SCENARIO → WHY OTHERS ARE WRONG for all nine topic clusters | First pass + any weak area |
| `decision_guide.md` | The decision tables: framework vs SDK, model-selection matrix, embedding four-step check, guardrail layer picker, agent authoring/deploy path, eval-vs-monitoring litmus, multi-agent boundary | Second pass; re-read the night before |
| `exam_scenarios.md` | Worked multi-constraint scenarios in exam voice, solved step-by-step | After concepts, before questions |
| `practice_questions.md` | Active-recall block: 10 rapid-fire + 5 scenario + 3 A-vs-B + 3 why-is-this-wrong + 1 architecture (answers below the separator) | Self-test; redo any miss 48h later |
| `cheatsheet.md` | One page. Decision rules only | Final 24 hours |

## How Domain 3 questions are written (from the official samples)

- **Q4 pattern (embedding selection):** options escalate along two axes at once (context
  length AND model size/dimensions); the scenario states chunk size and an optimization
  priority. The smallest model whose context length covers the chunk size wins unless
  quality is explicitly the priority.
- **Q5 pattern (task selection):** a plain-English behavior description; pick the *most
  specific* task category. The umbrella term ("text generation") is a distractor whenever
  a precise category (summarization, classification, extraction) matches.
- **Guardrail questions** always include one option that relies on "asking the model
  nicely" (prompt-only defense) — it is never the complete answer for a hard requirement.
- **Agent Framework questions** are written against the *current* stack: `ResponsesAgent`,
  `mlflow.genai.evaluate`, `agents.deploy`. Options naming `ChatModel`,
  `mlflow.evaluate(model_type="databricks-agent")`, or PAT-based auth are stale-stack traps.
- **Multi-agent questions** hide a "the data is structured / lives in tables" clue — that
  clue means a Genie space (Conversation API / GenieAgent) belongs in the design, and a
  vector index of exported CSVs is the trap.

## Depth budget for this domain

- [MUST KNOW] — smallest-sufficient embedding rule (ctx ≥ chunk, dims cost storage+latency);
  the model-selection attribute list and which attribute each scenario keyword maps to;
  task-category taxonomy; system-vs-user prompt roles; guardrail layers (gateway PII/safety
  vs prompt vs validation vs tool restriction) and prompt-injection reality; ResponsesAgent +
  log→register→`agents.deploy` lifecycle + resource declaration for auth; evaluation vs
  monitoring litmus; when multi-agent is unnecessary; Genie = structured-data specialist.
- [SHOULD KNOW] — LCEL composition vocabulary (`prompt | llm | parser`), retriever/tool
  abstractions, `databricks-langchain` component names; few-shot mechanics and failure
  modes; model cards/hub metadata fields; qualitative assessment dimensions; Conversation
  API call sequence (start → poll → result); `mlflow.langchain.autolog()` tracing.
- [NICE TO KNOW] — LangGraph internals, exact FMAPI model catalog entries, post-exam
  renames (AI Search, Genie Agents, AgentServer on Apps).
- [OUT OF SCOPE] — writing production LangChain code from scratch; fine-tuning mechanics
  (only *when* to fine-tune appears here); OSS-MLflow-only feature gaps.

At 30% weight, this domain decides pass/fail. Target ≥11/13 here; the decision tables in
`decision_guide.md` make most of these questions mechanical.
