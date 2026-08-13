# Domain 4 Exam Scenarios — worked, in exam voice

Each scenario is written the way the exam writes it: one decisive constraint buried
mid-paragraph. The SOLVE section models the elimination order you should reproduce.

---

## Scenario 1 — Official Q6, fully re-derived [MUST KNOW]

> A retailer runs semantic product search over **100 million** items. Peak traffic is
> **80 QPS**. The team states that **latency is their most critical metric**, and they are
> willing to accept **upfront development cost if it improves accuracy without harming
> latency**. Which configuration should they choose?
>
> A. Off-the-shelf GTE-Large embeddings, standard endpoint, hybrid + reranking ON
> B. Off-the-shelf GTE-Large embeddings, storage-optimized endpoint, hybrid + reranking ON
> C. Fine-tuned custom embedding model, standard endpoint, hybrid + reranking OFF
> D. Fine-tuned custom embedding model, storage-optimized endpoint, hybrid + reranking OFF

**SOLVE.**
1. Decisive constraint: *latency is the most critical metric*. Forbidden currency =
   query-time cost.
2. Price each lever by where its cost lands: hybrid → query time. Reranker → query time.
   Storage-optimized → +~250 ms + weak QPS posture. Fine-tuned embeddings → upfront only.
3. Eliminate every option spending the forbidden currency: A, B (hybrid+reranking ON);
   B, D (storage-optimized).
4. Capacity check: 100M @768d < ~320M standard ceiling → standard fits; 80 QPS
   independently requires standard (storage-optimized has no high-QPS support).
5. The scenario *offers* upfront cost — spend it on the only latency-free accuracy lever.

**Answer: C.**
**Reusable rule:** spend accuracy budget only in the currency the scenario permits;
a big vector count is bait — check it against ~320M before touching storage-optimized.

---

## Scenario 2 — The mirror image of Q6

> A publisher is indexing **850 million** chunk embeddings (768-dim). The corpus is
> refreshed by a **nightly** pipeline. Queries come from an internal research tool with
> **no strict latency SLA**, and finance has flagged vector-store cost. Which endpoint
> and sync configuration?

**SOLVE.** 850M > ~320M → standard cannot hold it → storage-optimized is *forced* by
capacity alone. Nightly refresh matches its triggered-only sync; relaxed latency absorbs
+250 ms; 64M vectors/VSU (vs 2M) is the cost win finance wants. Triggered sync scheduled
after the pipeline.

**Answer: storage-optimized endpoint + triggered sync.**
**Reusable rule:** above standard's ceiling, capacity decides and everything else must be
compatible — verify the scenario tolerates the latency and freshness costs (here it does).

---

## Scenario 3 — Freshness forces the endpoint type

> A support-ticket deflection assistant retrieves from an index over the ticket
> knowledge base. New resolution notes must be **searchable within about a minute** of
> being written to the source Delta table. The corpus is 4M chunks. Which configuration?

**SOLVE.** "Searchable within a minute" ⇒ **continuous sync** ⇒ continuous exists only on
**standard** endpoints ⇒ endpoint type is decided by freshness, not size (4M is tiny
either way). Delta Sync index (source is Delta), managed embeddings unless a custom
embedder is stated.

**Answer: standard endpoint, Delta Sync index, continuous sync.**
**Why others are wrong:** storage-optimized — triggered-only, cannot meet freshness;
Direct Vector Access — hand-rolls the sync the platform gives free; triggered on a tight
cron — still minutes-to-hours semantics and the exam reads it as the cheap-but-stale
option.

---

## Scenario 4 — Exact-token retrieval misses

> Users report the product-search RAG app fails on queries like "error 0x80070005" and
> part numbers like "XR-2200-B", though natural-language questions work well. Some
> latency headroom exists. What is the FIRST change to try?

**SOLVE.** Semantic embeddings blur exact tokens — the textbook BM25 gap. Hybrid search
(`query_type="HYBRID"`) adds keyword matching fused by RRF, one parameter, no reindex.
Latency headroom is stated, so query-time spend is allowed.

**Answer: enable hybrid search.**
**Why others are wrong:** fine-tune the embedding model — heavy, last-resort, slower to
ship than a one-parameter fix; reranker — reorders what ANN *found*; if the exact-token
doc was never retrieved, reranking can't surface it; smaller chunks — irrelevant to token
matching; storage-optimized — unrelated axis entirely.

