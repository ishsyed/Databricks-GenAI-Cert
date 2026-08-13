# Domain 5 Exam Scenarios — worked, in exam voice

Each scenario is written the way the exam writes it: one decisive constraint buried
mid-paragraph. The solve shows the constraint-first method.

---

## Scenario 1 — PII in a customer-facing chatbot (masking placement)

> A retail company serves a customer-support chatbot from a Mosaic AI Model Serving
> endpoint backed by a RAG chain over order-history documents. Compliance requires that
> **responses never display full credit-card numbers, whether the number came from a
> retrieved document or was typed by the customer**. The data engineering team is at
> capacity this quarter and cannot modify the ingestion pipeline. Which solution meets the
> requirement with the least operational overhead?

**Find the constraint.** Two of them: "whether retrieved **or typed by the customer**"
(so a data-layer fix can't be sufficient — typed PII never touches the tables) and
"cannot modify the ingestion pipeline" + "least operational overhead".

**Solve.** Traffic-level risk → serving layer → **enable AI Gateway PII detection in Mask
mode on the endpoint (input and output)**. Endpoint config, no code, covers both PII paths.

**Why each wrong answer is wrong.**
- *UC column masks on the order tables* — real control, wrong layer: does nothing about
  customer-typed numbers, and the team can't touch the pipeline anyway.
- *Re-ingest redacted documents* — violates the frozen-pipeline constraint and still
  misses typed PII.
- *System prompt: "never show card numbers"* — probabilistic instruction, not a guardrail.
- *Restrict endpoint access to support staff* — layer 5 answers *who*, not *what content*.

**Reusable rule.** PII that can arrive in *traffic* (typed or generated) can only be
caught at the serving layer → AI Gateway guardrails.

---

## Scenario 2 — Same table, different eyes (data-layer masking at scale)

> A healthcare provider's lakehouse has ~400 Delta tables containing patient identifiers.
> BI dashboards, ad-hoc notebooks, and a RAG ingestion job all read these tables. Policy:
> the `clinical_admin` group sees real identifiers; **every other principal — human or
> service — must see masked values**, and the control must **apply automatically as new
> tables with patient data are created**. What should the team implement?

**Find the constraint.** "Every other principal, human or service" (all consumers → data
layer, not serving layer) + "automatically as new tables are created" (scale → ABAC).

**Solve.** **ABAC: governed tags on identifier columns + a catalog-level masking policy**
keyed on group membership. The RAG service principal reads masked values, so the index is
clean by construction; dashboards and notebooks are covered by the same single control.

**Why each wrong answer is wrong.**
- *AI Gateway PII masking* — serving path only; dashboards and notebooks bypass it.
- *Per-table column-mask DDL* — correct mechanism, fails "automatically for new tables"
  and is 400 tables of toil; ABAC is the at-scale form.
- *Maintain redacted copies of all tables* — storage forked, sync burden, originals still
  readable unless permissions are also fixed (a second, unstated control).

**Reusable rule.** "All consumers + identity-dependent + at scale/automatic" → ABAC with
governed tags. Gateway can't see non-serving reads.

---

## Scenario 3 — The pasted-document injection (blast radius)

> An internal agent lets employees paste vendor contracts for analysis. The agent has UC
> function tools for querying a pricing table and for filing procurement tickets. Security
> review flags that a pasted document could contain **hidden instructions causing the agent
> to file fraudulent tickets or exfiltrate pricing data**. The team already delimits pasted
> content as untrusted data in the prompt. Which additional control **most directly limits
> the impact** of such an attack?

**Find the constraint.** "Most directly limits the **impact**" — not "detects", not
"prevents the attempt". Blast radius, not detection.

**Solve.** **Least privilege on the agent's tools and identity** — grant the agent (or run
on-behalf-of-user so it's capped at the employee's own rights) only the minimum: e.g.
read-only on the pricing views actually needed, and require human confirmation for the
ticket-filing action. A successful injection then has nothing worth hijacking.

**Why each wrong answer is wrong.**
- *Stronger system-prompt warnings* — already doing prompt hardening; more pleading is
  still probabilistic.
