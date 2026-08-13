# HANDS-ON LABS — 10 certification-focused exercises

These labs exist to make exam decision rules tangible, NOT to build production
systems. Each is 30–60 minutes, uses current APIs (verified against Aug-2026 docs —
see `13_sources/research_*.md`), and ends with self-check questions phrased like
exam stems. Run them in a UC-enabled workspace with serverless compute; total
platform cost is small (tear down endpoints/indexes when done — vector search
billing stops 24 h after the last index is deleted).

A small corpus works for every lab: ~20–50 documents (e.g. Databricks docs pages
saved as markdown, or any internal wiki export). Reuse the same corpus across labs
1–8 so differences you observe come from the technique, not the data.

---

## Lab 1 — Chunk two ways, compare counts (30–40 min)

**GOAL:** Feel the chunk-count arithmetic (official Q1) in real numbers: count is a
function of chunk size and overlap only — never of the embedding model.

**EXAM OBJECTIVES REINFORCED:** S2 chunking strategy for document structure/model
constraints; S3 chunking strategy from evaluation; Q1's count-vs-size axis.

**STEPS**
1. In a notebook, load your corpus into a list of strings; total the token counts (`tiktoken` or whitespace-split ×1.3 approximation is fine).
2. Write a windowed chunker: `chunk(text, size, overlap)` producing chunks of `size` tokens with `overlap` tokens repeated. (LangChain's `RecursiveCharacterTextSplitter` also works — parameterize `chunk_size`/`chunk_overlap`.)
3. Configuration A: size=128, overlap=64 (50%). Configuration B: size=512, overlap=64 (~12%). Chunk the whole corpus with each; record chunk counts.
4. Compute predicted counts with chunks ≈ tokens / (size − overlap) and compare to actuals.
5. Now "switch embedding models": note that nothing in steps 2–4 referenced a model — write one sentence on which axis a 384-dim vs 1024-dim model changes.
6. Bonus: chunk config B structure-aware (split on markdown headings first, window only oversized sections); compare counts and eyeball 5 chunks from each for semantic completeness.

**WHAT TO NOTICE**
- Config A produces roughly 6–8× more chunks than B — overlap at 50% nearly doubles count by itself (denominator 64 vs 448).
- The formula predicts actuals within a few percent — this arithmetic is a solvable exam calculation, not an estimate.
- Structure-aware chunks read as complete thoughts; fixed windows cut mid-sentence.

**SELF-CHECK**
1. 10M-token corpus, 512-token chunks, 25% overlap — approximate chunk count? (≈10M/384 ≈ 26k.)
2. Your index exceeds its row limit at 150M records; a colleague proposes a 384-dim model. What changes, what doesn't?
3. Which TWO changes reduce record count? (Size ↑, overlap ↓ — recite it.)
4. What model constraint caps chunk size from above? (Embedding model context length — else silent truncation.)

---

## Lab 2 — Create and query a Vector Search index (45–60 min)

**GOAL:** Walk the full Delta table → Delta Sync index → query path and see where
each exam-tested requirement (CDF, endpoint type, sync mode) physically lives.

**EXAM OBJECTIVES REINFORCED:** S4 create+query a Vector Search index; S4 Mosaic AI
Vector Search concepts; S2 writing chunked text to Delta/UC.

**STEPS**
1. Write Lab 1's config-B chunks to a UC Delta table with columns `id STRING, text STRING, source STRING, section STRING`, then:
   `ALTER TABLE ... SET TBLPROPERTIES (delta.enableChangeDataFeed = true)` — required for Delta Sync on a standard endpoint.
2. Create a **standard** endpoint (UI or `databricks-vectorsearch` SDK: `VectorSearchClient().create_endpoint(name=..., endpoint_type="STANDARD")`).
3. Create a **Delta Sync index with managed embeddings**: source = your table, primary key `id`, embedding source column `text`, model `databricks-gte-large-en` (or `databricks-qwen3-embedding-0-6b`), sync mode **TRIGGERED**.
4. Wait for the initial sync; query it:
   ```python
   idx = client.get_index(endpoint, index_name)
   idx.similarity_search(query_text="how do I enable change data feed?",
                         columns=["id","text","source"], num_results=5)
   ```
5. Add 3 new rows to the Delta table; query again (no change), then trigger a sync (`idx.sync()`) and re-query — the new rows now appear.
6. Repeat the query with a metadata filter: `filters={"source": "<one-doc>"}` (dict syntax = standard endpoint).

**WHAT TO NOTICE**
- CDF is a hard prerequisite (standard endpoints) — creation fails without it.
- Triggered sync means the index is stale between syncs — this is the freshness trade the exam probes ("nightly refresh" vs "seconds").
- Managed embeddings: you never called an embedding model — that's the "least operational overhead" answer in index questions.
- Filter syntax is a dict here; on storage-optimized it would be a SQL string — a syntax detail that identifies endpoint type in a question.

**SELF-CHECK**
1. Which endpoint types support continuous sync? (Standard only.)
2. You need embeddings your own pipeline computed — which index option, and what's irreversible? (Self-managed embeddings; can't convert to managed later.)
3. Where do results come from between step-5's insert and the sync? (The old index — Delta writes don't reach the index until sync.)
4. Max indexes per endpoint, and why does it matter for cost? (50; consolidate small indexes instead of one endpoint each.)

