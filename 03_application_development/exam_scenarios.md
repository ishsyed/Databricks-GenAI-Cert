# Domain 3 — Worked Exam Scenarios

Eight multi-constraint scenarios in exam voice. Method every time: (1) find the buried
decisive constraint, (2) eliminate options that violate it, (3) pick the cheapest/most
managed survivor. Distractors are labeled with the trap they represent.

---

## Scenario 1 — Embedding model under a latency budget (Q4 pattern)

A retrieval app chunks documents at a maximum of 400 tokens. P95 end-to-end latency is
the top SLO; retrieval quality is currently acceptable. The team must choose an
embedding model:

- A. ctx 512, 0.3 GB, 384 dims
- B. ctx 512, 1.2 GB, 1024 dims
- C. ctx 8192, 7 GB, 1024 dims
- D. ctx 32768, 14 GB, 4096 dims

**Decisive constraint:** "latency is the top SLO; quality currently acceptable" +
"max 400 tokens".

**Solve:** Sufficiency check: all four cover 400 tokens — context never disqualifies
here. So the optimization priority decides: smallest model, fewest dims → **A**.
B pays 3× dims of storage + slower ANN for quality nobody asked for; C/D pay model size
(query-time embedding latency) and, for D, 10× vector storage. If the chunk max had been
900 tokens, A and B would be *eliminated* (truncation) and C would win — run sufficiency
first, then minimize.

**Reusable rule:** ctx ≥ chunk is a filter, not a ranking; after the filter, smallest wins
unless quality is explicitly the priority.

---

## Scenario 2 — The JSON that keeps breaking

An extraction service prompts an LLM to return `{vendor, amount, due_date}` as JSON.
Prompt says "Return only valid JSON." About 4% of responses wrap the JSON in prose or
emit trailing commas, crashing the downstream parser. The team wants the failure rate at
zero with minimal added latency.

**Decisive constraint:** "at zero" — a hard output contract.

**Solve:** Prompt instructions are soft; 4% → 1% is achievable with better prompting,
but *zero* requires enforcement: **structured output** (schema-constrained generation /
`with_structured_output`-style binding to a Pydantic/JSON schema), so the decoder cannot
emit anything but a valid instance. This is also the "structured outputs as a guardrail"
objective: the schema protects the downstream system from injection via free text.

**Traps:** "Add more few-shot JSON examples" (soft, asymptotic, never zero); "retry loop
with a validator" (works but adds latency and still needs the schema — the question said
minimal latency); "regex-extract the JSON block" (fragile parsing of what shouldn't be
free text at all); "fine-tune on JSON outputs" (cost and delay for a decoding-level
feature).

---

## Scenario 3 — Deployed agent can't reach its index

An agent works in the author's notebook. Deployed via `databricks.agents.deploy()`, it
returns 403 errors calling its Vector Search index. Security forbids long-lived tokens.

**Decisive constraint:** works-in-notebook vs fails-in-serving + "no long-lived tokens".

**Solve:** In the notebook, calls ride the developer's identity. The serving endpoint has
credentials **only for resources declared at logging time**. Fix: re-log with
`resources=[DatabricksVectorSearchIndex(index_name=...), DatabricksServingEndpoint(...)]`
in `mlflow.pyfunc.log_model`, re-register, redeploy — Databricks then issues automatic
short-lived, auto-rotated credentials.

**Traps:** PAT in an environment variable (the forbidden long-lived token — the always-
wrong option); granting the index to all workspace users (over-permissioning); "increase
endpoint compute" (403 ≠ capacity); switching to ChatAgent (interface is irrelevant to
auth).

**Extension:** if the requirement were "each user may only retrieve documents *they* can
access" → `AuthPolicy` with a `UserAuthPolicy` (OBO) and `ModelServingUserCredentials`
inside `predict` — app-level identity would over-expose.

---

## Scenario 4 — One agent or three?

A support assistant needs to: search product manuals (RAG), fetch a customer's open
tickets by id (UC function), and check order status by id (UC function). One team owns
all of it. An architect proposes a supervisor agent routing to three specialist agents.

**Decisive constraint:** one domain, one team, two of the three "capabilities" are keyed
lookups.

**Solve:** **Single tool-calling agent** with a retriever tool + two UC-function tools.
Ticket/order lookups are *tools*, not agents — they involve no reasoning domain of their
own. A supervisor adds an LLM hop (latency, cost), a misrouting failure mode, and triple
the evaluation surface for zero isolation benefit.

**When the multi-agent answer flips correct:** distinct knowledge domains with separate
owners/permissions (e.g., finance tables via Genie + HR docs via Knowledge Assistant), or
composing agents that already exist as endpoints — then supervisor (managed: Agent Bricks
Multi-Agent Supervisor for "least code").

