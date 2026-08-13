# Domain 5 — Governance (8% of the exam, ~4 of 45 questions)

The "where does the control live?" domain. Only four objectives, but every question is the
same underlying puzzle: a risk is described (PII leaking, a jailbreak, a scraped dataset,
toxic paragraphs inside otherwise-good source documents) and the options are four *real*
controls placed at four *different layers* of the stack. You win by matching the risk to the
layer, not by knowing more controls. The distractors are always correct techniques bolted
onto the wrong layer — an output guardrail offered where the data should have been cleaned
at the source, a column mask offered where the serving endpoint needed a PII filter.

## Objectives covered (Section 5 of the March 2026 exam guide — 4 objectives)

| # | Objective | Where taught |
|---|---|---|
| 5.1 | Use masking techniques as guardrails to meet a performance objective | `concepts.md` §2 |
| 5.2 | Select guardrail techniques to protect against malicious user inputs | `concepts.md` §3 |
| 5.3 | Recommend an alternative for problematic text mitigation in a data source | `concepts.md` §4 |
| 5.4 | Identify legal/licensing requirements for data sources | `concepts.md` §5 |

The connective tissue — and the single highest-value idea in this folder — is the
**5-layer mitigation model**: (1) input mitigation → (2) source-data mitigation →
(3) retrieval filtering → (4) output guardrails → (5) access control. Every governance
question is asking "which layer?" It lives in `decision_guide.md` and every scenario file
rehearses it.

## Files in this folder

| File | What it is | When to use it |
|---|---|---|
| `concepts.md` | Full teaching material, CONCEPT → INTUITION → REAL SYSTEM → DATABRICKS IMPLEMENTATION → TRADE-OFF → EXAM SCENARIO → WHY OTHERS ARE WRONG for each topic | First pass + any weak area |
| `decision_guide.md` | The 5-layer model + masking-placement, malicious-input, and licensing decision tables | Second pass; re-read the night before |
| `exam_scenarios.md` | Worked multi-constraint scenarios in exam voice, solved step-by-step | After concepts, before questions |
| `practice_questions.md` | Active-recall block: 10 rapid-fire + 5 scenario + 3 A-vs-B + 3 why-is-this-wrong + 1 architecture (answers below the separator) | Self-test; redo any miss 48h later |
| `cheatsheet.md` | One page. Decision rules only | Final 24 hours |

## How Domain 5 questions are written (from the official samples' style)

- One decisive constraint buried mid-scenario: "the analysts must still see the full
  values", "the documents cannot be modified", "the leak must never reach the model",
  "responses must never contain the numbers". That phrase picks the layer for you.
- Distractors recycle real controls at the wrong layer — the exam's favourite trap is
  offering the **serving-layer** control (AI Gateway PII guardrail) when the requirement
  is about **data at rest** (UC column mask / ABAC), and vice versa.
- Security options always include one "trust the client / trust the prompt" trap — e.g.
  "instruct the model in the system prompt not to reveal secrets" is never the answer
  when a deterministic control (Gateway guardrail, tool restriction, UC permission) exists.
- "Least operational overhead" ⇒ the managed toggle (AI Gateway guardrails, ABAC policy)
  beats a custom regex pipeline you'd have to maintain.

## Depth budget for this domain

- [MUST KNOW] — the 5-layer model; AI Gateway guardrails (Safety toggle; PII detection
  None/Block/Mask, input+output, streaming/embeddings limitation); UC column masks & row
  filters vs ABAC; prompt injection vs jailbreak and the layered defence; the licensing
  red-flag list (scraped data, ToS, copyright, share-alike).
- [SHOULD KNOW] — masking placement trade-offs (data-layer vs serving-layer); tool/least-
  privilege restriction as an injection blast-radius control; source-text alternatives
  matrix (clean at source vs filter at retrieval vs output guardrail vs exclude).
- [NICE TO KNOW] — Presidio-style OSS PII libraries (community pattern, not a product
  answer); governed-tags mechanics inside ABAC.
- [OUT OF SCOPE] — legal advice specifics per jurisdiction; writing actual mask UDF code.

Only ~4 questions, but they are among the cheapest points on the paper: four decision
rules cover essentially every governance question ever asked. Target 4/4.
