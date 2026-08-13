# EXAM DAY STRATEGY — Databricks Certified Generative AI Engineer Associate

45 scored questions (plus unscored pilot items you can't distinguish — treat every
question as real), 90 minutes, online proctored via Webassessor/Kryterion, no
penalty for wrong answers, results immediately on submit. Passing is scored
overall (community-reported bar ≈70%; train to ≥85% on mocks so exam-day variance
is irrelevant).

---

## 1. Online-proctoring logistics

**Days before**
- Book via Webassessor (Kryterion). Confirm the exact exam name — *Generative AI Engineer Associate*.
- Install/verify the proctoring software (Sentinel/lockdown browser) on the machine you'll use; run the official system/webcam/mic check on the SAME machine + network as exam day.
- Have government photo ID ready; the name must match your Webassessor registration.
- Biometric/webcam enrollment done in advance if prompted.

**Environment rules (violations can void the exam)**
- Alone in a closed, quiet room. No second monitor (unplug it), no headphones, no phone/watch within reach, no papers, no whiteboard, no notes.
- Desk clear; walls behind you reasonably plain; you may be asked to pan the webcam around the room.
- No one enters the room; no talking/reading questions aloud; keep face in camera.
- No breaks on a 90-minute associate exam — bathroom before check-in.

**Day of**
- Restart the machine; close every background app (Slack, email, VPN, screen-capture, anything that pops notifications — pop-ups can flag the session).
- Stable network — wired or strongest wifi; sit somewhere the household won't wander through.
- Check in 15 minutes early; ID + room scan takes time and it does NOT come out of your 90 minutes.
- Water in a clear container if allowed; comfortable temperature; you'll be seated ~2 hours total.

---

## 2. Time budget — 90 min / 45 Q = 2 min per question

| Phase | Clock | What |
|---|---|---|
| Pass 1 | 0–65 min | All 45 questions in order. Answer everything you can inside ~2 min each. Anything exceeding ~2.5 min: pick the best current elimination survivor, **flag**, move on. |
| Pass 2 | 65–80 min | Flagged questions only, in flag order. Fresh read of the stem — you often see the buried constraint the second time. |
| Final 15 | 75–90 min | See §7 protocol. |

Pacing checkpoints: Q15 by ~28 min, Q30 by ~58 min. If behind at a checkpoint,
shorten deliberation — take the elimination survivor and flag.

Conceptual one-liners take 30–45 s; bank the surplus for the multi-constraint
scenario questions, which legitimately need 3 min.

---

## 3. Reading method — find the buried constraint FIRST

Every official sample hides ONE decisive constraint mid-scenario ("latency is
their most critical metric", "least amount of lines of code", "must minimize
maintenance overhead", "without exposing long-lived tokens", "no ground truth
available"). The options are engineered so that constraint eliminates 2–3 of them
instantly.

Per question:
1. Read the FINAL sentence first — the actual ask ("choose TWO actions that reduce record count", "which configuration…"). Now you know what the scenario details are *for*.
2. Read the scenario hunting for the constraint phrase: superlatives ("most critical", "least", "minimal"), negations ("without", "cannot", "must not"), frequencies ("updated nightly", "rarely changes"), and scale numbers (QPS, vector counts, tokens). Mentally underline it.
3. Only then read the options — as candidates to test AGAINST the constraint, not as suggestions.
4. Watch units and axes: record COUNT vs storage SIZE, QPM vs TPM, latency vs throughput, per-user vs per-endpoint. Distractors live in the adjacent axis.

If two options both look right, you missed a constraint — re-read the stem, not
the options.

---

## 4. Multi-select handling — the independent-lever check

Multi-selects state how many to pick ("choose two"). They are "pick the two
independent correct levers" questions (official Q1: chunk size ↑ AND overlap ↓;
official Q9: managed MCP AND external-with-secret).

- Evaluate each option **independently** against the constraint — a multi-select is N true/false judgments, not a ranking.
- The correct set = options that each independently advance the SAME stated goal.
- Eliminate: options that act on the wrong axis (embedding dimension for a count problem), options that are the same lever restated, and the one option that's directionally backwards (more overlap, smaller chunks).
- Never pick more or fewer than asked. If you're sure of one and torn between two others, pick the one that shares the sure option's *mechanism* the least — the exam pairs independent levers, not two flavors of the same lever.
- No partial credit assumed — treat the set as one answer and sanity-check the pair together before moving on.

---

## 5. Elimination order

Work options in this order — fastest kills first:

1. **Credential traps** — any PAT in a browser/JS, hardcoded API key, embedded secret, public endpoint/bucket: gone on sight (every security question plants one).
2. **Deprecated/stale tech** — ChatModel, `mlflow.evaluate(model_type="databricks-agent")`, `@metric`, workspace-registry stages, online tables for state, "overwrite" anything: gone.
3. **Wrong-axis options** — real technique, wrong dimension of the problem (dimension for count; reranking under a latency cap; fine-tuning for volatile facts; storage-optimized when latency is critical).
4. **Constraint violators** — options that spend the resource the scenario forbade (query-time latency, maintenance burden, code volume).
5. Of the survivors, prefer the **managed capability** over the custom build when the stem says least code/overhead/maintenance — that's the documented house style of the correct answers.

Typical outcome: 1–2 survivors within 30 seconds; the remaining decision is the
actual question.

---

## 6. Guessing policy

**No penalty for wrong answers — a blank is a guaranteed zero; never submit one.**

- Always answer at pass-1, even when flagging — a flagged question with a
  provisional answer is protected against the clock running out.
- Educated guess order: whatever survives elimination > the managed-capability
  option > on multi-selects, the pair of options that are independent of each
  other.
- Do not change an answer on review without a *reason* (a re-read revealed a
  missed constraint). Vibes-based changes hurt more than help.

---

## 7. Final-15-minutes protocol

At the 75-minute mark, whatever pass you're in:

1. **Blank sweep (2 min):** confirm all 45 have an answer, multi-selects have the full requested count selected. This outranks everything else.
2. **Flag work (10 min):** revisit flags in order of confidence-gain — quickest wins first (a fact you've since recalled, a constraint you now see), long re-derivations last. Re-read stems fresh; apply §5.
3. **No global re-review.** Don't reopen answered, unflagged questions — pass-1 you, reading carefully, out-decides minute-88 you.
4. **Last 3 min:** stop deliberating; verify every flag holds a real answer; submit with time on the clock rather than letting it expire (an auto-submit under panic invites misclicks).

Results are shown on submit. Whatever the outcome — done is done; close the
proctor session cleanly.

---

## 8. Exam-morning checklist

- [ ] 30-minute revision pass (FINAL_24_HOUR_REVISION.md §E) — then books closed.
- [ ] Machine restarted, single monitor, all apps + notifications closed, proctor software launches.
- [ ] ID on desk; room cleared; household warned; bathroom.
- [ ] Check in 15 min early.
- [ ] On the first question, breathe: last sentence first → find the constraint → eliminate → answer → next. 2 minutes each. Flag, don't stall. No blanks.
