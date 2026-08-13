# Domain 5 Decision Guide — Governance

The whole domain compresses into four tables. Read the scenario, find the buried
constraint, and let the table pick the layer.

---

## Table 1 — The 5-layer mitigation model (master table) [MUST KNOW]

| Layer | Acts on | Databricks control | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|---|---|
| 1. Input mitigation | User request, pre-model | AI Gateway input guardrails (Safety, PII); input validation code | Threat arrives *in the request* (injection, abusive prompts, inbound PII) | Problem is in your own data | Per-request cost; false positives | "users submit…", "malicious prompts", "before it reaches the model" |
| 2. Source-data mitigation | Documents/tables at rest | Redaction in ingestion pipeline; UC column masks/row filters; ABAC; exclusion | You own the data; problem is separable; want everything downstream clean | Data can't be modified; some users need the raw values via the same path | One-time, lossy for all; re-ingest on rule change | "in the source documents", "before indexing", "all consumers" |
| 3. Retrieval filtering | Chunks at query time | Vector Search metadata `filters`; per-user filter values | Some principals may see the content, others not; corpus must stay whole | Content should exist for nobody (then clean/exclude) | Sensitive text still in index — misconfig away from leak | "only the X team should retrieve…", "depending on the user" |
| 4. Output guardrails | Model response | AI Gateway output guardrails (Safety, PII Mask/Block); post-processing | Model may *generate* the problem; data not modifiable; last line of defence | Sole control for data you could have cleaned upstream | Per-query latency/cost; a miss ships to the user | "responses must never contain…", "even if the model produces…" |
| 5. Access control | Who can call what | UC GRANTs, endpoint permissions, `resources=` scoping, on-behalf-of-user | Question is *who*, not *what content*; limiting injection blast radius | The authorized users themselves must be protected from the content | Coarse: allow/deny, doesn't transform | "only the finance group", "least privilege", "shouldn't be able to access" |

**Master rule:** locate WHERE the risk manifests (request / stored data / specific
audiences / response / identity) — that IS the layer. Distractors are real controls at
the wrong layer.

---

## Table 2 — Masking placement: AI Gateway PII vs UC masks/ABAC [MUST KNOW]

| | AI Gateway PII detection (serving layer) | UC column masks / row filters (data layer) | ABAC policies (data layer, at scale) |
|---|---|---|---|
| Governs | Endpoint requests & responses | Every UC read of the table | Every UC read, across all tagged tables |
| Identity-aware? | Configured per endpoint (modes None/Block/Mask) | Yes — mask logic branches on caller (`is_account_group_member`) | Yes — plus auto-applies via governed tags |
| Catches model-hallucinated / user-typed PII? | **Yes** (inspects traffic) | No (only table reads) | No |
| Protects notebooks/dashboards/ad-hoc SQL? | No (serving path only) | **Yes** | **Yes** |
| Setup | Endpoint config toggle, no code | Per-column DDL + mask UDF | One policy per tag, catalog/schema scope |
| USE WHEN | "responses must never contain PII", "any caller of the endpoint", "can't touch the pipeline", "least overhead" on serving path | "different users see different values", "all consumers of the table" | Same, plus "hundreds of tables", "consistently as new tables arrive" |
| AVOID WHEN | Non-serving consumers are in scope; embeddings/streaming output (unsupported) | Scale makes per-table DDL impractical (→ ABAC); risk is model-generated text | Fine-grained one-off logic on a single table |
| KEY TRADE-OFF | Universal on traffic, blind to data plane | Airtight on data plane, blind to traffic | Scale + consistency vs per-table precision |
| EXAM CLUE | "chatbot's answers", "endpoint", "Mask/Block" | "table", "analysts vs support", "query-time" | "at scale", "tags", "every table with PII" |

**PII mode rule:** must-not-process-at-all → **Block**; stay-useful-but-redact → **Mask**;
and remember: **output guardrails unsupported for embeddings models and streaming**.

---

## Table 3 — Malicious-input guardrail selection [MUST KNOW]