- *Gateway safety filter* — screens harmful *content*; a fraudulent-but-polite ticket
  request isn't "unsafe text".
- *Block documents containing the phrase "ignore previous instructions"* — trivially
  bypassed phrasing blacklist; attackers rephrase.

**Reusable rule.** "Limit impact/damage of injection" → restrict tools & permissions
(least privilege / on-behalf-of-user), because it works even when detection fails.

---

## Scenario 4 — Gold in a dirty corpus (source-text alternatives)

> A developer-tools company wants its public community forum in the support assistant's
> corpus. The forum content is high-value, but a minority of posts contain harassment and
> personal information posted in anger. The **raw forum archive must be preserved
> unaltered for the trust-and-safety team's investigations**. Choose the best mitigation.

**Find the constraint.** "Raw archive preserved unaltered" — you cannot clean in place; but
nothing stops a *derived* clean table. Harassment/PII is separable from the useful posts.

**Solve.** **Clean at source, on a derivative:** ingestion pipeline writes a redacted/
filtered copy (PII stripped, flagged-abusive posts dropped) to a new Delta table; the
Vector Search index syncs from the clean copy. Raw archive untouched; T&S keeps access via
UC permissions on the original.

**Why each wrong answer is wrong.**
- *Index the raw forum and rely on output guardrails* — leaves PII/harassment in the
  index as the only line of defence for content you could have cleaned; guardrail misses
  ship to customers.
- *Exclude the forum entirely* — over-correction; the scenario states the content is
  high-value and the problem is separable.
- *Edit the archive in place to remove bad posts* — violates the preservation constraint.

**Reusable rule.** "Originals must stay intact" + separable problem → redacted derivative
table feeds the index. Exclusion is for legally tainted or inseparably bad sources.

---

## Scenario 5 — The tempting scrape (licensing)

> To bootstrap a paid coding assistant, a startup engineer proposes scraping a popular
> competitor's documentation site and a Q&A forum whose terms of service prohibit
> automated collection. "It's all publicly viewable," he argues, "and we'll strip any
> personal data before indexing." As the reviewing engineer, what is the primary issue?

**Find the constraint.** "Paid product" + "ToS prohibit automated collection" +
copyrighted docs. The PII-stripping offer is a decoy solving a *different* risk.

**Solve.** **Legal/licensing: public visibility is not a license.** The docs are
copyrighted (and RAG will *serve excerpts* — redistribution), and scraping the forum
breaches its ToS. Correct posture: exclude, seek a licensed source/API, or obtain rights.

**Why each wrong answer is wrong.**
- *"Acceptable once PII is stripped"* — PII redaction cures the privacy sub-risk only;
  copyright/ToS taint remains.
- *"Acceptable with attribution in responses"* — attribution is not a license for
  commercial redistribution.
- *"The main concern is embedding cost/quality"* — engineering concerns are secondary to
  a legal blocker; the exam wants you to spot that filters don't launder provenance.

**Reusable rule.** Tainted provenance → exclusion/licensing, never a technical filter.
"Publicly available" is the trap phrase, not a permission.

---

## Scenario 6 — Block or Mask? (guardrail mode selection)

> A financial-services firm exposes an internal LLM endpoint to several apps via AI
> Gateway. Requirement A: **prompts containing customer account numbers must not be
> processed at all** (they would otherwise persist into logs and inference tables).
> Requirement B: **model responses should remain useful but must redact any account
> number the model produces**. Configure the guardrails.

**Solve.** Directional configuration: **PII detection = Block on input** (zero-tolerance:
reject the request before processing/logging), **PII detection = Mask on output** (keep
the response, redact values). Remember the documented limitation: output guardrails don't
apply to embeddings endpoints or streaming responses — if the app streams, it can't rely
on output masking.

**Why each wrong answer is wrong.**
- *Mask on input* — the request is still processed and logged; requirement A says "not
  processed at all" → Block.
- *Block on output* — kills useful responses entirely; requirement B says "remain useful".
- *Safety filter* — targets harmful content, not PII; different toggle.

**Reusable rule.** "Must not be processed/reach the model" → Block. "Stay useful but
never expose values" → Mask. Input vs output are configured independently.
