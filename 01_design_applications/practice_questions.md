# Domain 1 Practice Questions — active recall block

Answer everything before scrolling past the `---` separator. Every answer carries a
one-line decision rule — the rule is what you're actually memorizing.

## Part A — Rapid fire (10)

1. Long ticket thread in, one-sentence gist out — which model task?
2. Which model task returns a label from a set YOU defined at design time?
3. Fast first-stage semantic candidate retrieval vs reordering the retrieved top-k —
   name the two tasks in order.
4. The strongest *prompt-layer* lever for output format compliance?
5. In a RAG chain, does the retriever come before or after the prompt template?
6. Which Agent Brick turns a UC volume of contracts into one structured row per
   document?
7. Which Agent Brick is the answer when questions span an existing Genie space AND an
   existing Knowledge Assistant?
8. Maximum number of subagents in a Multi-Agent Supervisor?
9. Current recommended MLflow authoring interface for custom agents (and the
   deprecated one it replaced)?
10. An agent's tools include one that writes to a customer account. Where does it go in
    the order?

## Part B — Scenario (5)

11. A logistics firm's assistant answers "what's your damaged-goods policy?" perfectly
    but fails "where is MY shipment 8842-A?" The team wants to add more policy PDFs to
    the vector index. Right or wrong, and what's the correct design?

12. A team needs every earnings-call transcript condensed to five bullet points,
    written to a Delta column, 4,000 transcripts per quarter, no interactive users.
    Which architecture rung and which Databricks surface?

13. An engineer must design a prompt so a support-macro generator always outputs
    `{title, body, tags[]}` with no prose. Name two prompt techniques you'd combine,
    and the non-prompt option that's stronger than both.

14. A retail company wants "one assistant" for store managers: inventory levels
    (governed tables), HR policy questions (document library), and filing a
    maintenance ticket (internal API). Sketch the architecture and name which piece
    CANNOT be a Brick.

15. A team building a compliance-review agent insists on LangGraph because their
    control flow includes a retry loop and a mandatory human sign-off before filing.
    Bricks or Agent Framework — and what four things does `agents.deploy()` give them
    on top of the endpoint?

## Part C — Choose A or B (3)

16. **A:** Knowledge Assistant. **B:** Information Extraction.
    The requirement: "auditors must be able to ask ad-hoc questions about any clause in
    our vendor agreements, with citations."

17. **A:** Fixed chain with a router step. **B:** Tool-using agent.
    The requirement: "every request goes through the same steps: detect language,
    translate to English, classify into one of 9 queues."

18. **A:** Fine-tune a Custom LLM on current product prices. **B:** Give the agent a
    price-lookup tool over the pricing table.
    The requirement: "the assistant must always quote today's price."

## Part D — Why is this wrong? (3)

19. "Our RAG app can't answer questions about row-level sales totals, so we'll embed
    the sales fact table's rows as documents in the vector index."

20. "To guarantee the model outputs valid JSON, we set temperature to 1.2 so it can
    explore until it finds the right format."

21. "We chose Multi-Agent Supervisor to wrap our single Knowledge Assistant, so we're
    future-proofed if we ever add more agents."

## Part E — Architecture scenario (1)

