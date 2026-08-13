# FINAL 24-HOUR REVISION — the last-day pass

Nothing new is learned today. This file compresses the whole prep into what earns
marks tomorrow: 40 rules, the numbers, the 10 official-sample rules, and two timed
passes (2-hour and 30-minute). If a rule here surprises you, that topic goes first.

---

## A. The 40 highest-yield rules

### Retrieval & Vector Search
1. Vector **COUNT** = chunking (size ↑, overlap ↓ ⇒ count ↓). Vector **SIZE** = embedding dimension. Never cross the axes.
2. **Standard** endpoint: low latency, high-QPS, continuous OR triggered sync, ~320M vectors @768d. **Storage-optimized**: ~1B vectors, +~250 ms, triggered sync ONLY, no high-QPS, SQL-string filters, ~7× cheaper.
3. "Latency is the most critical metric" ⇒ standard endpoint, hybrid OFF, reranker OFF; buy accuracy with a **fine-tuned embedding model** (cost lands upfront, zero at query time).
4. Map each accuracy lever to WHERE its cost lands: fine-tuned embeddings → upfront; hybrid/reranking → query latency; storage-optimized → latency+freshness. Choose levers whose cost lands where the scenario allows it.
5. Hybrid search = semantic + **BM25** fused by **RRF**; one parameter (`query_type="HYBRID"`); the fix for exact SKUs/error codes.
6. Built-in reranker `databricks_reranker`: overfetches ~50, <1 s, ~15% gain; for RAG at ~5 QPS; NOT for <100 ms search bars.
7. Reranking = second-stage **precision**; recall problems need corpus/chunking/hybrid fixes, not a reranker.
8. **Metadata filtering** is the biggest retrieval-quality lever (can cut search space 90%+).
9. Delta Sync (auto from Delta table, CDF required on standard) vs Direct Vector Access (you manage updates). Managed vs self-managed embeddings; self-managed can't convert to managed.
10. Freshness: "seconds" ⇒ continuous sync ⇒ standard endpoint. "Nightly/weekly" ⇒ triggered (storage-optimized OK).
11. Smallest embedding model whose **context length ≥ max chunk tokens**; extra ctx/dims for short chunks = pure cost.
12. Extraction by format: images → **pytesseract**; HTML → BeautifulSoup; crawl → scrapy; text-layer PDF → pypdf; DOCX → python-docx; mixed → unstructured; platform PDF → `ai_parse_document`.

### Design & data
13. ID-keyed volatile value ⇒ **structured lookup**. Unstructured knowledge ⇒ **RAG**. Style/format/domain language ⇒ **fine-tuning**. Fine-tuning is never for changing facts.
14. Most specific NLP task category wins: long→short = summarization; fixed labels = classification; fields out = extraction.
15. Agent Bricks fit: doc Q&A + citations = **Knowledge Assistant**; docs → table = **Information Extraction**; domain text specialization = **Custom LLM**; orchestrate existing agents = **Multi-Agent Supervisor** (≤50 subagents, users need perms on each). Anything custom → Agent Framework code.
16. Strip boilerplate (nav/footers/legal) BEFORE chunking — high-frequency low-information text poisons retrieval.

### Build & deploy
17. Current authoring interface: **ResponsesAgent** (ChatModel deprecated; ChatAgent previous gen). Implement `predict`/`predict_stream`.
18. Canonical deploy: log (models-from-code, **resources declared**) → register **UC** → **`agents.deploy()`** ⇒ endpoint + Review App + tracing + inference tables + short-lived creds.
19. Deployed agent 403 ⇒ missing **`resources=`** at log_model. RAG agents declare index AND LLM endpoint.
20. "Respect each user's permissions" ⇒ **on-behalf-of-user**: `AuthPolicy` + `ModelServingUserCredentials` **inside predict** (agents); `x-forwarded-access-token` + scopes + consent (Apps).
21. Apps identity = **per-app service principal**, OAuth creds auto-injected (`DATABRICKS_CLIENT_ID/SECRET`); explicit grants per resource.
22. Browser never holds credentials. UI → authenticated backend → endpoint. Any PAT/embedded-key option = instant eliminate.
23. MCP: **managed** (Vector Search / UC functions / Genie — zero setup) > **external** (credential stored by Databricks — Secrets / UC HTTP connection, never in code) > **custom** (only if nothing covers it; host on Databricks Apps, streamable HTTP).
24. Prompts: registry **versions (immutable) + aliases (mutable)**; load `prompts:/cat.sch.name@production`; promote/rollback = repoint alias, no redeploy. "Overwrite" = no rollback = wrong. Git alone = no runtime indirection.
25. Models in UC: 3-level names, versions + aliases (`models:/cat.sch.model@Champion`); no stages. Register needs CREATE MODEL; use needs EXECUTE.
26. Batch = **`ai_query`/AI Functions in SQL**, whole table in ONE query, serverless, `failOnError=false`; prefer `databricks-*` hosted endpoints. Never manual mini-batching, never a real-time endpoint loop.
27. Serving flavors: pay-per-token (dev/sporadic, ~2 QPS shared) · provisioned throughput (production/guarantees/fine-tuned models) · external models (third-party, Gateway-governed). Priority PPT sits between.
28. Conversation state ⇒ **Lakebase** (Postgres; LangGraph checkpointing). Long-term per-user memory ⇒ **managed memory stores** (UC securables). "Online tables" = stale answer.
29. Genie = NL over governed structured data; Conversation API is **polling** (start-conversation → poll message → fetch result); quality is curation (instructions, example SQL, trusted assets).
30. Route optimization: custom/feature endpoints only, set at creation, **OAuth only — no PATs**.