---

## Lab 3 — Semantic vs hybrid retrieval (30–45 min)

**GOAL:** Produce the failure hybrid search fixes (exact-token queries) and observe
the one-parameter enablement.

**EXAM OBJECTIVES REINFORCED:** S2 retrieval evaluation; S4 vector search
configuration; Q6's "hybrid costs query-time latency" lever.

**STEPS**
1. Seed the corpus with exact tokens: add 5 chunks containing invented SKUs/error codes ("XR-2200-B", "ERR_40113_SYNC"). Re-sync the index.
2. Build a 10-query test set: 5 semantic ("how does sync latency work?"), 5 exact-token ("what is XR-2200-B?").
3. Run all 10 with default ANN: `idx.similarity_search(query_text=q, num_results=5)` — record whether the right chunk appears in top-5 (recall@5), and wall-clock time per query.
4. Re-run all 10 with `query_type="HYBRID"`. Same recording.
5. Tabulate recall@5 and mean latency for both modes, split by query class.

**WHAT TO NOTICE**
- ANN often misses or down-ranks exact-token chunks (embeddings blur rare identifiers); hybrid's BM25 leg catches them — RRF fuses the two rankings.
- Semantic queries barely change — hybrid is not a general upgrade, it's an exact-match fix.
- Hybrid adds measurable per-query time and caps `num_results` at 200 (vs 10,000 ANN) — the latency/limit cost the exam expects you to weigh.

**SELF-CHECK**
1. "Search quality poor on part numbers, semantic fine, some latency headroom" — first move? (Enable hybrid; not fine-tuning.)
2. What two algorithms does hybrid fuse, and how? (Vector ANN + BM25 keyword via Reciprocal Rank Fusion.)
3. When is hybrid the WRONG answer despite exact-match failures? (When latency is the stated critical metric — Q6.)

---

## Lab 4 — Add reranking (30–40 min)

**GOAL:** See what the built-in reranker does to result ORDER and to latency, so
the "precision vs query-time cost" trade is felt, not memorized.

**EXAM OBJECTIVES REINFORCED:** S2 role of re-ranking; S4 vector search
configuration by latency/cost.

**STEPS**
1. Pick 5 queries where Lab 3's top-5 contained the right chunk but NOT at rank 1.
2. Baseline: `similarity_search(..., num_results=10)`; record rank of the correct chunk + latency.
3. Reranked:
   ```python
   idx.similarity_search(query_text=q, num_results=10,
       columns=["id","text","section"],
       reranker={"model": "databricks_reranker",
                 "parameters": {"columns_to_rerank": ["text","section"]}})
   ```
   Record new rank + latency.
4. Compare mean reciprocal rank and mean latency across the 5 queries.
5. Note the overfetch: the service pulled ~50 candidates to rerank your 10 — you configured none of that.

**WHAT TO NOTICE**
- Correct chunks migrate toward rank 1 (~15% quality gain is the documented figure) — reranking is a PRECISION lever; it cannot find what ANN never retrieved (recall is upstream).
- Latency rises by roughly the documented sub-second overfetch+rerank cost — fine when an LLM call dominates, fatal for a <100 ms search bar.
- One argument, no infrastructure — this is the "least code" reranking answer; the DIY cross-encoder on custom serving is the low-latency fallback answer.