22. A global insurer wants an internal "Underwriter Copilot": (a) Q&A with citations
    over 200k underwriting-manual PDFs updated monthly; (b) per-policy facts ("what's
    the retention on policy P-9931?") from governed tables; (c) drafting a
    risk-summary memo per submission in the house format; (d) a single chat entry
    point; (e) minimal custom code, per-user permissions enforced end to end.
    Design it: name each component, the rung it sits on, the tool/subagent ordering
    considerations, and the one place custom code might still appear.

---

# Answers

## Part A

1. **Summarization.** — Long → short faithful text = summarization; pick the most
   specific category, never the "generation" umbrella (official Q5).
2. **Classification.** — Your taxonomy in, one label out; extraction returns document
   content, not your labels.
3. **Embedding, then reranking.** — Embedding is the cheap first stage over millions;
   reranking is the expensive second stage over the top-k only.
4. **Few-shot exemplars in the exact target format.** — Models imitate demonstrated
   shape better than described shape (schema-in-prompt is second; enforcement is
   stronger but not prompt-layer).
5. **Before.** — The template merges question + retrieved context; retrieval must
   produce that context first (type-check the chain).
6. **Information Extraction.** — Docs → schema → one structured row per document
   (built on `ai_extract`).
7. **Multi-Agent Supervisor.** — Existing specialized assets + one front door =
   supervisor delegation + synthesis.
8. **50.** — And end users need explicit permission on each subagent.
9. **ResponsesAgent; ChatModel is deprecated** (ChatAgent was the intermediate
   generation). — Any answer built on ChatModel is a currency trap.
10. **Last, behind a confirmation/approval gate.** — Irreversible actions come after
    all gathering and validation, gated when risk is mentioned.

## Part B

11. **Wrong.** Shipment 8842-A is a per-entity keyed fact — add a **structured lookup
    tool** (UC function/API by shipment ID, or Genie over the shipments tables), keep
    RAG for policy text. — Value keyed by an ID → table/tool lookup, never more
    documents (official Q2).
12. **Rung 1 (prompt-only task) at batch scale → `ai_query()` / `ai_summarize` over the
    Delta table.** No app, no agent, no retrieval. — Machine consumer + batch + no
    interaction = AI Functions batch inference, not a serving app.
13. **Schema-in-prompt + few-shot bare-JSON exemplars** (plus "output only the JSON
    object"); stronger still: **structured-output enforcement** (responseFormat /
    AI Functions structured output). — Prompting elicits, enforcement guarantees;
    escalate when output is machine-parsed.
14. **Multi-Agent Supervisor** front door → **Genie space** (inventory tables) +
    **Knowledge Assistant** (HR docs) + **custom agent/UC-function tool for the
    maintenance-ticket API** — the internal write-API tool is the piece no Brick
    provides. — Bricks for named patterns; custom code only where a hard requirement
    (custom action API) exceeds them.
15. **Agent Framework.** LangGraph + custom control flow + human gate exceed Bricks.
    `agents.deploy()` adds: Model Serving endpoint w/ short-lived resource
    credentials, **Review App**, **real-time MLflow tracing**, **inference tables**
    (+ production monitoring). — Existing framework code → wrap in ResponsesAgent and
    deploy; never rebuild into a Brick.

## Part C

16. **A — Knowledge Assistant.** "Ask ad-hoc questions… with citations" is Q&A shape;
    IE would build a table, not answer questions. — Choose by output shape: answers vs
    rows.
17. **A — Fixed chain.** The steps are identical and enumerable per request; a router
    over 9 known queues is still deterministic wiring. — Path known at design time →
    chain; agents are for paths that vary per request.
18. **B — Lookup tool.** Prices are volatile keyed facts; weights go stale the day
    they're trained. — Never fine-tune volatile facts; tools/tables own freshness.
19. **Wrong because tabular aggregations aren't a semantic-retrieval problem:**
    embedding rows can't compute totals, and nearest-neighbor search returns similar
    rows, not sums. Correct: **Genie space / SQL tool** over the fact table. —
    Structured questions → structured access (NL-to-SQL), not more embeddings.
20. **Wrong because format compliance needs LESS entropy, not more:** high temperature
    widens the output distribution and increases malformed outputs. Correct: low
    temperature + schema/few-shot, or structured-output enforcement. — Reliability
    problems are never solved by adding randomness.
21. **Wrong because a supervisor over one subagent is pure overhead:** an extra routing
    hop, extra permissions surface, nothing to delegate or synthesize. Add MAS when the
    second specialist actually exists. — Don't buy orchestration before there's
    anything to orchestrate (YAGNI applies to agents).

## Part E

22. **Design:**
    - (a) **Knowledge Assistant** over the manuals volume (rung 5; monthly updates =
      re-sync, citations built in).
    - (b) **Genie space** over the policy tables (structured keyed facts — never the
      vector index).
    - (c) Memo drafting = **generation with format elicitation**: prompt template in
      the house format (few-shot + schema), served via FMAPI — rungs 1–2; a Custom LLM
      only if prompting proves insufficient for the house style.
    - (d) **Multi-Agent Supervisor** as the single entry point over (a)+(b)+(c)
      endpoints (rung 7), with crisp routing descriptions.
    - (e) Per-user enforcement: users need explicit permission on each subagent; UC
      governs tables/volumes; OBO where per-user data access matters.
    - **Ordering consideration:** for a submission memo, the supervisor should gather
      structured policy facts (Genie) and manual guidance (KA) BEFORE invoking the
      drafting step — gather → ground → generate; no action tools here, so no gate
      needed.
    - **Where custom code might appear:** only if the memo step needs bespoke
      multi-step logic or an internal filing API — then a small ResponsesAgent
      endpoint slots in as one more subagent.
    — Decompose multi-objective scenarios into per-contract architectures; managed
    pieces everywhere a named pattern fits, custom code only at proven gaps.
