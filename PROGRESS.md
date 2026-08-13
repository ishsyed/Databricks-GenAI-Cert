# Build Progress — Databricks GenAI Cert Prep Repo

## ✅ BUILD COMPLETE (2026-08-07). All phases P1–P7 done; coverage audit passed (54/56 native + 2 fixed, 0 low-confidence). 79 files, ~1.9 MB. Start with COMPLETE_CURRICULUM.md.

Original full brief: `00_exam_strategy/ORIGINAL_BRIEF.md` (the user's complete spec — follow it).

## Phase status

- [x] **P1a** Download + read the official March 2026 exam guide (PDF saved in `13_sources/`). All objectives + 10 sample questions + answer key extracted.
- [x] **P1b** Deep web research DONE — all three findings files in `13_sources/` (vector_search_serving, agents_mcp_apps, mlflow_eval_monitoring), per-fact URLs, VERIFIED-DOC tags.
- [x] **P4-early** OFFICIAL_SAMPLE_ANALYSIS.md written (`00_exam_strategy/`) — all 10 samples analysed + 20 fresh derived questions + style conclusions for the question bank.
- [x] **P2** RESEARCH_REPORT.md written (sections A–J incl. objective→doc mapping and stale-tutorial warnings).
- [x] **P3** 14_DAY_PLAN.md written (`00_exam_strategy/`). COMPLETE_CURRICULUM.md still to write in P7 wrap-up (summarize final repo contents).
- [x] **P4** DONE (all six domain folders + matrices/traps + revision pack incl. 172 flashcards, 118 IF-X rules, labs, exam-day + exam-language files).
- [x] **P5** DONE — 300 questions across 6 files + QUESTION_BANK_300.md index.
- [~] **P6** IN FLIGHT: 3 mock agents launched (Mocks 1+2 · 3+4 · 5+MOCK_ANSWERS index+README), keys in `10_mock_exams/answers/`.
- **NEXT (P7):** after mocks land — launch audit agent: coverage table (all 40 objectives × curriculum location × ≥3 questions × lab × confidence) written to `00_exam_strategy/COVERAGE_AUDIT.md`; fix any gaps it finds; write `13_sources/SOURCES.md` (consolidated bibliography) + `COMPLETE_CURRICULUM.md` (root; reading order over all folders); final README check; then STOP the loop.
- [prior status lines below]: all six domain folders written (D1 73KB · D2 71KB · D3 78KB · D4 100KB · D5+D6 126KB, formats spot-checked) + DECISION_MATRIX.md (22 matrices) + EXAM_TRAPS.md (42 traps). Still in flight: revision-pack agent (FLASHCARDS, IF_YOU_SEE_X_THINK_Y, MISTAKE_LOG, FINAL_24_HOUR_REVISION, EXAM_DAY_STRATEGY, EXAM_LANGUAGE, HANDS_ON_LABS).
- [~] **P5** IN FLIGHT: 6 question-bank agents launched (D1 42Q done? pending · D2 42Q · D3 90Q · D4 66Q · D5 24Q DONE · D6 36Q) → `09_question_bank/QUESTIONS_D*.md`. After all land: write QUESTION_BANK_300.md index in that folder.
- **NEXT after P4 completes:** P5 — launch ~6 question-bank agents (50 Q per domain, weighted: D3 gets 90, D4 gets 66, others fewer; 35/50/15 difficulty mix) into `09_question_bank/`; then P6 — 5 mock agents (45 Q each, MOCK_ANSWERS.md separate); then P7 — audit agent (coverage table objective×location×questions×lab×confidence) + SOURCES.md + COMPLETE_CURRICULUM.md + final README polish.
- [ ] **P2** RESEARCH_REPORT.md (skeleton written; complete after agents return) + blueprint coverage matrix.
- [ ] **P3** 14_DAY_PLAN.md + COMPLETE_CURRICULUM.md outline.
- [ ] **P4** Teaching materials: six domain folders, each with README.md, concepts.md, decision_guide.md, exam_scenarios.md, practice_questions.md, cheatsheet.md. Also: DECISION_MATRIX.md (22 matrices), EXAM_TRAPS.md, OFFICIAL_SAMPLE_ANALYSIS.md, IF_YOU_SEE_X_THINK_Y.md (100+ rules), FLASHCARDS.md (150–200), HANDS_ON_LABS.md (10 labs), exam-language section in 00_exam_strategy.
- [ ] **P5** QUESTION_BANK_300.md (300+ original questions, ~35/50/15 difficulty mix, per-question explanation + distractor analysis + objective + decision rule).
- [ ] **P6** 5 mock exams (45 Q each) + MOCK_ANSWERS.md, MISTAKE_LOG.md template, FINAL_24_HOUR_REVISION.md, EXAM_DAY_STRATEGY.md, SOURCES.md.
- [ ] **P7** Coverage audit table (objective → curriculum location → questions → lab → confidence); fix gaps; declare complete.

## Key facts already established (do not re-derive)

- Exam: 45 scored MC/multi-select, 90 min, $200, online proctored, no prerequisite, valid 2 years. Live version as of 2026-03-18.
- Domain weights (community-corroborated): Design 14%, Data Prep 14%, App Dev 30%, Assembling/Deploying 22%, Governance 8%, Eval/Monitoring 12%.
- Sample answer key: Q1 A,B · Q2 B · Q3 C · Q4 A · Q5 D · Q6 C · Q7 B · Q8 A · Q9 D,E · Q10 B.
- Q6 nuance: 100M items + 80 QPS + latency-critical + accuracy investment OK → **fine-tuned custom embedding + STANDARD vector search, hybrid/reranking OFF** (hybrid+reranking add latency; storage-optimized trades latency for scale/cost).
- New-in-Mar-2026 topics: Agent Bricks (Knowledge Assistant / Multiagent Supervisor / Information Extraction), managed/external/custom MCP, Databricks Apps auth (no browser PATs), AI Gateway (inference tables, usage tables, rate limiting), MLflow prompt versions+aliases, mlflow.genai.evaluate() + judges/scorers, Agent Monitoring, SME calibration, ai_query() batch inference, Genie Spaces in multi-agent, persistent memory store (Lakebase/Delta).