**Traps:** "supervisor because the request types differ" (tool choice ≠ domain
separation); "fine-tune one model on manuals + tickets" (volatile keyed facts in weights —
Q2 trap); "put tickets and orders into the vector index" (structured lookups via semantic
search).

---

## Scenario 5 — Mixed structured/unstructured revenue assistant

Executives ask one assistant questions like "What were EMEA Q3 bookings vs plan, and what
were the top churn reasons in customer calls?" Bookings live in governed UC tables;
churn reasons live in call transcripts. Requirement: minimal custom code; per-user data
permissions must hold.

**Decisive constraints:** structured AND unstructured in one query; "minimal custom code";
per-user permissions.

**Solve:** **Agent Bricks Multi-Agent Supervisor** with a **Genie space** (tables, NL→SQL,
UC-governed) and a **Knowledge Assistant** (transcripts, RAG with citations) as subagents.
Supervisor decomposes, routes each clause, synthesizes. Per-user permissions: end users
need explicit permission on each subagent; Genie queries run under an identity that UC
checks against the tables.

**Traps:** single vector index over transcripts + exported table CSVs (semantic search
doing arithmetic; stale, ungoverned — the classic); custom LangGraph supervisor (violates
minimal-code when managed covers it); Genie alone (cannot read transcripts); Knowledge
Assistant alone (cannot compute bookings).

---

## Scenario 6 — "The bot leaked an email address"

A deployed RAG endpoint over CRM notes occasionally includes customer emails/phones in
answers. Compliance: personal data must never reach end users; the team cannot modify
the application code this sprint; users must still get answers.

**Decisive constraints:** platform-level ("cannot modify code"), "must never", but
"still get answers".

**Solve:** **AI Gateway PII detection in MASK mode** on the serving endpoint (output
guardrail): detected PII is redacted, the answer still flows, no code change.
Block mode would reject entire responses/requests — violates "still get answers". Note
the documented limits: output guardrails don't cover streaming or embedding endpoints.

**Traps:** system-prompt instruction (soft; injectable; can't "never"); fine-tuning
(doesn't remove PII arriving in retrieved context); UC column masks on the source table
(right long-term data-layer control, but it's a pipeline/code-adjacent change and doesn't
catch PII already in the index — gateway is the immediate serving-layer answer);
custom regex middleware (that *is* a code change, and weaker than the managed detector).

---

## Scenario 7 — Which model won? (metrics table)

Four candidates evaluated with `mlflow.genai.evaluate` on the same dataset. Requirement:
maximize correctness subject to P95 latency < 2 s and cost ≤ $0.01/request.

| Model | Correctness | P95 latency | Cost/req |
|---|---|---|---|
| A (8B) | 0.81 | 0.9 s | $0.002 |
| B (70B) | 0.89 | 1.7 s | $0.008 |
| C (405B) | 0.91 | 3.4 s | $0.03 |
| D (GPT-class external) | 0.90 | 1.9 s | $0.02 |

**Solve:** Constraints filter: C fails latency and cost; D fails cost. Then rank
survivors by the objective: B (0.89) > A (0.81) → **B**. The 0.91 model is bait —
"best metric, violated constraint" is the standard distractor. If the question had said
"cost is the only priority and 0.80 correctness is acceptable" → A.

**Reusable rule:** constraints eliminate, objectives rank — in that order, always.

---

## Scenario 8 — From vibe-check to production quality loop

A team hand-reviews ~20 responses before each release ("looks good"), ships, and learns
about regressions from user complaints. Design the quality lifecycle they should have.

**Solve (the intended full-loop answer):**
1. Codify the hand-review criteria into scorers: built-in judges (RelevanceToQuery,
   RetrievalGroundedness, Safety) + `Guidelines()` for house style; SME-labeled
   `expectations` enable Correctness on a curated eval dataset (UC table via
   `mlflow.genai.datasets`).
2. **Evaluation phase (gate):** `mlflow.genai.evaluate(data, predict_fn, scorers)` on
   every candidate; promotion requires beating the bar — pre-deployment, curated data.
3. **Monitoring phase (alert):** register the *same* scorers with
   `ScorerSamplingConfig(sample_rate=...)` on live traces (Safety near 1.0, expensive
   judges sampled low); Correctness stays out — no ground truth in live traffic.
4. Close the loop: failing production traces (`mlflow.search_traces`) →
   `merge_records` into the eval dataset → next version must pass the expanded gate.

**Traps:** "run evaluate() on live traffic nightly" (wrong phase tool); "monitor with
Correctness" (needs expectations); "more thorough manual review" (doesn't scale, not a
system); "LLM judge as source of truth without rubric/calibration" (Q10 trap).
