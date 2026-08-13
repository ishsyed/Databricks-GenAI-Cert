# IF YOU SEE X → THINK Y

120 exam-phrase-driven reflexes, grouped by domain. Drill these until the response
is automatic: the phrase on the left appears in the stem or an option; the thought
on the right should fire before you finish reading the choices. Rules derived from
the 10 official samples are marked ★.

---

## Domain 1 — Design Applications

1. "Compress a paragraph into one sentence" → **Summarization** (most specific task category, not text2text generation). ★
2. "Assign each item to one of N categories" → **Text classification** (label out, not text out).
3. "Pull structured fields out of free text" → **Extraction / structured generation** (`ai_extract` / Information Extraction).
4. "Answer questions using this provided passage" → **Question answering**, likely RAG if the passage must be found first.
5. "Output must always be valid JSON matching a schema" → format-eliciting prompt + **structured output** (`responseFormat: json_schema`).
6. "Q&A chatbot over our documents, with citations, minimal effort" → **Agent Bricks Knowledge Assistant**.
7. "Turn thousands of documents into a structured table" → **Agent Bricks Information Extraction** (one row per doc, defined schema).
8. "One assistant routing across our existing agents/endpoints/Genie" → **Multi-Agent Supervisor** (max 50 subagents; users need permission on each).
9. "Specialize a model for our domain text task without writing code" → **Agent Bricks Custom LLM** (≥100 inputs for auto-optimization).
10. "Complex custom orchestration / custom tools / our own framework" → **custom agent code** (Agent Framework, ResponsesAgent) — Agent Bricks won't fit.
11. "Compare a few models on prompts before building anything" → **AI Playground** (no-code prototyping).
12. "Answer depends on a specific value keyed by an ID (account, order, transaction)" → **structured table / tool lookup** — NOT more RAG documents, NOT fine-tuning. ★
13. "Model fails on general policy/product knowledge it was never given" → **add documents to the RAG corpus** — that's the case where more docs IS the fix. ★
14. "Facts change daily/weekly" → **retrieve at query time** (RAG or lookup); fine-tuning on volatile facts is always wrong.
15. "Need consistent brand tone / output format / domain jargon at scale" → **fine-tuning territory** (style and form, not facts).
16. "Multi-stage task: look up, then compute, then draft" → **ordered tools, one per capability**, chained by data dependency; clear tool descriptions drive routing.
17. "All inputs arrive as structured fields; no external knowledge needed" → **prompt template + LLM, no retriever** — don't gold-plate the chain.

## Domain 2 — Data Preparation

18. "Vector/record count exceeds the limit" → **chunking levers**: chunk size ↑, overlap ↓. Count = chunks, full stop. ★
19. "Switch to a smaller embedding model to reduce record count" → **trap** — dimension changes vector SIZE, never COUNT. ★
20. "Index storage/cost too high, dimensions are 3072" → NOW dimension matters — smaller-dim model shrinks bytes per row.
21. "50% overlap" in a scenario → red flag: massive duplication; cutting overlap is almost certainly one of the answers.
22. "Scanned images / .jpeg / .png / no text layer" → **pytesseract (OCR)**. ★
23. "pypdf returns empty strings" → scanned PDF, no text layer → **OCR path** (`pytesseract` / `ai_parse_document`).
24. "HTML pages with navigation boilerplate" → **BeautifulSoup**, strip nav/footer BEFORE chunking.
25. "Crawl a website" → **scrapy** (crawling ≠ parsing).
26. ".docx corpus" → **python-docx**; "many mixed formats" → **unstructured**.
27. "Retriever keeps returning header/footer/legal boilerplate" → **filter extraneous content in the prep pipeline** — repeated low-information text poisons similarity.
28. "Documents have clear sections/headings" → **structure-aware chunking**, not fixed-size windows.
29. "Chunks larger than the embedding model's context length" → **silent truncation** — content lost from the index; cap chunk size at embedding ctx.
30. "Precise matching but answers lack surrounding context" → **parent-document / small-to-big retrieval** (embed small, return parent).
31. "Where do chunks go before indexing" → **Delta table in UC** (id + text + metadata), **Change Data Feed on** (standard endpoints), then Delta Sync index.
32. "Measure whether the retriever finds the relevant docs" → **recall@k** (primary), precision@k, MRR/NDCG; MLflow judges `RetrievalRelevance` (no GT) / `RetrievalSufficiency` (GT).
33. "Top results are noisy; the best doc ranks 8th" → **re-ranking** (cross-encoder second stage) — precision fix, costs query latency.
34. "Improve retrieval with one argument, no new infra" → **built-in `databricks_reranker`** (overfetches ~50, <1 s, ~15% gain).
35. "Search bar needing <100 ms" → built-in reranker is WRONG; lightweight cross-encoder on custom serving (or no reranker).
36. "Users only ever query their own region/product subset" → **metadata filtering** — the biggest retrieval-quality lever, cuts search space 90%+.
37. "Which chunk size is best?" → **empirical**: try 256/512/1024, evaluate with retrieval metrics — never a fixed magic number.