**SELF-CHECK**
1. Recall@50 is poor — will reranking help? (No — it reorders what was fetched; fix chunking/corpus/hybrid first.)
2. The built-in reranker vs deploying `ms-marco-TinyBERT` yourself — which when? (Built-in for RAG at ~5 QPS with latency headroom; DIY cross-encoder for <100 ms budgets.)
3. Where does reranking's cost land in the Q6 lever→cost map? (Query time — forbidden when latency is the critical metric.)

---

## Lab 5 — Simple RAG chain (45–60 min)

**GOAL:** Assemble retriever + prompt + FMAPI LLM into a working chain and identify
each "RAG element" the exam asks you to name.

**EXAM OBJECTIVES REINFORCED:** S3 select LangChain/similar tools; S3 augment
prompts; S4 code a simple chain; S4 RAG elements; S1 chain-component selection.

**STEPS**
1. `pip install databricks-langchain langchain`.
2. Components:
   ```python
   from databricks_langchain import ChatDatabricks, VectorSearchRetrieverTool
   llm = ChatDatabricks(endpoint="databricks-claude-sonnet-4-5")  # any pay-per-token chat model
   retriever = VectorSearchRetrieverTool(index_name="cat.sch.docs_idx",
                                         columns=["text","source"], num_results=4)
   ```
3. Prompt template with delimited sections: system role, a `<context>` block filled from retrieval, then the user question. Chain: question → retrieve → format context → LLM → answer + list of `source` values (citations).
4. Ask 5 questions your corpus covers and 2 it does not. For the 2, inspect whether the model admits ignorance or hallucinates; tighten the system prompt ("answer only from context; say 'not in the docs' otherwise") and re-run.
5. Ask one question whose answer is an ID-keyed fact NOT in any document (e.g. "what is order 1234's status?") — watch RAG fail by design.

**WHAT TO NOTICE**
- The chain's I/O contract: string question in → {answer, citations} out — this is the "desired input/output" that drives chain-component selection questions.
- Grounding is a prompt behavior you must engineer, not a default.
- Step 5 is official Q2 live: ID-keyed values need a structured lookup tool, not more documents.

**SELF-CHECK**
1. Name the RAG elements you just wired. (Retriever/index, embedding model behind it, prompt template, LLM endpoint — plus, when logging: dependencies, input example, signature.)
2. All required data arrives as structured request fields — does this chain need the retriever? (No — prompt + LLM only.)
3. Which class made the index a LangChain-usable tool? (`VectorSearchRetrieverTool`; it also accepts the built-in reranker unchanged.)

---

## Lab 6 — Log and register with MLflow to UC (40–60 min)

**GOAL:** Package Lab 5's chain properly — signature, input example, dependencies,
**resources** — register to UC, and load by alias.

**EXAM OBJECTIVES REINFORCED:** S4 register to UC via MLflow; S4 RAG-element
logging; S4 pyfunc; S4 endpoint access to resources; auth-passthrough debugging.

**STEPS**
1. Put the chain in `agent.py` behind a `predict` function (or a ResponsesAgent subclass); this enables models-from-code logging.
2. Log with everything the graders look for:
   ```python
   import mlflow
   from mlflow.models.resources import DatabricksVectorSearchIndex, DatabricksServingEndpoint
   mlflow.set_registry_uri("databricks-uc")
   with mlflow.start_run():
       info = mlflow.pyfunc.log_model(
           name="rag_chain", python_model="agent.py",
           input_example={"question": "How do I enable CDF?"},
           pip_requirements=["databricks-langchain", "langchain"],
           resources=[DatabricksVectorSearchIndex(index_name="cat.sch.docs_idx"),
                      DatabricksServingEndpoint(endpoint_name="databricks-claude-sonnet-4-5")],
           registered_model_name="cat.sch.rag_chain")
   ```
3. In the UC UI, open the model: inspect the auto-inferred signature, the version number, lineage.
4. Set and use an alias:
   ```python
   from mlflow import MlflowClient
   MlflowClient().set_registered_model_alias("cat.sch.rag_chain", "Champion", 1)
   model = mlflow.pyfunc.load_model("models:/cat.sch.rag_chain@Champion")
   ```