### Governance
31. PII at serving ⇒ Gateway PII detection **None/Block/Mask** (Block rejects, Mask redacts; output side unsupported for embeddings/streaming). PII in data ⇒ **UC column masks / row filters**, at scale via **ABAC + governed tags**.
32. Malicious inputs ⇒ Gateway safety filter + least-privilege UC access + input validation. Prompt instructions are not a security boundary.
33. License forbids commercial use ⇒ exclude/replace the source; retrieval use does not waive licensing.
34. Everything governable lives in **UC**: models, prompts, eval datasets, traces (Delta/OTel), memory stores. "Audited/governed" ⇒ the UC-backed option.

### Evaluation & monitoring
35. Ground truth required by **Correctness, RetrievalSufficiency, ToolCallCorrectness** ONLY. RelevanceToQuery, RetrievalRelevance, RetrievalGroundedness, Safety, Guidelines run without.
36. Current API: `mlflow.genai.evaluate(data, predict_fn, scorers)`; `@scorer` (not `@metric`); data = inputs/outputs/**expectations**; context read from the **trace**. `model_type="databricks-agent"` = stale.
37. **Evaluation** = pre-deploy gate on curated data. **Monitoring** = post-deploy sampled scorers on live traces (register → `start(ScorerSamplingConfig(sample_rate))`; ≤20 scorers/experiment; @scorer functions only, no class Scorers). Same scorers both phases.
38. SME disagreement ⇒ **rubric + calibration**; never average, never drop disputed cases, never crown an unaligned LLM judge. After calibration, an aligned judge scales it.
39. **Inference tables** = request/response payloads (UC Delta, ~1 h, 1 MiB cap, Gateway path recommended). **`system.serving.endpoint_usage`** = token counts/chargeback. Don't swap them.
40. Gateway: rate limits **QPM/TPM** (20 max, ≤5 group, more-restrictive wins; TPM not for custom models) · fallbacks **external only, max 2, on 429/5xx** · traffic splitting external · guardrails · usage tracking · inference tables.

---

## B. Numbers worth memorizing

| Number | Meaning |
|---|---|
| **45 Q / 90 min / $200 / 2 yr** | exam items, duration, fee, cert validity |
| **~320M @768d** (160M @1536, 80M @3072) | standard endpoint max vectors |
| **~1B @768d** | storage-optimized max vectors |
| **2M vs 64M** per VSU | standard vs storage-optimized density (32×) |
| **+~250 ms** | storage-optimized added query latency |
| **10–20×** | storage-optimized indexing speedup |
| **~7×** | storage-optimized cost advantage per vector |
| **4096** | max embedding dimension |
| **divisible by 16** | dim requirement on storage-optimized |
| **50** | indexes per endpoint |
| **10,000 / 200** | max results ANN / hybrid+full-text |
| **100 KB / 32,764 bytes** | max row size / embedding-source column |
| **~50 docs, <1 s, ~15%, ~5 QPS** | reranker overfetch, speed, quality gain, QPS sweet spot |
| **100 ms** | budget below which the built-in reranker is wrong |
| **2,000 rows / 20 expectations** | eval dataset caps |
| **~100K** | traces per MLflow experiment (why UC Delta storage is recommended) |
| **20 / ≤5** | Gateway rate limits per endpoint / group limits |
| **2, on 429/5xx** | max Gateway fallbacks, trigger codes |
| **~1 h / 1 MiB** | inference-table log delay / payload cap |
| **20** | scorers per experiment (production monitoring) |
| **15–20 min** | monitoring results delay on traces |
| **~2 QPS** | pay-per-token shared-tier ballpark (why it's not "high QPS") |
| **50 / explicit perms** | Multi-Agent Supervisor max subagents / user needs perms on each |
| **100 MB / 500 pages** | Knowledge Assistant file skip limits |
| **≥100** | inputs needed for Custom LLM auto-optimization |
| **≥3** | manual examples minimum for Custom LLM |
| **24 h** | billing stops after last index deletion |
| **100 ms(econd)s faster** | SP OAuth vs PAT on vector search queries |
| **(len+1)/4** | token estimate when model reports none |

---

## C. The 10 official-sample decision rules

1. **Q1 (A,B)** — Reduce record count ⇒ chunk size ↑ + overlap ↓. Smaller embedding model changes SIZE, not COUNT.
2. **Q2 (B)** — Answer is a value keyed by an ID ⇒ structured lookup table. Not RAG (policy ≠ this order's ETA), not fine-tuning (volatile facts), not prompt heuristics.
3. **Q3 (C)** — Scanned images ⇒ pytesseract. Match package to source format; bs4/pyquery=HTML, scrapy=crawl.
4. **Q4 (A)** — Cost+latency over quality ⇒ smallest embedding model with ctx ≥ chunk size (512/0.13GB/384d).
5. **Q5 (D)** — Paragraph → one sentence ⇒ Summarization. Most specific task category beats the umbrella term.
6. **Q6 (C)** — Latency critical, 100M vectors ⇒ STANDARD endpoint, hybrid+reranker OFF, fine-tuned embedding model (accuracy paid upfront, not per query).
7. **Q7 (B)** — Prompt promotion + rollback ⇒ MLflow prompt versions + aliases. "Overwrite" destroys history; Git has no runtime alias.
8. **Q8 (A)** — Browser UI + per-user permissions ⇒ authenticated app backend calls the endpoint; no long-lived tokens client-side. PAT-in-JS is the trap.
9. **Q9 (D,E)** — Managed MCP exists ⇒ use it (configure by type/identifier); external MCP with API key ⇒ key in Databricks Secrets referenced from config. Never rebuild (custom wrapper), never browser automation.
10. **Q10 (B)** — SME ratings inconsistent ⇒ rubric + calibration, then feed aligned labels into `mlflow.genai.evaluate()`. Never average, never unanimity-filter, never unaligned LLM judge.

Meta-pattern: ONE buried decisive constraint per question; distractors are real
techniques mismatched to it; multi-selects want two INDEPENDENT levers; security
options always contain a client-side-credential trap; "least code/maintenance" ⇒
the managed capability.

---

## D. The 2-hour version (T-24h to T-12h)

| Time | Do |
|---|---|
| 0:00–0:15 | Section A above, out loud. Mark any rule that surprises you. |
| 0:15–0:35 | Section C — re-derive each official answer from its constraint before reading the rule. |
| 0:35–1:05 | FLASHCARDS.md — starred (★) cards first, then the domains where mocks scored lowest. Recall, don't re-read. |
| 1:05–1:25 | IF_YOU_SEE_X_THINK_Y.md — Domains 3, 4, 6 (52% of the exam lives there). |
| 1:25–1:45 | MISTAKE_LOG survivors: recite the decision rule of every row that ever failed re-test. These are your likeliest exam-day errors. |
| 1:45–2:00 | Section B numbers — cover the right column, produce it from the left. Then stop. No new material after this. |

## E. The 30-minute version (morning of)

| Time | Do |
|---|---|
| 0:00–0:08 | Section C — the 10 sample rules + the meta-pattern line. |
| 0:08–0:18 | Section A rules 1–5, 13, 17–24, 35–40 (vector search config, lookup-vs-RAG, auth, prompts, judges, gateway — the historically hardest clusters). |
| 0:18–0:24 | Section B — only: 320M/1B, 2M/64M, +250 ms, triggered-only, ground-truth judge trio, 20/5 rate limits, 2 fallbacks 429/5xx, ~1 h/1 MiB. |
| 0:24–0:30 | Your personal weak-spot rules from the mistake log. Close the books. Read EXAM_DAY_STRATEGY.md checklist. Go. |

Final reminder: no penalty for guessing — every question gets an answer; find the
buried constraint before reading options; the managed capability beats the custom
build; the browser never holds a credential.
