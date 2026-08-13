# Original Brief (requirements digest)

The full verbatim spec re-arrives with every /loop firing; this digest captures every operative requirement.

**Goal:** Pass the CURRENT Databricks Certified Generative AI Engineer Associate exam (March 2026 version, live 2026-03-18) within 14 days. Scenario-solving ability, not memorisation.

**Source of truth:** Official Mar-2026 exam guide (PDF in `13_sources/`). Then current Databricks docs > Academy > official blogs > community posts (difficulty signals only). No exam dumps. Official doc links for every important behavioural claim; flag anything changed since the guide's release.

**Learner:** Working engineer; knows Databricks, Delta, UC, Python, SQL, MLflow basics, RAG, embeddings, vector DBs, LLMs, agents, LangChain/LangGraph. Skip fundamentals; teach concepts only where they drive engineering decisions.

**Teaching pattern (use everywhere):** CONCEPT → INTUITION → REAL SYSTEM EXAMPLE → DATABRICKS IMPLEMENTATION → TRADE-OFF → EXAM SCENARIO → WHY OTHER ANSWERS ARE WRONG. Enterprise examples (knowledge assistants, RAG over docs/API/SQL repos, regulated enterprise agents, multi-agent, structured+unstructured retrieval).

**Depth markers on all content:** [MUST KNOW] / [SHOULD KNOW] / [NICE TO KNOW] / [OUT OF SCOPE]. Teach product intent, not button locations. Explain vendor-neutral reasoning first, then the Databricks implementation (§25).

**Deliverables (§26):** RESEARCH_REPORT.md · COMPLETE_CURRICULUM.md · 14_DAY_PLAN.md · six domain folders (each: README, concepts, decision_guide, exam_scenarios, practice_questions, cheatsheet) · DECISION_MATRIX.md (the 22 listed matrices, each with USE WHEN / AVOID WHEN / KEY TRADE-OFF / EXAM CLUE) · EXAM_TRAPS.md (per-trap: QUESTION SIGNAL / WRONG INSTINCT / CORRECT PRINCIPLE) · OFFICIAL_SAMPLE_ANALYSIS.md (all 10 samples: objective, constraints, key phrase, solve, why-correct, why-each-distractor-wrong, reusable rule, +2 fresh questions each) · QUESTION_BANK_300.md (300+ original; ~35% conceptual / 50% scenario / 15% multi-constraint; single + multi-select; per-Q: options, answer, explanation, distractor analysis, objective, difficulty, decision rule) · 5 mock exams (~45 Q, answers withheld until end) + MOCK_ANSWERS.md (with domain scoring + readiness bands <70 not ready / 70–79 risky / 80–84 close / 85–89 ready / 90+ strong; target ≥85% consistently) · FLASHCARDS.md (150–200, decision rules over definitions) · IF_YOU_SEE_X_THINK_Y.md (100+ rules) · HANDS_ON_LABS.md (10 labs, 30–60 min, cert-understanding not engineering) · MISTAKE_LOG.md (error taxonomy K/C/D/R/T/M) · FINAL_24_HOUR_REVISION.md · EXAM_DAY_STRATEGY.md · SOURCES.md · exam-language interpretation section ("least operational overhead", "high QPS", etc.) · hard-mode multi-objective scenarios (A–D) · active-recall block at end of each chapter (10 rapid-fire + 5 scenario + 3 A-vs-B + 3 why-wrong + 1 architecture; answers below a separator).

**Quality gate (§27):** Coverage audit table (objective → source → curriculum location → questions → lab → confidence). Every objective: ≥1 detailed explanation, ≥3 scenario questions, ≥1 decision rule. 100% coverage or stop and fix.

**Phases (§28):** P1 research → P2 research report + coverage matrix → P3 curriculum design → P4 teaching materials → P5 question bank → P6 mocks → P7 audit.