---

## Scenario 5 — Deployed agent 403 (auth passthrough)

> An agent works perfectly in the authoring notebook. After `agents.deploy()`, every
> request fails with 403 errors when the agent queries its Vector Search index. What is
> the most likely cause and fix?

**SOLVE.** In the notebook, calls ride the *author's* identity. The serving endpoint has
no identity for the index unless resources were declared at **logging time** —
`resources=[DatabricksVectorSearchIndex(...), DatabricksServingEndpoint(...)]` — which
triggers automatic short-lived credential provisioning at deploy.

**Answer: the index (and any called endpoint) was not declared in `resources=` when the
model was logged; re-log with the declarations and redeploy.**
**Why others are wrong:** grant end users index permissions — the *serving identity*, not
the caller, reads the index; embed a PAT in the model env — the standing credential trap;
recreate the endpoint — the defect is in the logged model, not the endpoint object.
**Reusable rule:** deployed-agent auth failure on a Databricks resource ⇒ check the
logged `resources=` first.

---

## Scenario 6 — Per-user data through an agent

> An HR assistant answers compensation questions. Each employee may only ever see their
> own records, enforced by Unity Catalog. The agent is deployed on Model Serving behind
> a Databricks App. How should the agent access the compensation table?

**SOLVE.** "Per-user visibility enforced in UC" ⇒ the query must execute as the *end
user*, not the agent. That is on-behalf-of-user: log with
`AuthPolicy(system_auth_policy=..., user_auth_policy=UserAuthPolicy(api_scopes=[...]))`
and build the client with `ModelServingUserCredentials()` **inside `predict()`**. The App
forwards the user's identity (`x-forwarded-access-token`) so the chain user → app →
endpoint → table carries one downscoped identity.

**Answer: on-behalf-of-user authorization end to end.**
**Why others are wrong:** agent SP with SELECT on the table — every employee sees
everyone's rows through the agent (union-of-access leak); per-user PATs — long-lived
secrets and manual plumbing; copy each user's rows to per-user tables — governance by
duplication, unmaintainable.

---

## Scenario 7 — Prompt regression on Friday (Q7 pattern)

> A prompt promoted to production yesterday raised refusal rates 4×. The team needs the
> fastest safe recovery, and leadership demands the promotion process keep full history
> and gates going forward. The app loads its prompt from
> `prompts:/prod.genai.support@production`. What now, and what process?

**SOLVE.** The app binds by ALIAS, so recovery is
`mlflow.genai.set_prompt_alias("prod.genai.support", "production", <previous_version>)` —
live in seconds, no build, no deploy, history intact. Process: prompts registered as
immutable versions; CI runs `mlflow.genai.evaluate()` on each candidate; passing versions
get `@staging`, then `@production` on approval.

**Answer: repoint the production alias to the prior version; keep gated alias promotion.**
**Why others are wrong:** revert the Git commit and redeploy — minutes-to-hours of
build/deploy for a prose change; hotfix-edit the prompt in place — mutating history is
exactly what versioning prevents; roll back the whole app release — the app didn't
change, the prompt did (decoupled lifecycles are the point).

---

## Scenario 8 — Tooling an agent with minimum maintenance (Q9 pattern)

> A supply-chain agent needs: (1) retrieval over a UC-governed Vector Search index,
> (2) NL questions over curated sales tables, (3) messages from a SaaS tool that
> publishes an MCP server requiring an API key, and (4) queries against a 2009 internal
> SOAP inventory service. The team must minimize ongoing maintenance. Map each need.

**SOLVE.** Walk the managed-first ladder per capability:
1. Vector Search retrieval → **managed** Vector Search MCP server.
2. NL-to-SQL over curated tables → **managed** Genie MCP server (Genie space).
3. SaaS with a published server → **external** MCP; the key lives in the UC HTTP
   connection / Databricks Secrets, never agent code.
4. SOAP service no server exists for → **custom** MCP server hosted on Databricks Apps
   (streamable-HTTP transport) — the only capability that justifies owning code.

**Why others are wrong:** one custom "super-server" wrapping all four — maximum
maintenance, rebuilds three managed capabilities; direct REST/scraping instead of MCP —
bespoke glue per tool, no unified governance; caching the SaaS data into tables — stale
data and not tool access.
**Reusable rule:** managed → external → custom, deciding per capability, keys in
Secrets/UC connections.