| Control | Defends against | USE WHEN | WHY IT'S NEVER "system prompt instructions" |
|---|---|---|---|
| AI Gateway Safety filter | Harmful/unsafe content in or out | Managed, zero-code screening asked for; jailbreak *content* | Deterministic infrastructure beats polite requests to the model |
| Input validation (length/type/format/allow-list) | Malformed & oversized adversarial input; injection via free-text fields that should be structured | Inputs have a known legitimate shape | Validation rejects before any model judgement is involved |
| Prompt hardening (delimit untrusted data, instruction/data separation) | Casual injection | Always do it — but it's the *supporting* answer, not the correct one when a deterministic option is listed | It reduces, never eliminates, compliance with injected instructions |
| **Tool restriction / least privilege** (UC grants, `resources=` at log time, on-behalf-of-user) | The *consequences* of any successful injection | "limit the impact/damage", "agent could be tricked into calling…", per-user data boundaries | The injection can succeed at persuasion and still be powerless |
| Output guardrails | Whatever got through | Backstop; harmful generations | Catches model output regardless of what caused it |

**Blast-radius rule:** "detect/filter the attack" → Gateway + validation.
"Limit what a successful attack can DO" → least privilege / tool restriction.
On-behalf-of-user = no user can inject past their own permissions.

---

## Table 4 — Problematic source text: pick the alternative [MUST KNOW]

Ask in order:

1. **Is the provenance legally tainted** (unlicensed, ToS-violating scrape, copyrighted
   without rights)? → **Exclude / substitute a licensed source.** No filter launders it.
2. **Can you modify (or derive a copy of) the data, and is the problem separable?** →
   **Clean/redact at source** in the ingestion pipeline; index the clean derivative.
3. **Do *some* principals legitimately need the problematic content?** → **Retrieval
   filtering** via index metadata (identity-aware), corpus stays whole.
4. **Is the data unmodifiable, or is the risk model-generated?** → **Output guardrail**
   (Gateway Safety/PII Mask) — also always acceptable as the *additional* backstop.

| Alternative | Cost profile | Residual risk | EXAM CLUE |
|---|---|---|---|
| Exclude source | Lose the content's value | None from that source | "scraped", "no license", "terms of service" |
| Clean at source | One-time pipeline work; re-ingest on change | Cleaning misses | "before indexing", "the copy used for RAG" |
| Retrieval filter | Tagging + filter config | Text still in index | "except the compliance team", "per-user" |
| Output guardrail | Every query, forever | A miss reaches the user | "cannot modify the documents", "even hallucinated" |

---

## Table 5 — Licensing red flags [MUST KNOW]

| Signal in scenario | Concern | Correct posture |
|---|---|---|
| "scraped from a website" | ToS violation; copyright; unvetted PII | Check ToS + license; prefer licensed/API source; exclude if unresolved |
| "publicly available" | Access ≠ license | Same checks — public visibility grants nothing |
| "CC BY-SA / share-alike" | Derivative/attribution obligations | Verify obligations compatible with a commercial product |
| "non-commercial / research license" | Product is commercial | Excluded; obtain commercial license |
| "vendor documentation / partner data" | Contract scope | Use only within contract; check redistribution to *your* users |
| "customer support tickets" | Personal data (GDPR/CCPA); consent/DPA scope | Redact PII at source; honour deletion (index re-sync) |
| RAG serves text verbatim | Redistribution, stronger than training use | Rights must cover *serving excerpts to users* |

**Rule:** legal problems get legal remedies (license, exclude, substitute); technical
filters fix technical problems only.

---

## If you only remember five lines

1. Where the risk manifests = which layer. Traffic → Gateway; data at rest → UC masks/ABAC.
2. Only Correct layer answers survive; every distractor is a real control, wrong layer.
3. "Limit the damage" → least privilege/tool restriction, not better detection.
4. System-prompt pleading is never the answer when a deterministic control is on the list.
5. Public ≠ licensed; tainted provenance → exclude, don't filter.
