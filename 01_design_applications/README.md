# Domain 1 — Design Applications (14% of the exam, ~6 of 45 questions)

The "architecture selection" domain. Every question here is a translation exercise: a business
requirement described in prose → the correct application shape (prompt, task type, chain,
tool set, or Agent Bricks capability). Nothing in this domain asks you to write code — it asks
you to pick the *design* that a competent engineer would pick, and the distractors are always
real designs applied to the wrong requirement.

## Objectives covered (Section 1 of the March 2026 exam guide — 6 objectives)

| # | Objective | Where taught |
|---|---|---|
| 1.1 | Design prompts that elicit a specifically formatted response | `concepts.md` §1 |
| 1.2 | Select model tasks (summarization, classification, extraction, QA, generation, embedding, reranking) to accomplish a business requirement | `concepts.md` §2 |
| 1.3 | Select chain components for a desired model input and output | `concepts.md` §3 |
| 1.4 | Translate business use-case goals into a description of the desired inputs and outputs for the AI pipeline | `concepts.md` §4 |
| 1.5 | Define and order tools that gather knowledge or take actions for multi-stage reasoning | `concepts.md` §5 |
| 1.6 | When and how to use Agent Bricks (Knowledge Assistant, Multi-Agent Supervisor, Information Extraction) | `concepts.md` §6–7 |

The connective tissue across all six — and the single highest-value thing in this folder — is
the **7-way decision boundary**: prompt-only → chain → RAG → tool-using agent → Agent Brick →
custom Agent Framework → multi-agent. It lives in `decision_guide.md` and is rehearsed in
every scenario file.

## Files in this folder

| File | What it is | When to use it |
|---|---|---|
| `concepts.md` | Full teaching material, CONCEPT → INTUITION → REAL SYSTEM → DATABRICKS IMPLEMENTATION → TRADE-OFF → EXAM SCENARIO → WHY OTHERS ARE WRONG for each topic | First pass + any weak area |
| `decision_guide.md` | The 7-way architecture boundary + supporting decision tables (task selection, Agent Bricks vs custom, tool ordering) | Second pass; re-read the night before |
| `exam_scenarios.md` | Worked multi-constraint scenarios in exam voice, solved step-by-step | After concepts, before questions |
| `practice_questions.md` | Active-recall block: 10 rapid-fire + 5 scenario + 3 A-vs-B + 3 why-is-this-wrong + 1 architecture (answers below the separator) | Self-test; redo any miss 48h later |
| `cheatsheet.md` | One page. Decision rules only | Final 24 hours |

## How Domain 1 questions are written (from the official samples)

- One decisive constraint is buried mid-scenario ("no code", "minimize maintenance",
  "fixed set of categories", "must call three systems in order"). Find it first.
- Distractors are real Databricks capabilities mismatched to that constraint —
  e.g., Knowledge Assistant offered where the data is structured, fine-tuning offered
  where the facts are volatile, a custom agent offered where a managed Brick exists.
- "Least code / least maintenance / fastest to production" ⇒ the managed capability
  (Agent Bricks) is the answer. "Custom orchestration logic / external framework /
  full control" ⇒ Agent Framework code is the answer.

## Depth budget for this domain

- [MUST KNOW] — the 7-way boundary; the model-task taxonomy; the three exam-named Agent
  Bricks and their input/output shapes; tool ordering logic (gather → ground → act).
- [SHOULD KNOW] — format-eliciting prompt techniques and their failure modes; chain component
  vocabulary; Custom LLM (the fourth Brick); Multi-Agent Supervisor limits.
- [NICE TO KNOW] — Agent Bricks GA/Beta status history; post-exam renames.

Weight is only 14%, but these are *cheap points*: the questions are pattern-recognition
once you own the decision tables. Target 6/6 here to bank margin for Sections 3–4.
