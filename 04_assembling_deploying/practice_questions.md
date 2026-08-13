# Domain 4 Practice Questions — active recall block

Format per the brief: 10 rapid-fire + 5 scenario + 3 A-or-B + 3 why-is-this-wrong +
1 architecture scenario. ALL answers are below the `---` separator, each with a one-line
decision rule. Attempt everything before scrolling.

## Rapid fire (10)

**R1.** Which pyfunc method runs once at serving-container startup, and which runs per
request?

**R2.** Name the six elements the exam expects in a packaged RAG application.

**R3.** Write the URI that loads version-whatever of `prod.genai.qa` currently tagged
`champion` from the UC registry.

**R4.** Which FMAPI mode can serve a fine-tuned model: pay-per-token or provisioned
throughput?

**R5.** A Delta Sync index must reflect source-table changes within seconds. Which sync
mode, and which endpoint type does that force?

**R6.** Standard vs storage-optimized: give the approximate max vectors per endpoint
(@768-dim) and vectors per VSU for each.

**R7.** `filters={"price <": 200}` vs `'price < 200'` — which endpoint type uses which
filter syntax?

**R8.** What mechanism gives a deployed agent short-lived credentials for the Vector
Search index it queries, and WHEN is it configured?

**R9.** Which HTTP header carries the signed-in user's token to a Databricks App using
on-behalf-of-user authorization?

**R10.** Name the three MCP server tiers on Databricks in the order you should prefer
them.

## Scenario (5)

**S1.** A team serves a RAG chatbot at 60 QPS with a strict p95 latency SLA over 40M
vectors. Relevance is slightly below target; the team has ML engineers available for a
one-time project but zero latency budget. Which retrieval-quality lever should they pull,
and which two popular levers must they NOT pull?

**S2.** An agent logged without incident fails in production with 403s calling
`databricks-claude-sonnet` and its index. The on-call proposes adding a PAT env var to
the endpoint. What is the correct fix, and why is the PAT wrong beyond policy?

**S3.** Marketing wants yesterday's 2M ad comments classified for sentiment every
morning, output to a Delta table for a dashboard. An engineer proposes deploying a
provisioned throughput endpoint and writing a Python service that loops with retries.
What should they do instead, and name two concrete things the platform then handles.

**S4.** A LangGraph customer-service agent must survive pod restarts mid-conversation and
resume exactly where it stopped. The team considered writing each turn to a Delta table.
What should they use and why is Delta the wrong latency class here?

**S5.** A prompt promoted Monday causes hallucinations. The app loads
`prompts:/prod.ai.helper@production`. Give the exact recovery action, the API call shape,
and the reason no redeploy is needed.

## A or B (3)

**AB1.** 500M vectors (768-dim), weekly reindex, internal analysts, cost-sensitive, no
latency SLA: **A** standard endpoint + continuous sync, or **B** storage-optimized +
triggered sync?

**AB2.** An internal dashboard app shows the SAME curated KPI answers to every employee
in the analytics group: **A** app service-principal identity, or **B** on-behalf-of-user
authorization?

**AB3.** Prompts must be promotable by the applied-science team without an app release:
**A** prompts as Python constants in the repo behind PR review, or **B** MLflow Prompt
Registry with environment aliases?

## Why is this wrong? (3)

**W1.** "To fit our 150M vectors under the standard endpoint limit, we'll switch from a
1024-dim to a 512-dim embedding model." — Why is this reasoning wrong (two counts)?

**W2.** "Our new SPA will call the agent serving endpoint straight from the browser; we'll
mint a workspace PAT, restrict it with CORS, and rotate it quarterly." — Why is this
wrong regardless of CORS and rotation?

**W3.** "We upgraded to a better embedding model, so we're re-embedding all NEW documents
with it; old documents keep their existing vectors in the same index to save compute." —
Why is this wrong?

## Architecture scenario (1)

**ARCH1.** Design deployment for "PolicyPal", an insurer's assistant. Requirements:
(1) answers grounded in 60M policy-document chunks, refreshed nightly, interactive chat
latency; (2) claims adjusters get answers that respect their per-user UC row access to
claims tables; (3) UI in the workspace with corporate SSO, no browser-held tokens;
(4) prompts and agent versions promoted dev→staging→prod with automated quality gates and
instant rollback; (5) a nightly job pre-summarizes 300K new claim notes into Delta;
(6) the agent must also call a partner SaaS that publishes an MCP server (API key
required). Name the component choice for each requirement.

---
---

# Answers

## Rapid fire

**R1.** `load_context()` at startup; `predict()` per request.
*Rule: expensive init in load_context, never in predict.*

**R2.** Flavor, embedding model (reference), retriever (index + config), dependencies
(pip_requirements), input example, signature.
*Rule: package everything the answer depends on — two models, one index, one env, one contract.*

**R3.** `models:/prod.genai.qa@champion`.
*Rule: bind deployments to aliases, never version numbers.*

**R4.** Provisioned throughput only.
*Rule: "fine-tuned" or "guarantees" ⇒ provisioned throughput.*

**R5.** Continuous sync — which forces a STANDARD endpoint (storage-optimized is
triggered-only).
*Rule: freshness-in-seconds decides the endpoint type before size does.*

**R6.** Standard: ~320M/endpoint, 2M/VSU. Storage-optimized: ~1B/endpoint, 64M/VSU (32×).
*Rule: memorize 320M/2M vs 1B/64M @768-dim.*

**R7.** Dict ⇒ standard; SQL string ⇒ storage-optimized.
*Rule: dict = standard, string = storage-optimized.*

**R8.** The `resources=` parameter of `log_model()` — configured at LOGGING time;
deployment then provisions auto-rotated short-lived credentials.
*Rule: agent auth is declared when you log, not when you deploy.*