## Domain 3 — Application Development

38. "Chunks ≤ N tokens; cost and latency matter more than quality" → **smallest embedding model with ctx ≥ N**. ★
39. "Embedding model options escalate context AND size" → match ctx to chunk size, then take the smallest — extra ctx/dims for short chunks is pure waste. ★
40. "4096-dim embeddings proposed" → think of the standing tax: ~10× storage + slower ANN forever.
41. "Which LLM for this app" + a metrics table → pick by the **stated constraint** (best under latency budget / cheapest above quality bar), not the top average.
42. "High-volume simple task (classify/extract/short summarize)" → **smallest model that passes eval**.
43. "Multi-step reasoning, tool orchestration" → **larger frontier model** is justified.
44. "Model card says non-commercial license" → **eliminate that model** for enterprise use, whatever its benchmark.
45. "Block harmful content on the endpoint with no app code" → **AI Gateway safety guardrails**.
46. "Prompt injection / malicious inputs" → Gateway guardrails + **least-privilege UC access** + input validation; "instruct the model to refuse" alone is never sufficient.
47. "ChatModel" in an option → **deprecated** — current answer is **ResponsesAgent** (ChatAgent = previous gen).
48. "Wrap an existing LangGraph/OpenAI-SDK agent for Databricks deployment" → **ResponsesAgent** implementing `predict`/`predict_stream`.
49. "Stream partial responses / show intermediate tool calls" → ResponsesAgent streaming (delta events → completed event).
50. "Natural-language questions over governed tables" → **Genie space** (curated tables + instructions + example SQL, runs on a SQL warehouse).
51. "Genie answers programmatically from my app" → **Conversation API**: start-conversation → **poll** messages → fetch query-result. It polls; it doesn't stream.
52. "Genie inside a multi-agent system" → `GenieAgent` (databricks-langchain) / managed Genie MCP server; declare `DatabricksGenieSpace` resource for auth.
53. "Genie gives wrong SQL" → **curation fix**: instructions, example queries, trusted assets — not a bigger model.
54. "Are we testing before release or watching after?" → **evaluation** = pre-deploy gate on curated data; **monitoring** = post-deploy sampled scorers on live traces.
55. "LangChain + Databricks endpoints/retrievers" → **`databricks-langchain`**: ChatDatabricks, DatabricksEmbeddings, VectorSearchRetrieverTool, UCFunctionToolkit.
56. "Exact SKUs/error codes missed; semantic queries fine" → **hybrid search** (`query_type="HYBRID"`, BM25+RRF) before any fine-tuning. ★
57. "Extract user intent/fields, then build the prompt" → prompt augmentation: labeled, delimited sections (context / data / question) — structure over concatenation.
58. "Sporadic dev/test traffic" → **pay-per-token**; "steady production, throughput guarantees, fine-tuned model" → **provisioned throughput**; "OpenAI/Anthropic through Databricks governance" → **external models**.
59. "Latency-sensitive but no provisioned commitment" → **priority pay-per-token**.

## Domain 4 — Assembling & Deploying