5. Log a v2 (change num_results to 6), register, repoint `Champion` to 2, reload WITHOUT changing the load line. Then repoint back to 1 — that was a rollback.
6. Thought experiment (write the answer down): delete the `resources` list — what breaks, and WHEN? (Nothing locally; the DEPLOYED agent 403s on the index/endpoint because auth passthrough only covers declared resources.)

**WHAT TO NOTICE**
- Three-level naming and versions-not-stages: UC has no Staging/Production stages — aliases replaced them.
- The `@alias` load line is identical before and after promotion/rollback — the exam's "no code change" phrase made concrete.
- `resources` is invisible until deployment — which is exactly why it's a favorite debugging question.

**SELF-CHECK**
1. Privileges to register vs to load? (CREATE MODEL + USE catalog/schema vs EXECUTE + USE.)
2. A RAG agent in prod gets 403 on its index but worked in the notebook — first check? (`resources` at log_model.)
3. Why must the RAG agent declare the LLM endpoint too, not just the index? (Passthrough provisions credentials per declared resource; the chain calls both.)

---

## Lab 7 — Inspect MLflow tracing (30–45 min)

**GOAL:** Read a trace the way monitoring questions assume you can: find the
retrieval span, the LLM span, latency per step.

**EXAM OBJECTIVES REINFORCED:** S3 MLflow/Agent Framework for agents; S6 agent
evaluation with tracing; S6 inference logging concepts.

**STEPS**
1. In the Lab 5 notebook: `mlflow.langchain.autolog()` (covers LangChain AND LangGraph), then run 3 questions through the chain.
2. Open the experiment's **Traces** tab. For one trace, expand the span tree: identify the retriever span (inputs: query; outputs: documents) and the chat-model span (inputs: messages; outputs: completion), and each span's latency.
3. Determine from the trace alone: which step dominated latency? What exact context did the LLM receive?
4. Add a custom span: wrap your context-formatting function with `@mlflow.trace`, re-run, and find it in the tree.
5. Attach feedback programmatically: `mlflow.log_feedback(trace_id=..., name="thumbs", value=True)` (or use the UI) — confirm the assessment appears on the trace.
6. Note the storage options in the experiment settings: experiment (~100K trace cap) vs UC Delta/OTel (recommended, unlimited, SQL-queryable).

**WHAT TO NOTICE**
- Trace = whole request; span = one step — judges like RetrievalRelevance read retriever spans, which is why "context" never needs its own eval-data column in MLflow 3.
- One autolog line instrumented a multi-library chain; multiple autologs merge into one cohesive trace.
- Assessments (feedback/expectations) attach to traces — this is the physical object SME labels and monitoring verdicts land on.

