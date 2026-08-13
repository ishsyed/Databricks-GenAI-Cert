# 08_exam_traps

**`EXAM_TRAPS.md`** — the DATABRICKS EXAM TRAPS library: 42 traps spanning all six exam domains (Design · Data Prep · App Dev · Assembling/Deploying · Governance · Eval/Monitoring), plus a cross-domain meta-trap section on how the exam constructs distractors.

Each trap follows the same format:

- **QUESTION SIGNAL** — the stem/option wording that tells you the trap is being laid
- **WRONG INSTINCT** — the plausible answer the exam wants you to pick
- **CORRECT PRINCIPLE** — the grounded rule that gets the point

Grounded in the 10 official sample questions (`../00_exam_strategy/OFFICIAL_SAMPLE_ANALYSIS.md`) and verified docs research (`../RESEARCH_REPORT.md`, `../13_sources/research_*.md`, fetched 2026-08-07).

Highest-yield traps (map directly to official samples): vector count vs dimension (Q1), keyed lookup vs RAG (Q2), storage-optimized on size alone (Q6), Git-only prompt lifecycle (Q7), PATs in the frontend (Q8), custom infra when managed exists (Q9), averaging SME disagreement (Q10), ground-truth judges without ground truth.

Companion: `../07_decision_tables/DECISION_MATRIX.md` (the positive decision rules these traps violate).
