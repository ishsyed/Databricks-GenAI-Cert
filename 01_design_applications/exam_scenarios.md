# Domain 1 Exam Scenarios — worked in exam voice

Each scenario is written the way the exam writes them: one decisive constraint buried
mid-paragraph, four plausible options, exactly one that survives the constraint.
Method every time: (1) underline the buried constraint, (2) write the I/O contract,
(3) walk the 7-rung ladder, (4) eliminate distractors by mismatch.

---

## Scenario 1 — "Just make it JSON" [MUST KNOW]

A fintech's dispute-resolution service sends chat transcripts to an LLM and expects
`{reason_code, disputed_amount, customer_sentiment}` back. About 3% of responses come
wrapped in prose ("Sure! Here's the JSON you asked for: …"), which crashes the parser.
The team wants the most reliable fix available at the prompt/design layer.

**Buried constraint:** output is machine-parsed — malformed output is a hard failure.
**Contract:** transcript in → exact 3-key JSON out.
**Solve:** strengthen format elicitation to the maximum available rung: schema in
prompt + few-shot exemplars of *bare* JSON + "output only the JSON object"; if
structured-output enforcement (`responseFormat` / AI Functions) is an option, it wins —
enforcement beats instruction whenever reliability is the stated need.
**Why not the alternatives:** retry loops add latency and don't converge; temperature
increases variance (you want less entropy); fine-tuning is the heaviest tool offered
before prompting is exhausted; lenient parsing moves the defect downstream.

---

## Scenario 2 — Task selection under an umbrella distractor [MUST KNOW]

A manufacturer receives free-text warranty claims. Leadership wants each claim placed
into exactly one of eight failure categories to drive weekly Pareto charts; auditors
require the assignment to be reproducible.

**Buried constraint:** "exactly one of eight" + reproducible.
**Contract:** claim text in → one enum label out, at batch scale.
**Solve:** **classification** (fixed label set), run at low temperature; on Databricks
this is `ai_classify` over the claims Delta table — SQL-native batch, no app needed.
**Why not the alternatives:** "generation" is the umbrella-trap (Q5 pattern);
"extraction" returns document content, not your taxonomy; "summarization" compresses
but doesn't label; a Knowledge Assistant answers questions and is the wrong I/O shape
entirely.

---

## Scenario 3 — RAG vs structured lookup (the Q2 clone you WILL see) [MUST KNOW]

An internal IT assistant already answers "how do I request a laptop?" well from the IT
handbook index. Employees complain it can't answer "what's the status of MY ticket
INC-48211?" The team proposes adding the ticketing system's knowledge-base articles to
the vector index.

**Buried constraint:** the failing questions are keyed by a *ticket ID* — per-entity,
volatile, structured facts.
**Solve:** the proposal is wrong. Add a **structured lookup tool** (UC function / API
tool keyed by ticket ID; or a Genie space over the ticketing tables) alongside the
existing retrieval. Semantic search over KB articles can never return *this ticket's*
status.
**Why not the alternatives:** more documents = more of the wrong knowledge type;
fine-tuning bakes volatile facts into weights (stale immediately); prompt instructions
("estimate status from age") fabricate data.
**Decision rule:** value keyed by an ID → table/tool lookup; general explanatory
knowledge → documents in the index.

---

## Scenario 4 — Chain component ordering [MUST KNOW]

A team is assembling a chain for a benefits Q&A app: user question → answer with cited
policy sections, returned as JSON. Components available: retriever (over the policy
index), prompt template, LLM, output parser, query-rewriter prompt (expands HR
acronyms).

**Contract:** question (str) → {answer, citations[]} (JSON).
**Solve — type-check the pipeline:** query-rewriter → retriever → prompt template
(question + retrieved chunks + cite-only-from-context instruction) → LLM → output
parser. Rewriting precedes retrieval (the retriever should see the expanded query);
the parser is last (it consumes model output).
**Why not the alternatives:** LLM before retriever = generation without grounding;
parser before LLM = type error; retriever after the prompt template = the template has
no context to merge; "make it an agent" = dynamic routing for a path that never varies.

---

## Scenario 5 — Tool ordering with an irreversible action [MUST KNOW]

A telecom builds an agent for account-service requests, e.g. "my plan is too
expensive, fix it." Tools: `get_account(account_id)`, `get_eligible_plans(tier)`,
`search_retention_policies(query)`, `change_plan(account_id, plan_id)`. Compliance
requires that no plan change occur without the customer's explicit confirmation.