**SELF-CHECK**
1. Where does `mlflow.genai.evaluate` get retrieved context if the dataset has no context column? (From the trace's retriever spans.)
2. Prod tracing storage recommendation and why? (UC Delta, OTel format — unlimited + SQL + governed; experiments cap ~100K.)
3. Your custom Python step is invisible in traces — fix? (`@mlflow.trace` on the function.)

---

## Lab 8 — Evaluate with mlflow.genai.evaluate + scorers (45–60 min)

**GOAL:** Run the current (MLflow 3) evaluation API with both no-ground-truth and
ground-truth judges plus a custom scorer — and hit the ground-truth requirement
firsthand.

**EXAM OBJECTIVES REINFORCED:** S6 judges requiring ground truth; S6 custom
scorers; S6 metrics per scenario; S3 evaluation vs monitoring; S2 retrieval
evaluation.

**STEPS**
1. Build a 10-row eval list: `{"inputs": {"question": ...}}` per row; for 5 rows add `"expectations": {"expected_facts": [...]}`.
2. Wrap the chain: `def predict_fn(question): return chain(question)` (autolog on, so each call emits a trace).
3. Run the no-ground-truth set on ALL rows:
   ```python
   from mlflow.genai.scorers import RelevanceToQuery, RetrievalGroundedness, Safety, Guidelines
   results = mlflow.genai.evaluate(data=data, predict_fn=predict_fn,
       scorers=[RelevanceToQuery(), RetrievalGroundedness(), Safety(),
                Guidelines(name="concise", guidelines="Answer in at most 3 sentences")])
   ```
4. Add `Correctness()` and re-run on all 10 rows — observe what happens on the 5 rows WITHOUT expectations (errors/skips: Correctness cannot judge without ground truth). Re-run Correctness on only the 5 labeled rows.
5. Write a custom scorer and include it:
   ```python
   from mlflow.genai.scorers import scorer
   @scorer
   def has_citation(outputs) -> bool:
       return "source:" in str(outputs).lower()
   ```
6. Open the evaluation run in the UI: per-row judge rationales, aggregate pass rates, per-trace links.

**WHAT TO NOTICE**
- The ground-truth boundary is mechanical, not advisory: Correctness/RetrievalSufficiency need `expectations`; Relevance/Groundedness/Safety/Guidelines ran fine without.
- `expected_facts` (a fact list) is easier to author than one canonical answer — the documented recommendation.
- Your `@scorer` function is the same object production monitoring would `register()`/`start()` with a sample rate — evaluation and monitoring share scorers; only phase and data source differ.

**SELF-CHECK**
1. Recite the ground-truth judge trio. (Correctness, RetrievalSufficiency, ToolCallCorrectness.)
2. "No labeled data yet" — which quality checks can run today? (RelevanceToQuery, RetrievalRelevance, RetrievalGroundedness, Safety, Guidelines.)
3. Why is a class-based Scorer subclass the wrong choice if monitoring is planned? (Not supported in production monitoring — @scorer functions only.)
4. Old tutorial says `mlflow.evaluate(model_type="databricks-agent")` — translate to current. (`mlflow.genai.evaluate(data, predict_fn, scorers)`.)

---

## Lab 9 — Prompt promotion with aliases (30–45 min)

**GOAL:** Execute the full prompt lifecycle — register, version, alias-promote,
rollback — and verify the app never changed code (official Q7 live).

**EXAM OBJECTIVES REINFORCED:** S4 prompt version control and lifecycle; S4 CI/CD
(prompt promotion); Q7's overwrite-destroys-rollback rule.

**STEPS**
1. Register v1:
   ```python
   import mlflow.genai
   mlflow.genai.register_prompt(name="cat.sch.rag_answer",
       template="Answer using only this context:\n{{context}}\n\nQuestion: {{question}}",
       commit_message="v1 baseline")
   ```
2. Point the app at an alias: `mlflow.genai.set_prompt_alias("cat.sch.rag_answer", alias="production", version=1)`; in the chain load `p = mlflow.genai.load_prompt("prompts:/cat.sch.rag_answer@production")` and use `p.format(context=..., question=...)`.
3. Register v2 with a changed instruction ("cite the source name after each claim") and commit message. Note v1 is untouched — versions are immutable.
4. "Staging test": load `prompts:/cat.sch.rag_answer/2` explicitly, run 3 eval questions (Lab 8 harness), eyeball results.
5. Promote: repoint `production` → 2. Run the app WITHOUT editing it — it now cites sources.
6. Fake an incident: v2 "regressed". Rollback = repoint `production` → 1. Time yourself — seconds, no deploy.
7. Contrast on paper: write the Git-only equivalent of steps 5–6 (edit file → PR → merge → rebuild → redeploy) and the overwrite equivalent (v1 is gone — rollback impossible).

**WHAT TO NOTICE**
- Immutable versions + mutable alias is the whole trick; the app's load line never changed across promote AND rollback.
- Prompts live in UC (`catalog.schema.name`) — ACLs, audit, lineage to eval runs — the governance edge over Git files.
- Double-brace `{{var}}` templating; `to_single_brace_format()` exists for LangChain interop.

**SELF-CHECK**
1. Prod prompt regression at 2 a.m. — fastest safe recovery? (Repoint the production alias to the prior version.)
2. Why does "store prompts as JSON on the CI runner and overwrite on release" fail the requirements? (Overwrite = no history = no rollback.)
3. Why is Git+PR review alone insufficient even though it versions prompts? (No runtime indirection — changing prompts requires redeploy; aliases decouple prompt lifecycle from app lifecycle.)

---

## Lab 10 — Design an agent with MCP / Genie / tool access (design exercise, 45–60 min)

**GOAL:** Produce a defensible architecture on paper for a multi-tool enterprise
agent — every choice keyed to an exam decision rule. No code; the deliverable is a
one-page design + justification table.

**EXAM OBJECTIVES REINFORCED:** S1 tools for multi-stage reasoning; S3 multi-agent
with Genie; S4 MCP (managed/external/custom); S4 endpoint resource access; S4 UI
selection; Q8/Q9 auth + integration rules.

**SCENARIO:** Internal "customer 360" assistant for support engineers. It must:
(a) answer product-doc questions with citations; (b) answer account/revenue
questions from governed UC tables in natural language; (c) fetch live ticket data
from Zendesk (which publishes an MCP server, API-key auth); (d) call an internal
legacy SOAP inventory service (no MCP server exists); (e) be used from a browser
by engineers whose data access differs by region; (f) be observable and
quality-monitored in production.

**STEPS**
1. For (a)–(d), choose the integration: managed MCP / external MCP / custom MCP / Agent Bricks / direct tool — and write ONE sentence of justification each, citing the rule (managed-first; external-with-stored-credential; custom only when nothing covers it).
2. Decide the orchestrator: Multi-Agent Supervisor vs custom ResponsesAgent supervisor (LangGraph). State the deciding factor (all components are standard endpoints/spaces → Supervisor; custom routing/state logic → code).
3. Draw the auth plane: for each resource in (a)–(d), name the identity that touches it (app SP? OBO user? passthrough resource declaration?) and where the Zendesk key lives. Requirement (e) forces the per-user decision — write which mechanism carries user identity end to end.
4. Pick the UI surface for (e) and its auth wiring (Databricks App: SSO front, backend calls endpoint, `x-forwarded-access-token` + scopes for OBO).
5. For (f), list the deployment artifacts: log with which `resources`? deploy how? which knobs give tracing, payload logs, judge coverage, rate limits?
6. Self-grade against the reference below (don't peek first).

**REFERENCE ANSWER (grade yourself)**
- (a) Knowledge Assistant (citations built in) — or RAG chain + vector-search managed MCP if custom control needed.
- (b) Genie space, exposed via managed Genie MCP server or `GenieAgent`; identity must be the USER (region-scoped UC perms) → OBO.
- (c) External MCP: credential in the UC HTTP connection / Databricks Secrets, referenced from config, never in code.
- (d) Custom MCP server hosted on Databricks Apps, streamable HTTP transport, `mcp-` name prefix — the ONLY component you build, because nothing managed/external covers SOAP.
- (2) Multi-Agent Supervisor is defensible (all subagents are endpoints/spaces; ≤50; users need explicit perms on each); custom LangGraph supervisor equally defensible IF stateful routing is required — the justification matters, not the pick.
- (3) Shared LLM endpoint + doc index → system auth (`resources=[...]`); Genie + account tables → OBO (`AuthPolicy` + `ModelServingUserCredentials` inside `predict`); Zendesk key → connection/secret store.
- (4) Databricks App; browser never holds credentials; consent + downscoped forwarded token.
- (5) `agents.deploy()` after UC registration → endpoint + tracing + Review App + inference tables; Gateway: rate limits per group, safety/PII guardrails; monitoring: Safety @ sample_rate 1.0, Guidelines/Groundedness @ 0.1–0.2.

**WHAT TO NOTICE**
- Exactly ONE component earned "build it yourself" — and only because no managed/external option existed. That ratio (build 1, reuse 4) is the exam's worldview.
- Auth splits by entitlement, not by convenience: shared resources ride system auth; user-scoped data rides OBO.
- Every observability requirement mapped to configuration, not code.

**SELF-CHECK**
1. Zendesk retires its MCP server — what changes? (c) becomes custom MCP on Apps; the credential still never enters agent code.
2. Engineers report the agent shows accounts outside their region — which layer failed? (Identity: Genie/table access ran as app/system identity instead of OBO.)
3. Why not wrap Genie's Conversation API in your own custom MCP server? (Managed Genie MCP already exists — rebuilding a managed capability is the Q9 maintenance trap.)
