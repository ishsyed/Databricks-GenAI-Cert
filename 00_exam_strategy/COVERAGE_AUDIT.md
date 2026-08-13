# COVERAGE_AUDIT — objective-by-objective quality gate

Audited 2026-08-07 against `RESEARCH_REPORT.md` §B. Section B restates the official
objectives as 56 granular bullets (S1:6 · S2:8 · S3:13 · S4:15 · S5:4 · S6:10 — some
official objectives are split across bullets, so every official objective is covered by
at least one row below). Bars checked per objective: (a) ≥1 detailed explanation in the
domain `concepts.md`; (b) ≥3 tagged scenario questions in `09_question_bank/QUESTIONS_D*.md`
(domain `practice_questions.md` active-recall items are supplementary, untagged);
(c) ≥1 decision rule in `07_decision_tables/DECISION_MATRIX.md` (M#),
`12_final_revision/IF_YOU_SEE_X_THINK_Y.md` (XY#), or the domain `decision_guide.md` (DG);
(d) a reinforcing lab in `11_hands_on_labs/HANDS_ON_LABS.md` (labs self-declare
"EXAM OBJECTIVES REINFORCED"; N/A where no lab reasonably applies).

**Result: 54/56 bullets passed all of (a)(b)(c) before fixes; 2 shortfalls found and
fixed (see bottom). Final state: 56/56 at or above the bar.**

## Section 1 — Design Applications (folder `01_design_applications/`, bank `QUESTIONS_D1_design.md`)

| Objective | Explanation | Questions | Decision rule | Lab | Confidence |
|---|---|---|---|---|---|
| S1.1 Format-eliciting prompts | concepts §1 | 7 (D1 Q1–Q7) | XY#5 · DG1 rung 1 | N/A | High |
| S1.2 Model-task selection for a business requirement | concepts §2 | 6 (D1 Q8–Q13) | DG1 §2 model-task selector · XY#1–4 | N/A | High |
| S1.3 Chain-component selection for desired I/O | concepts §3 | 7 (D1 Q14–Q20) | DG1 rungs 1–7 · M1 | Lab 5 | High |
| S1.4 Business goals → pipeline inputs/outputs | concepts §4 | 7 (D1 Q21–Q27) | DG1 §6 knowledge-source selector · XY#12–17 | N/A | High |
| S1.5 Define + order tools for multi-stage reasoning | concepts §5 | 7 (D1 Q28–Q34) | DG1 §5 tool-ordering rules · XY#16 | Lab 10 | High |
| S1.6 Agent Bricks (KA / MAS / IE) + boundary | concepts §6–§8 | 8 (D1 Q35–Q42) | DG1 §3–§4 · M11, M13 · XY#6–10 | Lab 10 (partial) | High |

## Section 2 — Data Preparation (folder `02_data_preparation/`, bank `QUESTIONS_D2_data_prep.md`)

| Objective | Explanation | Questions | Decision rule | Lab | Confidence |
|---|---|---|---|---|---|
| S2.1 Chunking strategy for structure + model constraints | concepts §3 | 8 (D2) | DG D3 · M4 · XY#18–21, 28–29 | Lab 1 | High |
| S2.2 Filter extraneous content degrading RAG | concepts §2 | 4 (D2) | DG D2 · XY#27 | N/A | High |
| S2.3 Python extraction package per source format | concepts §1 | 6 (D2) | DG D1 · XY#22–26 | N/A | High |
| S2.4 Operations + sequence to write chunks to Delta/UC | concepts §4 | 5 (D2) | XY#31 | Lab 2 | High |
| S2.5 Identify needed source documents for a RAG app | concepts §5 | 5 (D2) | DG D5 · M1 · XY#12–13 | N/A | High |
| S2.6 Tools/metrics for retrieval evaluation | concepts §6 | 6 (D2) | DG D6 · XY#32 | Labs 3, 8 | High |
| S2.7 Advanced chunking strategies | concepts §3.5, §7 | 4 (D2) | DG D7 · XY#30 | Lab 1 (partial) | High |
| S2.8 Role of re-ranking | concepts §7.5 | 4 (D2) | DG D7 · M3 · XY#33–35 | Lab 4 | High |

## Section 3 — Application Development (folder `03_application_development/`, bank `QUESTIONS_D3_app_dev.md`)

| Objective | Explanation | Questions | Decision rule | Lab | Confidence |
|---|---|---|---|---|---|
| S3.1 Select LangChain/similar tools | concepts §1 | 7 (D3 Q1–Q7) | DG3 §1 · XY#55 | Lab 5 | High |
| S3.2 Qualitatively assess responses (quality/safety) | concepts §3 | 6 (D3) | M19 · **XY#119 (added)** | N/A | High (after fix) |
| S3.3 Chunking strategy from model & retrieval evaluation | concepts §5 (embedding↔chunk loop) + 02 §3 | 7 (D3) | DG3 §3 · XY#38–39 | Lab 1 | High |
| S3.4 Augment prompts from user input | concepts §2 | 6 (D3) | XY#57 | Lab 5 | High |
| S3.5 Prompt shifting baseline → desired output | concepts §2 | 6 (D3) | DG3 §8 prompt-fix ladder | N/A | High |
| S3.6 LLM guardrails | concepts §6 | 9 (D3) | DG3 §4 · XY#45–46 | N/A | High |
| S3.7 Best LLM for app attributes | concepts §4 | 9 (D3) | DG3 §2 · M6 · XY#41–43 | N/A | High |
| S3.8 Embedding-model context length | concepts §5 | 7 (D3) | DG3 §3 · M5 · XY#38–40 | N/A | High |
| S3.9 Model from hub metadata / model cards | concepts §4 | 6 (D3) | DG3 §2 · XY#44 | N/A | High |
| S3.10 Best model from experiment metrics | concepts §4 | 6 (D3) | DG3 §2 · XY#41 | N/A | High |
| S3.11 MLflow + Agent Framework for agentic systems | concepts §7 | 9 (D3) | DG3 §5 · M14 · XY#47–49 | Lab 7 | High |
| S3.12 Evaluation vs monitoring phases | concepts §8 | 6 (D3) + 1 (D6) | DG3 §6 · M18 · DG6 T3 · XY#54 | Lab 8 | High |
| S3.13 Multi-agent with Genie Spaces / Conversation API | concepts §9 | 6 (D3) | DG3 §7 · M12 · XY#50–53 | Lab 10 | High |

## Section 4 — Assembling & Deploying (folder `04_assembling_deploying/`, bank `QUESTIONS_D4_deploy.md`)

| Objective | Explanation | Questions | Decision rule | Lab | Confidence |
|---|---|---|---|---|---|
| S4.1 pyfunc chain with pre/post-processing | concepts §1 | 5 (D4 Q1–Q5) | XY#100 | Lab 6 | High |
| S4.2 Control endpoint access to resources | concepts §5 | 5 (D4 Q6–Q10) | DG4 §12 · M17 · XY#62–66 | Lab 6 | High |
| S4.3 Code a simple chain | concepts §1 (chain code in `predict`) + 03 §1 (LCEL) | 3 (D4 Q11–Q13) | DG3 §1 build-tier ladder | Lab 5 | Medium — chain-coding depth lives in 03 §1; 04 §1 shows it inside pyfunc. Bar met via cross-reference + Lab 5. |
| S4.4 RAG packaging elements (flavor, signature, deps…) | concepts §2 | 4 (D4 Q14–Q17) | XY#99 | Lab 6 | High |
| S4.5 Register model to UC via MLflow | concepts §3 | 4 (D4 Q18–Q21) | DG4 §11 · XY#60 | Lab 6 | High |
| S4.6 Create + query Vector Search index | concepts §6 | 5 (D4 Q22–Q26) | DG4 §3–§5 · XY#73–74 | Lab 2 | High |
| S4.7 Serve on Foundation Model APIs | concepts §4 | 4 (D4 Q27–Q30) | DG4 §7 · M10 · XY#58–59 | N/A | High |
| S4.8 Mosaic AI Vector Search concepts | concepts §6 | **4 (D4 Q36–Q37 + Q67–Q68 added)** | DG4 §2–§3 · M7 | Lab 2 | High (after fix) |
| S4.9 Batch inference with ai_query() | concepts §7 | 4 (D4 Q40–Q43) | DG4 §8 · M9 · XY#77–80 | N/A | High |
| S4.10 Configure VS by count/frequency/latency/cost | concepts §6 | 7 (D4) | DG4 §1–§2, §5 · M7–M8 · XY#67–72 | Labs 3–4 (partial) | High |
| S4.11 Persistent datastore for memory/state | concepts §8 | 4 (D4 Q44–Q47) | DG4 §9 · XY#81–83 | N/A | High |
| S4.12 CI/CD (index updates, prompt promotion, testing) | concepts §9 | 5 (D4 Q48–Q52) | DG4 §15 · XY#88 | Lab 9 (partial) | High |
| S4.13 Managed/external/custom MCP | concepts §11 | 6 (D4 Q53–Q58) | DG4 §13 · M15 · XY#89–93 | Lab 10 | High |
| S4.14 Prompt version control + lifecycle | concepts §10 | 3 (D4 Q59–Q61) | DG4 §10 · M22 · XY#84–87 | Lab 9 | High |
| S4.15 Interactive UI selection (Apps, Slack, Teams…) | concepts §12 | 5 (D4 Q62–Q66) | DG4 §14 · M16 · XY#94–97 | Lab 10 (partial) | High |

## Section 5 — Governance (folder `05_governance/`, bank `QUESTIONS_D5_governance.md`)

| Objective | Explanation | Questions | Decision rule | Lab | Confidence |
|---|---|---|---|---|---|
| S5.1 Masking as guardrail for a performance objective | concepts §2, §6 | 6 (D5) | DG5 T2 · XY#101–104 | N/A | High |
| S5.2 Guardrails vs malicious inputs | concepts §3 | 6 (D5) | DG5 T3 · XY#46, #105 | N/A | High |
| S5.3 Legal/licensing requirements of data sources | concepts §5 | 6 (D5) | DG5 T5 · XY#106 | N/A | High |
| S5.4 Alternatives for problematic source text | concepts §4 | 6 (D5) | DG5 T4 · XY#107 | N/A | High |

## Section 6 — Evaluation & Monitoring (folder `06_evaluation_monitoring/`, bank `QUESTIONS_D6_eval_monitoring.md`)

| Objective | Explanation | Questions | Decision rule | Lab | Confidence |
|---|---|---|---|---|---|
| S6.1 LLM size/architecture from quantitative metrics | concepts §9b + 03 §4 | 3 (D6) | M6 · XY#120 | N/A | Medium — §9b is compact; backed by 03 §4 depth. Bar met. |
| S6.2 Key metrics per deployment scenario | concepts §9b | 3 (D6) | **XY#120 (added)** · DG6 T2 | Lab 8 | High (after fix) |
| S6.3 Agent evaluation with MLflow scoring + tracing | concepts §2, §6 | 4 (D6) | DG6 T1–T2 · XY#113 | Labs 7–8 | High |
| S6.4 Inference logging for deployed RAG | concepts §7 | 3 (D6) | DG6 T4 · XY#118 | Lab 7 (concepts) | High |
| S6.5 Databricks cost controls | concepts §10 | 4 (D6) | DG6 T6 · XY#116 | N/A | High |
| S6.6 Inference tables + Agent Monitoring for live endpoints | concepts §7, §9 | 3 (D6) | M21 · DG6 T4 | N/A | High |
| S6.7 Judges requiring ground truth | concepts §3 | 5 (D6) | DG6 T1 · M20 · XY#109–111 | Lab 8 | High |
| S6.8 AI Gateway (inference/usage tables, rate limiting) | concepts §8 | 4 (D6) | DG6 T4 · XY#118 | N/A | High |
| S6.9 Custom Scorers | concepts §4 | 3 (D6) | DG6 T2 · XY#114–115 | Lab 8 | High |
| S6.10 SME feedback incorporation | concepts §5 | 3 (D6) | DG6 T5 · XY#117 | N/A | High |

## Confidence distribution (final)

- High: 54 / 56
- Medium: 2 / 56 (S4.3 cross-folder explanation; S6.1 compact section backed by Domain 3) — both meet all bars; Medium reflects depth location, not a gap.
- Low: 0 / 56

## Fixes made during this audit (2026-08-07)

1. **S4.8 "Mosaic AI Vector Search concepts" — question count 2 → 4.** Appended
   Q67 (Direct Vector Access vs Delta Sync index-type selection) and Q68
   (endpoint/index relationship, 50-indexes consolidation, CDF prerequisite,
   ANN-by-default; Choose-TWO) to `09_question_bank/QUESTIONS_D4_deploy.md`,
   following the file's template. Header updated 66 → 68 questions. Facts sourced
   from `13_sources/research_vector_search_serving.md` (verified 2026-08-07).
2. **S6.2 "key metrics per deployment scenario" — no standalone decision rule.**
   Added rule **XY#120** (deployment-goal → metric-family map) to
   `12_final_revision/IF_YOU_SEE_X_THINK_Y.md`.
3. **S3.2 "qualitatively assess responses" — decision rule was only implicit
   (M19).** Added rule **XY#119** (six qualitative axes; quality vs safety split;
   fluency-as-distractor) to `12_final_revision/IF_YOU_SEE_X_THINK_Y.md`.
   XY header count updated 118 → 120.

No other bullet fell below any bar. Lab coverage is intentionally partial: the 10 labs
declare their reinforced objectives inline; objectives marked N/A (mostly selection/
policy-judgment objectives in S1, S3, S5, S6) have no natural hands-on exercise.