**R9.** `x-forwarded-access-token`.
*Rule: Apps OBO = forwarded downscoped user token + declared scopes + consent.*

**R10.** Managed → external → custom.
*Rule: never build what Databricks or a third party already hosts.*

## Scenario

**S1.** Pull: fine-tune/upgrade the embedding model (accuracy paid upfront, zero
query-time cost) — plus free metadata filtering if applicable. Must NOT pull: hybrid
search and reranking (both spend query-time latency); storage-optimized is also excluded
(latency + no high-QPS).
*Rule: zero latency budget ⇒ only upfront-cost accuracy levers.*

**S2.** Re-log the model with
`resources=[DatabricksServingEndpoint("databricks-claude-sonnet"), DatabricksVectorSearchIndex(...)]`
and redeploy — automatic passthrough then issues short-lived creds. The PAT is wrong
beyond policy because it's a long-lived, non-rotating, over-scoped credential baked into
serving config — precisely what the resources mechanism exists to eliminate.
*Rule: deployed-agent 403 ⇒ missing resources= at log time, never "add a token".*

**S3.** One scheduled SQL statement with `ai_query()` (or `ai_classify`) over the whole
table against a `databricks-` hosted endpoint, `failOnError => false`. Platform handles
(any two): parallelization, retries, autoscaling/capacity, per-row error isolation.
*Rule: offline table-scale inference = SQL batch, not a hand-rolled service.*

**S4.** Lakebase (managed Postgres) as the LangGraph checkpointer, keyed by thread ID.
Delta is an analytical lakehouse format — append/merge batch semantics, not
transactional row read-write at per-turn interactive latency.
*Rule: conversational checkpoints = OLTP = Lakebase; Delta = analytics on the exhaust.*

**S5.** Repoint the alias to the last good version:
`mlflow.genai.set_prompt_alias("prod.ai.helper", "production", <prev_version>)`. No
redeploy because the app resolves `@production` at load time — the binding is runtime
indirection, not a build-time constant.
*Rule: alias repoint = instant rollback; versions are immutable, aliases move.*

## A or B

**AB1.** **B.** 500M exceeds standard's ~320M anyway; weekly refresh fits triggered-only;
no latency SLA absorbs +250 ms; 64M/VSU is the cost win. (A is doubly impossible:
capacity + continuous sync doesn't exist there... and continuous is the expensive choice.)
*Rule: over ~320M @768d, storage-optimized is forced; the rest must merely tolerate it.*

**AB2.** **A.** Same answer for every authorized user ⇒ app SP with grants on the KPI
sources; OBO adds per-user consent/complexity for zero access differentiation. (Gate who
can open the app via Apps permissions.)
*Rule: per-user data ⇒ OBO; identical-for-all data ⇒ app identity.*

**AB3.** **B.** Registry versions + aliases decouple prompt lifecycle from app releases:
science promotes by alias, history and lineage retained, instant rollback. Constants in
the repo mean every prompt change is a build+deploy owned by engineering.
*Rule: "promote without release" ⇒ runtime alias binding ⇒ Prompt Registry.*

## Why is this wrong?

**W1.** (1) Dimension changes vector SIZE/storage, not vector COUNT — 150M rows remain
150M rows; count is a function of chunking (chunk size ↑ / overlap ↓). (2) The premise is
also faulty: 150M @768-dim fits standard's ~320M ceiling anyway (capacity scales with
dimension, so verify at YOUR dimension — ~160M @1536).
*Rule: chunking controls count; dimension controls bytes; never mix the axes (official Q1 logic).*

**W2.** A PAT in the browser is a long-lived credential distributed to every client
device; CORS controls which *origins* a browser honors, not who holds the secret, and
rotation just re-distributes it. Also loses per-user authorization — every user acts as
the PAT's principal. Correct: backend (App) holds short-lived OAuth creds; user identity
flows via on-behalf-of.
*Rule: no architecture makes a browser-held long-lived credential safe.*

**W3.** One index now contains vectors from two different models — their vector spaces
are not comparable, so similarity between a query embedding (new model) and old-model
document vectors is meaningless; retrieval silently degrades on exactly the older
documents. Correct: full re-embed into a NEW index, validate, swap, drop old.
*Rule: one index, one embedding model — a model change means rebuild-then-swap, never a mixed index.*

## Architecture scenario

**ARCH1.**
1. **Retrieval**: standard Vector Search endpoint (interactive latency; 60M ≪ 320M),
   Delta Sync index, managed embeddings, **triggered sync** after the nightly refresh
   (continuous buys nothing for nightly data).
2. **Per-user claims access**: agent on Model Serving logged with
   `AuthPolicy` (system policy: index + LLM endpoint; user policy: needed API scopes);
   `ModelServingUserCredentials` inside `predict()` so claims queries run as the
   adjuster.
3. **UI**: Databricks App with SSO; backend calls the endpoint using the forwarded
   `x-forwarded-access-token` (OBO) — no tokens in the browser; App is a layer in front
   of, not instead of, the endpoint.
4. **Lifecycle**: UC registry versions + aliases for the agent; MLflow Prompt Registry
   versions + aliases for prompts; CI gate = `mlflow.genai.evaluate()` on the curated
   dataset before any alias moves; rollback = alias repoint.
5. **Nightly summaries**: `ai_query()` batch in a scheduled Workflow over the claim-notes
   table (`failOnError => false`), output to Delta — no dedicated endpoint service.
6. **Partner SaaS**: external MCP server; API key stored in the UC HTTP connection /
   Databricks Secrets, referenced from MCP config — never in agent code.
*Rule: one requirement → one layer — retrieval config by freshness+latency, auth by whose
identity the data demands, lifecycle by alias indirection, batch by ai_query, tools by
the managed-first MCP ladder.*
