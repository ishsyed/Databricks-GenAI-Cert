# Domain 5 Cheatsheet — Governance (one page)

## The 5 layers — risk location picks the layer
| Risk manifests in… | Layer | Databricks control |
|---|---|---|
| The request | Input mitigation | Gateway guardrails (Safety, PII) on input; validation |
| Data at rest | Source mitigation | Redact in ingestion; UC column masks/row filters; ABAC; exclude |
| Who may retrieve what | Retrieval filtering | Vector Search metadata filters (identity-aware) |
| The response (incl. hallucinated) | Output guardrails | Gateway Safety/PII on output; post-processing |
| Who can call what | Access control | UC GRANTs, endpoint perms, `resources=`, on-behalf-of-user |

## AI Gateway guardrails (serving layer)
- **Safety** toggle: blocks harmful/unsafe content.
- **PII detection**: **None / Block / Mask**, input AND output, configured per endpoint.
  - "Must not be processed at all" → **Block**. "Stay useful, redact values" → **Mask**.
- ⚠ Output guardrails **NOT supported for embeddings models or streaming**.
- No code, no redeploy — endpoint configuration; covers every caller of the endpoint.

## UC masking (data layer)
- **Column mask** = SQL UDF on a column, identity-aware (`is_account_group_member`).
- **Row filter** = UDF deciding row visibility.
- **ABAC** = governed tags + catalog/schema-level policies → masking **at scale**,
  auto-applies to new/matching tables.
- Covers ALL consumers (notebooks, dashboards, ingestion) — but only UC reads:
  cannot stop model-generated/typed PII in responses.

## Placement rule (the #1 exam decision)
- "Responses must never contain… / any caller / typed by the user / hallucinated" →
  **Gateway** (traffic).
- "All consumers of the table / different users see different values / at scale" →
  **UC masks / ABAC** (data).
- Regulated belt-and-braces → both (clean corpus + output mask).

## Malicious inputs
- Injection = hostile instructions in *data*; jailbreak = bypass model safety.
- Layered: Gateway Safety → input validation → prompt hardening (supporting only) →
  **least-privilege tool/permission scoping** → output guardrail.
- "Limit the IMPACT/damage" → least privilege / tool restriction / on-behalf-of-user.
- System-prompt pleading is NEVER the answer when a deterministic control is listed.
- Temperature/sampling options = nonsense distractors in security questions.

## Problematic source text — choose in order
1. Legally tainted (scrape/ToS/copyright)? → **Exclude/substitute** — filters don't launder provenance.
2. Modifiable + separable? → **Clean/redact at source** (derived clean table feeds index; originals preserved).
3. Some users need it? → **Retrieval metadata filter**.
4. Unmodifiable data / model-generated risk? → **Output guardrail** (also the universal backstop).

## Licensing red flags
- "Publicly available" ≠ licensed. RAG = serving excerpts = **redistribution**.
- Scraping: ToS breach + copyright + unvetted PII. CC **BY-SA** → share-alike obligations.
- "Non-commercial license" + commercial product → excluded.
- Track provenance in UC (tags, comments, lineage); remedy is license/substitute/exclude.

## Five lines to carry in
1. Where the risk lives = which layer; distractors are real controls at the wrong layer.
2. Gateway = traffic; UC masks/ABAC = data at rest; they don't cover each other.
3. Block = reject; Mask = redact-and-serve; output guardrails skip embeddings/streaming.
4. Injection damage control = least privilege, not better pleading.
5. Public ≠ licensed; tainted data is excluded, not filtered.