60. "Deploy an agent to an endpoint" (exam-era) → log (models-from-code) → register **UC** → **`databricks.agents.deploy()`**.
61. "What ships automatically with agents.deploy" → endpoint + Review App + tracing + inference tables + short-lived resource credentials.
62. "Deployed agent hits 403 on its index; notebook works" → **`resources` not declared at log_model** — auth passthrough only covers declared resources. ★
63. "RAG agent — which resources to declare" → BOTH the **vector search index** AND the **LLM serving endpoint** (plus warehouse/functions/Genie if used).
64. "Agent must respect each user's data permissions" → **on-behalf-of-user**: `AuthPolicy(system…, user…)` + `ModelServingUserCredentials` inside `predict` (identity known only at runtime).
65. "`WorkspaceClient` with user credentials in `__init__`" → **bug** — must be inside `predict`/`predict_stream`.
66. "Endpoint must control access to resources" → the endpoint's identity model: declared resources (system auth) or OBO scopes (user auth) — never ambient notebooks creds.
67. "150M+ vectors, latency critical" → check the arithmetic FIRST: 320M @768d fits **standard** — don't reflex to storage-optimized. ★
68. "Latency is the most critical metric" → **standard endpoint, hybrid OFF, reranker OFF**; accuracy only via fine-tuned embeddings (upfront cost). ★
69. "~1B vectors / cheapest per vector / nightly refresh ok" → **storage-optimized** (64M/VSU, triggered-only, +250 ms).
70. "+250 ms acceptable?" → the storage-optimized litmus question — if the scenario forbids latency, storage-optimized is out.
71. "Filters written as SQL strings ('price < 200')" → **storage-optimized** endpoint; dict filters → standard.
72. "Data changes every few seconds, index must follow" → **continuous sync** ⇒ standard endpoint (storage-optimized can't).
73. "Embeddings precomputed by our own pipeline" → **self-managed embeddings** Delta Sync (array<float> column); can't convert to managed later.
74. "We push vectors via API, no source table" → **Direct Vector Access index** (no auto-sync — you own updates).
75. "Keyword-only search, no embeddings, BM25" → **Full-Text Search index** (Beta, storage-optimized only).
76. "Dozens of small indexes" → **consolidate onto one endpoint** (50 indexes/endpoint) for cost.
77. "Score an entire table / nightly batch enrichment" → **`ai_query` in SQL**, whole table in ONE query, serverless. ★
78. "One bad row must not fail the batch job" → **`failOnError => false`** (per-row response + errorMessage struct).
79. "Manual micro-batching loop over the table" → **anti-pattern** — AI Functions handle parallelization/retries/scaling.
80. "Common task like translate/classify/parse PDF in SQL" → task-specific **AI Functions** (`ai_translate`, `ai_classify`, `ai_parse_document`) before generic ai_query.
81. "Agent needs durable multi-turn conversation state" → **Lakebase** (managed Postgres; LangGraph checkpointing + thread IDs).
82. "Per-user long-term memory, governed" → **managed agent memory** (Beta) — UC-securable memory stores, scopes bind end-user id.
83. "Online tables for state" → stale answer — superseded by Lakebase/managed memory.
84. "Prompt promotion dev→staging→prod, history, instant rollback" → **MLflow Prompt Registry versions + aliases**; load `prompts:/cat.sch.name@production`. ★
85. "Overwrite the prompt file/table in place" → **wrong** — overwrite destroys history, kills rollback. ★
86. "Git branches for prompt promotion" → wrong when runtime switching/rollback is required — no alias indirection, needs redeploy. ★
87. "Bad prompt shipped yesterday, fix NOW" → **repoint the production alias** — no deploy.
88. "Update the index as part of CI/CD" → job step: write Delta → **triggered sync** → run retrieval evals as the gate.
89. "Agent needs a tool Databricks already hosts (Vector Search / UC functions / Genie)" → **managed MCP server** — configure by URL, done. ★
90. "Third-party service already ships an MCP server, needs an API key" → **external MCP**; key in **Databricks Secrets / UC HTTP connection** — never in code. ★
91. "No existing MCP server covers our internal legacy system" → **custom MCP server on Databricks Apps** (streamable HTTP transport, `mcp-` name prefix).
92. "Write a wrapper service around a capability Databricks already offers" → **trap** — that's the maintenance burden the question forbids. ★
93. "Browser automation to fetch data for an agent" → trap — fragile, high-maintenance; use the purpose-built server. ★
94. "Where does the app's identity come from" → **per-app dedicated service principal**, OAuth creds auto-injected as `DATABRICKS_CLIENT_ID`/`SECRET`; explicit grants per resource.
95. "App must act as the signed-in user" → **`x-forwarded-access-token`** + declared OAuth scopes + user consent prompt.
96. "PAT in JavaScript / API key in the browser / public endpoint with embedded key" → **instant eliminate** — long-lived client-side credentials are always the planted trap. ★
97. "UI for the agent: custom vs meet-users-where-they-are" → Databricks App (custom, SSO, per-user auth) vs Slack/Teams bot (existing chat surface); Review App is for SME feedback, not end users.
98. "Higher QPS / stable low latency on a custom endpoint" → **route optimization** — at creation only, OAuth only (no PATs).
99. "Signature/input example/dependencies missing from the logged model" → deployment-time failure — the log_model completeness checklist is the answer.
100. "Pre/post-processing must run inside the endpoint" → **custom pyfunc** (`PythonModel` with `load_context`/`predict`).

## Domain 5 — Governance

101. "Mask PII in model responses, keep serving" → Gateway PII detection, **Mask** mode on output.
102. "Reject requests containing PII outright" → Gateway PII detection, **Block** mode on input.
103. "Redact a column for most users at query time" → **UC column mask** (SQL UDF); visibility of whole rows → **row filter**.
104. "Apply masking policies across hundreds of tables consistently" → **ABAC policies + governed tags** at catalog/schema level.
105. "Guardrails for embeddings or streaming output" → remember the exception: **output guardrails unsupported** there.
106. "Dataset license forbids commercial use" → exclude/replace the source — retrieval use does NOT waive licensing.
107. "Source text is problematic (PII/copyright/toxicity) but needed" → redact before indexing / substitute licensed or synthetic data / restrict via UC perms — least-destructive compliant option.
108. "Audit who accessed the model/prompt/dataset" → **Unity Catalog** governance (ACLs, lineage, audit) — the UC-backed option wins.

## Domain 6 — Evaluation & Monitoring

109. "No ground truth / no labeled data" → judges that still run: **RelevanceToQuery, RetrievalRelevance, RetrievalGroundedness, Safety, Guidelines**; eliminate Correctness/RetrievalSufficiency. ★
110. "Is the answer factually right vs the expected answer" → **Correctness** — REQUIRES `expectations` (prefer `expected_facts`).
111. "Did retrieval fetch everything needed for the expected answer" → **RetrievalSufficiency** — requires ground truth.
112. "Is the answer supported by the retrieved context / hallucination check" → **RetrievalGroundedness** — no ground truth, reads the trace.
113. "`mlflow.evaluate(model_type='databricks-agent')` / `@metric`" → **stale MLflow 2** — current: `mlflow.genai.evaluate(data, predict_fn, scorers)` / `@scorer`.
114. "Custom pass/fail check on responses" → **`@scorer`** function returning bool/float/str/Feedback; class-based Scorer = NOT usable in production monitoring.
115. "Run the same checks on live traffic" → register + start the scorer with **`ScorerSamplingConfig(sample_rate=…)`** (max 20 scorers/experiment; results as Feedback on traces).
116. "LLM judge too expensive in production" → **lower sample_rate** (0.05–0.2) + filter_string; keep Safety near 1.0.
117. "SME ratings wildly inconsistent" → **rubric + calibration first**; never average, never drop disputed cases, never substitute an unaligned LLM judge. ★
118. "Log every request/response of the endpoint, no code" → **inference tables** (AI Gateway path, UC Delta, ~1 h, 1 MiB cap); token/chargeback questions → `system.serving.endpoint_usage`; provider outage resilience → Gateway **fallbacks** (external models, 429/5xx, max 2); A/B or canary on external models → **traffic splitting**; per-team caps → **rate limits** (QPM/TPM, 20 max, more-restrictive wins).

## Coverage-audit additions (2026-08-07)

119. *(Domain 3)* "Manually review these responses — what do you check?" → the **six qualitative axes**: relevance · groundedness · correctness · completeness · format/tone · **safety** (toxicity, PII, injection symptoms). Fluency is the distractor attribute — a fluent answer can fail every axis. Wrong/made-up facts = **quality** issue; harmful content or leaked PII = **safety** issue. Codify the rubric into `Guidelines()` once it stabilizes.
120. *(Domain 6)* "Which metrics for THIS deployment?" → map the deployment goal, not a generic list: customer-facing chat → relevance + safety + groundedness + TTFT/latency + feedback rate; internal RAG search → retrieval metrics (recall@k, RetrievalRelevance/Sufficiency) + correctness on the labeled set; agentic workflow → tool-call correctness, task completion, step/loop counts; batch pipeline → throughput, cost per row, guideline adherence. Smaller model matching quality metrics at lower cost/latency → right-size down.
