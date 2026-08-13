# MOCK EXAMS — INDEX & SCORING SYSTEM

How the five-mock ladder works, where the answer keys live, and how to turn every miss into study signal.

## The 5-mock ladder

Each mock is 45 questions in 90 minutes, blueprint-weighted (≈ 6/6/14/10/4/5 across Domains 1–6). Difficulty climbs deliberately, then Mock 5 recalibrates to the real exam's mix:

| # | Mock | When | Purpose | Difficulty |
|---|---|---|---|---|
| 1 | Diagnostic | Day 13 AM | Baseline score; expose weakest domains before final revision | Real-exam level |
| 2 | Intermediate | Day 13 PM | Confirm Day-13-AM gaps were closed; build timing discipline | Real-exam level |
| 3 | Difficult | Day 14 AM | Stress test — harder-than-exam distractor discrimination | Above exam |
| 4 | Very difficult | Day 14 | Ceiling test — if you pass this, the real form feels easy | Well above exam |
| 5 | Final readiness | Last, after all revision | Dress rehearsal calibrated like a live form (~25% easy / 55% medium / 20% hard) | Real-exam level |

Rules of engagement: 90-minute timer, closed notes, answers on paper/scratch file, no peeking at keys mid-exam. Between mocks, do the error-classification pass (below) and re-study before the next attempt — a mock taken without processing the previous one wastes an unseen form.

## Answer keys (in `answers/` — open only AFTER finishing a mock)

- [Mock 1 key](answers/MOCK_1_KEY.md)
- [Mock 2 key](answers/MOCK_2_KEY.md)
- [Mock 3 key](answers/MOCK_3_KEY.md)
- [Mock 4 key](answers/MOCK_4_KEY.md)
- [Mock 5 key](answers/MOCK_5_KEY.md)

Each key gives, per question: correct letter(s), a 2–3 sentence explanation, the reusable decision rule, and the domain — plus a per-domain scoring worksheet.

## Scoring bands

| Overall | Reading |
|---|---|
| < 70% | Not ready — back to the domain folders and `09_question_bank/` |
| 70–79% | Borderline — targeted revision of every domain you missed |
| 80–84% | Close — drill decision rules; take another unseen mock |
| 85–89% | Ready — passing with margin |
| 90%+ | Strongly ready |

**Booking gate: two consecutive UNSEEN mocks at ≥85%.** Also treat any single domain under 60% as a blocker regardless of the overall score. (The real exam's passing bar is not published per-domain; the 85%-twice gate is the safety margin this plan uses.)

## Error classification — do this after EVERY mock

Log **every** missed question (and every lucky guess) in [`../12_final_revision/MISTAKE_LOG.md`](../12_final_revision/MISTAKE_LOG.md), one row per miss, tagged with exactly one class:

| Code | Class | Meaning | Fix |
|---|---|---|---|
| **K** | Knowledge gap | You didn't know the fact (limit, API name, capability) | Re-read the source note in `13_sources/`; add a flashcard |
| **C** | Concept confusion | Mixed up two similar things (std vs storage-optimized, Correctness vs Groundedness, app vs user identity) | Write the two side by side; drill `IF_YOU_SEE_X_THINK_Y.md` |
| **D** | Decision-rule failure | Knew the facts but didn't apply the discriminating rule to the scenario's buried constraint | Copy the key's decision rule verbatim into the log; re-solve the question from scratch next day |
| **R** | Read error | Misread the scenario, missed a "NOT"/"TWO", answered a different question | Slow first read; underline the constraint phrase before looking at options |
| **T** | Time pressure | Rushed or ran out of time; would have solved it untimed | Timing drills: hard cap 2 min/question on first pass, flag and return |
| **M** | Multi-select partial | Got one of the two levers, not both | Re-check independence: each correct option must stand on its own against the constraint |

The class distribution tells you what to fix: mostly K/C ⇒ content revision; mostly D ⇒ re-work `00_exam_strategy/OFFICIAL_SAMPLE_ANALYSIS.md` decision rules; mostly R/T ⇒ exam technique, not knowledge; mostly M ⇒ practice every "Choose TWO" in the question bank.