---

## Scenario 9 — Customer-facing UI without leaking credentials (Q8 pattern)

> A company wants an internal web UI where signed-in employees (corporate SSO) chat with
> a deployed agent endpoint. Security forbids **long-lived tokens in the browser**, and
> answers must respect **each employee's UC permissions**. Choose the architecture.

**SOLVE.** Two constraints, two mechanisms. No browser tokens ⇒ the browser talks only to
an authenticated backend ⇒ Databricks App (SSO in front, credentials injected server-side
as short-lived OAuth). Per-user permissions ⇒ user identity must flow ⇒ on-behalf-of via
`x-forwarded-access-token` with declared scopes; the App's backend calls the serving
endpoint with it. Endpoint stays on Model Serving — the App is the UI layer.

**Answer: Databricks App; backend calls the endpoint on behalf of the signed-in user.**
**Why others are wrong:** PAT in browser JS — long-lived secret in every client; SPA →
endpoint directly with CORS — still needs a browser credential, and endpoint-level auth
can't do per-user row logic; app-SP-only — everyone sees the union of app access;
public endpoint + embedded key — both constraints violated at once.

---

## Scenario 10 — Backfill 8M documents (batch vs online)

> Legal needs contract type, parties, and renewal date extracted from 8 million archived
> contracts into a Delta table by next week. No user-facing latency requirement. The team
> is two data engineers who prefer SQL. Least-effort correct approach?

**SOLVE.** Offline + whole-table + results-to-Delta + SQL-preferring team ⇒ AI Functions /
`ai_query` batch. One `INSERT ... SELECT ai_query(...)` (or `ai_extract`-style
task function) over the table on a `databricks-` endpoint, `failOnError => false`,
scheduled in a Workflow. Whole dataset in a single query — no manual mini-batching.

**Answer: SQL batch with `ai_query()` / AI Functions on a Databricks-hosted endpoint.**
**Why others are wrong:** stand up a provisioned-throughput endpoint + Python loop —
hand-built retries/batching, idle cost, and current guidance points batch at serverless
AI Functions; real-time endpoint + streaming — online machinery for a job with no latency
need; Databricks App — a UI layer, nothing to show users.

---

## Scenario 11 — Stateful multi-turn agent (memory chooser)

> A travel-booking agent built on LangGraph must (a) resume any conversation mid-flow
> after interruptions or restarts, (b) remember traveler preferences across trips, and
> (c) let analysts review conversation quality monthly. Assign a datastore to each.

**SOLVE.** Three access patterns, three stores: (a) transactional per-turn checkpoints ⇒
**Lakebase** (LangGraph checkpointing on managed Postgres, thread IDs); (b) per-user
cross-session facts, no infra wanted ⇒ **managed agent memory** (UC-governed, Beta);
(c) append-heavy monthly analytics ⇒ **Delta tables** (traces/inference logs).

**Why others are wrong:** Delta for (a) — wrong latency class for OLTP checkpoints;
endpoint memory for (a) — evaporates on restart and isn't shared across replicas;
Lakebase for (c) — works, but the analytical/lakehouse path is Delta and the exam grades
pattern-matching store to access pattern; "online tables" anywhere — superseded by
Lakebase (dated distractor).

---

## Scenario 12 — Embedding model upgrade in production (CI/CD)

> Offline evaluation shows a new fine-tuned embedding model beats the current one. The
> RAG app serves live traffic from a Delta Sync index with managed embeddings. How do you
> roll it out safely?

**SOLVE.** An embedding-model change invalidates every existing vector — document and
query embeddings must come from the SAME model. In-place mutation would mix vector
spaces. So: build a **new index** pinned to the new model → evaluate retrieval +
end-to-end quality against the eval dataset (`mlflow.genai.evaluate()` gate) → log a new
agent/model version referencing the new index (`resources=` updated) → promote by alias →
keep the old index until burn-in completes → drop it. Rollback = repoint alias to the
version referencing the old index.

**Answer: rebuild-then-swap behind an alias, gated by automated eval.**
**Why others are wrong:** update the index's embedding endpoint in place — mixed spaces /
requires full re-embed anyway without a rollback path; re-embed only new documents —
two incompatible vector populations in one index; swap without the eval gate — offline
retrieval wins don't guarantee end-to-end quality; edit the served model's config by hand
— untracked change outside the registry lifecycle.
