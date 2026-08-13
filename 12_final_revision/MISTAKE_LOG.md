# MISTAKE LOG — error taxonomy, log table, re-test protocol

Every wrong (or lucky-guess) answer from the question bank and the five mock exams
gets a row here. The log exists to convert errors into decision rules — a mistake
that produces a rule you can recite is paid for; a mistake merely noticed will
repeat.

---

## 1. Error taxonomy

Classify every miss with exactly one primary category (add a secondary in
parentheses if genuinely mixed):

| Code | Category | Definition | Signature | Primary fix |
|---|---|---|---|---|
| **K** | Knowledge gap | The fact was never learned — you could not have answered with more care. | "I didn't know storage-optimized is triggered-sync only." | Study the topic; write a flashcard; re-read the domain cheatsheet section. |
| **C** | Concept confusion | Facts known, but the underlying model is wrong — two ideas merged or swapped. | Mixed vector COUNT with vector SIZE; confused evaluation with monitoring. | Re-derive the concept from first principles; write a contrast card (A vs B, when each). |
| **D** | Decision/trade-off error | Knew both options; applied the wrong selection rule to the scenario's constraint. | Picked reranking under a latency constraint; storage-optimized "because 100M sounds big." | Re-read the relevant DECISION_MATRIX entry; restate the rule as IF-constraint-THEN-choice. |
| **R** | Rushed reading | The stem contained the decisive constraint and you skimmed past it. | Missed "latency is their most critical metric" mid-paragraph; answered the question you expected. | Slow the first read; underline the constraint before viewing options (see EXAM_DAY_STRATEGY). |
| **T** | Distractor confusion | Narrowed to two, took the planted trap — a real technique mismatched to the constraint. | Chose "Git branches" over "registry aliases" for rollback; chose PAT option under time pressure. | Study the distractor pattern in EXAM_TRAPS.md; write down WHY the trap is wrong, not just which was right. |
| **M** | Memory/recall failure | Knew it when studying; couldn't retrieve it under pressure (numbers, names, API shapes). | Blanked on which judges need ground truth; forgot 2M vs 64M per VSU. | Move the item into spaced-repetition flashcard rotation; recall-test twice more before exam day. |

Category discipline matters: **K and M look identical in the score but have opposite
fixes** (K = learn it; M = drill retrieval of something already learned). If you
recognized the correct answer instantly on review, it was M, not K.

---

## 2. The log table

Add one row per miss, immediately after scoring a practice set — not in batch days
later. Keep `status` current.

Column meanings:
- **objective** — exam-guide objective (e.g. `S4: configure vector search by count/freshness/latency/cost`).
- **question** — bank/mock ID + five-word gist (e.g. `M2-Q17 storage-opt at 80 QPS`).
- **my answer / correct** — letters, plus a word of content each.
- **category** — K / C / D / R / T / M (primary, optional secondary).
- **reasoning mistake** — one honest sentence about what your head actually did.
- **correct decision rule** — the reusable IF/THEN you SHOULD have applied; written so it would also solve a rephrased version.
- **follow-up question** — a question you'll re-answer later to prove the fix (a fresh bank question on the same objective, or one you write yourself).
- **status** — `open` → `rule-written` → `retested-pass` (or `retested-fail` → back to open).

| objective | question | my answer | correct | category | reasoning mistake | correct decision rule | follow-up question | status |
|---|---|---|---|---|---|---|---|---|
| *S4: configure vector search* | *M1-Q12 100M vectors latency-critical* | *B (storage-opt)* | *C (standard + FT embeddings)* | *D* | *Reflexed "100M = big = storage-optimized" without checking the latency constraint or the 320M standard cap* | *IF latency is the stated critical metric THEN standard endpoint + only upfront-cost accuracy levers (fine-tuned embeddings); storage-opt adds ~250 ms* | *QB-204 (900M SKUs, nightly refresh variant)* | *retested-pass* |
|  |  |  |  |  |  |  |  |  |

(The italic row is a worked example — replace it with your first real entry.)

---

## 3. Working the log

1. **Log same-session.** Score a set → log every miss AND every correct-but-guessed answer (guesses are latent misses) before closing the material.
2. **Write the rule before the follow-up.** A row without a `correct decision rule` is not done. The rule must be constraint-shaped ("IF X THEN Y"), not fact-shaped ("storage-optimized is slower").
3. **Tally categories weekly.** Count rows per category:
   - K-heavy → coverage problem: return to the domain folders, not more mocks.
   - C-heavy → write A-vs-B contrast tables for the confused pairs.
   - D-heavy → drill DECISION_MATRIX.md and IF_YOU_SEE_X_THINK_Y.md.
   - R-heavy → process problem: enforce the underline-the-constraint reading method on every remaining practice question.
   - T-heavy → study EXAM_TRAPS.md; for each miss, articulate the trap's *appeal*.
   - M-heavy → increase flashcard frequency for the specific items; recall, don't re-read.
4. **Objective clustering.** Two or more rows on the same objective = a weak objective: re-read its concepts file and do 3+ fresh bank questions on it regardless of category.

---

## 4. Re-test protocol

The log is cleared by demonstrated recall, never by re-reading.

- **48-hour rule:** every `rule-written` row gets its follow-up question attempted ~48 h after logging (not sooner — you'd test short-term memory; not much later — the trail goes cold).
- **Pass:** correct answer AND you can state the decision rule before looking at options → `retested-pass`.
- **Fail (either part):** → `retested-fail`, recategorize if needed (a D that fails re-test is often really a C), write a sharper rule, schedule a NEW follow-up question. Never reuse the same follow-up twice — you'd memorize the question, not the rule.
- **Pre-mock sweep:** before each mock exam, re-answer the follow-ups of all rows still not `retested-pass`. Do not sit mock N+1 with more than 5 open rows from mock N.
- **Final-week gate:** by T-2 days every row should be `retested-pass`. Any survivor rows get their decision rules copied verbatim into your FINAL_24_HOUR_REVISION personal-weak-spots section — those are your highest-probability exam-day errors.
- **Readiness signal:** mocks scoring ≥85% (per the mock readiness bands) *with a shrinking log* = ready. High scores with a growing R/T tally = you're pattern-matching the bank, not reading — tighten process before booking.