**Buried constraint:** `change_plan` is an account-mutating, compliance-gated action.
**Solve:** `get_account` → `get_eligible_plans` (depends on tier from step 1) →
`search_retention_policies` (grounding for the recommendation) → present recommendation
→ **confirmation gate** → `change_plan` LAST.
**Why not the alternatives:** any order invoking `change_plan` before confirmation
violates the stated compliance gate; `get_eligible_plans` before `get_account` breaks
the data dependency (no tier yet); retrieval first wastes an unscoped search; a single
"handle_plan_change" mega-tool removes the gate and the audit trail.
**Decision rule:** dependencies dictate order; irreversible actions last, behind the gate.

---

## Scenario 6 — Agent Bricks selection [MUST KNOW]

A procurement group has 60,000 supplier PDFs in a UC volume. They need
`{supplier, renewal_date, payment_terms, auto_renew_flag}` for every contract in a
Delta table feeding a renewal dashboard. The group has no ML engineers and wants
results this quarter.

**Buried constraint:** docs → structured table, "no ML engineers".
**Solve:** **Agent Bricks Information Extraction** — define the JSON schema (enum for
`auto_renew_flag`), point at the volume, get one row per document.
**Why not the alternatives:** Knowledge Assistant = Q&A shape, not table-building;
custom Agent Framework = maximal engineering against a no-engineers constraint;
Custom LLM = text-task specialization, not doc→table; Genie = queries structure that
doesn't exist yet.

---

## Scenario 7 — Bricks vs custom Agent Framework [MUST KNOW]

A bank's fraud-operations team has a working LangGraph agent that calls two internal
REST services (case-management, transaction-risk) and requires a human analyst to
approve any account freeze. They now want Databricks-managed deployment, tracing, and
evaluation.

**Buried constraint:** existing LangGraph code + custom REST tools + human approval
gate — three things outside any Brick's declarative surface.
**Solve:** wrap in MLflow **ResponsesAgent** (Agent Framework) → `log_model` with
declared `resources` → register to UC → `databricks.agents.deploy()` (endpoint +
Review App + tracing + inference tables).
**Why not the alternatives:** Knowledge Assistant/IE — wrong task shapes; Multi-Agent
Supervisor — orchestrates existing endpoints, doesn't host arbitrary code or approval
logic; "rebuild in AI Playground" — prototyping surface, not deployment; ChatModel —
deprecated interface (currency trap).

---

## Scenario 8 — Multi-agent vs single agent [MUST KNOW]

A CRO wants one internal assistant where sellers ask both "what were EMEA renewals
last quarter?" (governed metrics tables) and "what does our standard MSA say about
data residency?" (legal document library). A Genie space over the sales tables and a
Knowledge Assistant over the legal docs already exist. Minimal new engineering is
expected.

**Buried constraint:** two *existing* specialized assets + one front door + minimal
engineering.
**Solve:** **Multi-Agent Supervisor** with the Genie space and the Knowledge Assistant
as subagents; write crisp routing descriptions for each; remember end users need
explicit permission on each subagent.
**Why not the alternatives:** one mega-RAG index — structured aggregations can't be
answered from embedded documents; a custom LangGraph supervisor — real option but loses
on "minimal engineering" when MAS covers delegation + synthesis; making users pick the
right bot themselves — fails the "one assistant" requirement.
**Flip check:** if the scenario had only ONE domain, the supervisor is pure overhead —
single specialized agent wins.

---

## Scenario 9 — Hard mode: multi-objective (A–D style) [SHOULD KNOW]

A healthcare network wants: (a) clinicians to query care-protocol PDFs with citations,
(b) operations to get bed-utilization numbers from governed tables in natural language,
(c) a nightly job turning discharge summaries into a structured quality-metrics table,
(d) everything auditable and permission-aware, minimal custom code.

**Solve — decompose into contracts, one architecture each:**
- (a) doc Q&A + citations → **Knowledge Assistant**;
- (b) NL over governed tables → **Genie space**;
- (c) docs → structured rows, batch → **Information Extraction** (or `ai_extract` in the
  pipeline);
- (d) one front door if later required → **Multi-Agent Supervisor** over (a)+(b);
  audit/permissions ride UC + per-subagent grants throughout.
**Why not one custom multi-tool agent for everything:** violates "minimal custom code";
re-implements three managed patterns; couples three lifecycles into one deployment and
concentrates permission scope instead of inheriting per-asset UC governance.
**Meta-rule:** multi-objective scenarios are solved by decomposition into I/O
contracts — each contract lands on its own rung; resist the one-big-agent answer.
