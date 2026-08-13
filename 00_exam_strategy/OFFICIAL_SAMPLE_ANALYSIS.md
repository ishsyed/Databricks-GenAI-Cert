# Official Sample Question Reverse Engineering (March 2026 guide)

All 10 official samples, analysed for the *style of reasoning* Databricks expects. Scenarios are paraphrased; the originals are in the PDF in `13_sources/`. Answer key (from the guide): 1 A,B · 2 B · 3 C · 4 A · 5 D · 6 C · 7 B · 8 A · 9 D,E · 10 B.

**Meta-pattern across all 10:** every question hides ONE decisive constraint in the middle of the scenario ("latency is their most critical metric", "least amount of lines of code", "must minimize maintenance overhead", "without exposing long-lived tokens"). Find that phrase first; it eliminates 2–3 options instantly. Distractors are always *real* techniques applied to the *wrong* constraint.

---

## Q1 — Vector record count too high [MUST KNOW]

- **Objective:** Apply a chunking strategy for a given document structure and model constraints.
- **Scenario:** 150M embeddings, vector DB caps at 100M. Pick TWO actions that reduce record count.
- **Key phrase:** "reduce the record count" — records, not bytes, not dimensions.
- **Answer: A (increase chunk size) + B (decrease overlap).**
- **Why:** record count = number of chunks. Bigger chunks ⇒ same corpus splits into fewer pieces. Less overlap ⇒ less duplicated text re-embedded ⇒ fewer chunks. 
- **Why distractors fail:** C (smaller chunks) and D (more overlap) both *increase* count. E (smaller embedding model) shrinks each vector's *dimension/bytes* but you still embed the same number of chunks — count unchanged.
- **Decision rule:** Vector COUNT is a function of chunking only (chunk size ↑, overlap ↓ ⇒ count ↓). Vector SIZE/storage is a function of embedding dimension. Never mix the two axes.
- **Fresh Q A:** A team's Delta Sync index costs too much because it stores 4× more rows than the corpus needs; chunks are 128 tokens with 50% overlap. Best two changes? → raise chunk size toward the embedding model's context limit; cut overlap to ~10–15%.
- **Fresh Q B:** An engineer proposes switching from a 1024-dim to a 384-dim embedding model "to fit under the index row limit." Why is this wrong? → dimension reduces storage per row, not row count; row limit is still breached.

## Q2 — Choosing the right knowledge source [MUST KNOW]

- **Objective:** Identify needed source documents for a RAG application.
- **Scenario:** Parts-selling assistant takes account_id + transaction_id; good on orders/billing, fails on shipping/arrival dates.
- **Key phrase:** the app already receives **transaction_id** — the missing answers are *per-transaction structured facts*, not general knowledge.
- **Answer: B — feature/lookup table keyed by transaction_id with invoice + expected delivery date.**
- **Why distractors fail:** A (vector store of shipping *policies*) gives generic policy text, not this order's ETA — semantic retrieval can't answer a keyed lookup. C (fine-tuning on arrival dates) bakes volatile per-order facts into weights — stale immediately, absurd operationally. D (prompt says "add 14 days") hardcodes a guess — wrong data, not an architecture.
- **Decision rule:** If the answer is a *specific value keyed by an ID*, use a structured table/tool lookup. RAG is for unstructured knowledge; fine-tuning is for style/format/domain language — never for volatile facts.
- **Fresh Q A:** A telco assistant answers plan-feature questions well but fails "when is MY next bill due?" — fix? → structured lookup by account_id, not more documents in the index.
- **Fresh Q B:** When is adding documents to the vector store the RIGHT fix? → when failures concern general explanatory knowledge (policy text, product manuals) absent from the corpus.

## Q3 — Extraction package selection (OCR) [MUST KNOW]

- **Objective:** Choose the appropriate Python package to extract document content.
- **Scenario:** Sources are scanned images (.jpeg/.png); want fewest lines of code.
- **Answer: C — pytesseract** (OCR on images).
- **Why distractors fail:** beautifulsoup + pyquery parse HTML/XML markup; scrapy crawls websites. None read pixels.
- **Decision rule:** Match package to *source format*: images/scans → OCR (pytesseract); HTML → BeautifulSoup; crawling → scrapy; PDFs with text layer → pypdf/pdfplumber; DOCX → python-docx; many formats at once → unstructured.
- **Fresh Q A:** Corpus = vendor invoices as scanned PDFs (no text layer). pypdf returns empty strings — why, and what instead? → no embedded text; OCR path (pytesseract/OCR-capable lib) required.
- **Fresh Q B:** Corpus = product pages saved as .html with heavy nav boilerplate → BeautifulSoup to parse + strip nav/footer before chunking.

## Q4 — Embedding model context length [MUST KNOW]

- **Objective:** Select embedding model context length based on documents, queries, optimization strategy.
- **Scenario:** Chunks ≤512 tokens; cost + latency beat quality. Options escalate context length AND model size (512/0.13GB/384d → 32768/14GB/4096d).
- **Key phrase:** "cost and latency are more important than quality" + "maximum of 512 tokens".
- **Answer: A — context 512, 0.13GB, 384 dims.**
- **Why:** the smallest model whose context length *covers the chunk size* wins; extra context/dimensions buy nothing for 512-token chunks and cost latency, memory, and vector-storage.
- **Why distractors fail:** B/C/D all satisfy the length requirement but violate the stated optimization (bigger model = slower + costlier; bigger dims = more storage + slower ANN search).
- **Decision rule:** Pick the SMALLEST embedding model whose context length ≥ max chunk tokens, unless quality is explicitly prioritized.
- **Fresh Q A:** Chunks up to 900 tokens, latency-sensitive: model X (ctx 512, tiny) vs Y (ctx 1024, small) vs Z (ctx 8192, huge)? → Y; X truncates, Z overpays.
- **Fresh Q B:** Why does choosing a 4096-dim embedding model raise serving cost even at identical model latency? → 10×+ vector storage and slower similarity search at query time.

## Q5 — NLP task category [MUST KNOW]

- **Objective:** Select the best LLM based on application attributes.
- **Scenario:** Compress a paragraph-long memo into a one-sentence gist for a UI field.
- **Answer: D — Summarization.**
- **Why distractors fail:** text2text generation is the umbrella (too generic when a precise category exists); Sentencizer just splits sentences; Text Classification outputs a label, not a sentence.
- **Decision rule:** Long text → short faithful text = summarization. Label from fixed set = classification. Fields pulled out = extraction/NER. Answer from context = QA. Pick the *most specific* matching task category.
- **Fresh Q A:** Route incoming support emails into 6 queues → text classification, not generation.
- **Fresh Q B:** Pull {merchant, amount, date} from receipts into JSON → (information) extraction / structured generation, not summarization.

## Q6 — Vector Search configuration [MUST KNOW — hardest sample]

- **Objective:** Configure vector search based on embeddings count, update frequency, latency, cost.
- **Scenario:** Retail search, ≤80 QPS, **latency is the most critical metric**, upfront development cost acceptable if accuracy improves *without harming latency*, 100M items.
- **Answer: C — fine-tune a custom embedding model, STANDARD vector search, hybrid + reranking OFF.**
- **Why:** the only accuracy lever that costs nothing at query time is a *better embedding model* (paid for upfront in development/training). Hybrid search and reranking both add per-query work ⇒ latency. Storage-optimized endpoints trade latency for scale/cost (~+250 ms, triggered-only sync, not for high-QPS — see `13_sources/research_vector_search_serving.md`); 100M ≤ standard's ~320M @768d capacity, so standard fits and is faster.
- **Why distractors fail:** A/B turn hybrid+reranking ON — accuracy at the price of the one forbidden resource (latency). B/D pick storage-optimized — higher latency and weaker QPS posture. A/B's off-the-shelf GTE Large also ignores "don't mind upfront cost to improve accuracy".
- **Decision rule:** Map each accuracy lever to WHERE it costs: fine-tuned embeddings → upfront cost, zero query-time cost; hybrid/reranking → query-time latency; storage-optimized → latency+freshness for scale/cost. Choose levers whose cost lands where the scenario says cost is acceptable.
- **Fresh Q A:** Same retailer, but 900M SKUs, nightly catalog refresh, relaxed latency, cost-sensitive → storage-optimized, triggered sync, hybrid ON acceptable.
- **Fresh Q B:** Search quality poor on exact part numbers ("XR-2200-B") while semantic queries fine; some latency headroom exists → enable hybrid (BM25 catches exact tokens) rather than fine-tuning first.

## Q7 — Prompt CI/CD [MUST KNOW]

- **Objective:** Apply CI/CD best practices (prompt promotion across environments).
- **Scenario:** dev→staging→prod gated promotion, version history, rollback.
- **Answer: B — MLflow prompt versions promoted via aliases.**
- **Why:** the Prompt Registry gives immutable versions + mutable aliases (e.g. `staging`, `production`); promotion = repoint alias, rollback = repoint alias back; apps load by alias so no redeploy.
- **Why distractors fail:** A (Git branches) versions *files* but has no runtime alias indirection — promotion requires redeploy, and rollback couples prompt to app release. C (JSON on CI runner, overwrite) destroys history — no rollback. D (overwrite Delta table) same overwrite flaw; Delta time travel is not a managed promotion/gating workflow.
- **Decision rule:** "Promote/rollback/version history" for prompts ⇒ MLflow Prompt Registry versions + aliases. Any answer containing "overwrite" loses rollback and is wrong.
- **Fresh Q A:** Prod regression traced to yesterday's prompt change; fastest safe recovery with MLflow registry? → repoint `production` alias to previous version — no code deploy.
- **Fresh Q B:** Why is Git alone insufficient even with PR review? → no runtime binding: serving code pinned to a commit needs rebuild/redeploy to change prompts; aliases decouple prompt lifecycle from app lifecycle.

## Q8 — Databricks Apps authentication [MUST KNOW]

- **Objective:** Develop an appropriate interactive user-facing interface (Apps, Slack, Teams…).
- **Scenario:** Support-agent Q&A app; corporate identity login; call Mosaic AI Agent endpoint with **no long-lived tokens in the browser**; answers must respect per-user permissions.
- **Answer: A — App backend calls the endpoint; user identity/permissions enforced via the app's authenticated context.**
- **Why:** Databricks Apps front with SSO/OAuth; the backend holds credentials (app service principal and/or on-behalf-of-user authorization) so nothing long-lived reaches the browser; per-user UC permissions ride the authenticated context.
- **Why distractors fail:** B (PAT in JavaScript) = long-lived secret shipped to every browser. C (public endpoint + embedded API key) = same leak, plus no per-user identity. D (public bucket) removes identity checks entirely — opposite of the requirement.
- **Decision rule:** Browser must never hold long-lived credentials; UI → authenticated app backend → endpoint. "Per-user permissions" ⇒ user identity (on-behalf-of), not just app identity.
- **Fresh Q A:** App identity vs user identity: analytics app must only show rows the *viewer* may see → on-behalf-of-user authorization; app SP identity would over-expose.
- **Fresh Q B:** Why isn't "expose the serving endpoint directly to the SPA with CORS" acceptable even short-term? → still needs a browser-held credential; endpoint auth ≠ user-level row authorization.

## Q9 — MCP integration [MUST KNOW]

- **Objective:** Integrate managed, external, and custom MCP servers.
- **Scenario:** Research agent needs (1) an internet data source that Databricks offers as a **managed MCP server**, and (2) an external API with an available **external MCP server** requiring a key. Minimize maintenance. Pick TWO.
- **Answer: D + E — configure the managed MCP server by type/identifier; deploy the external MCP server with its API key in Databricks Secrets, referenced from the MCP config.**
- **Why distractors fail:** A (custom wrapper server) is exactly the maintenance burden the scenario forbids — rebuilding what exists. B (browser automation to "navigate" to the resource) is fragile, high-maintenance, ignores the purpose-built managed server. C (UC external tables as cache) makes live data stale and isn't tool access at all.
- **Decision rule:** Managed exists & satisfies requirement → use managed. Third-party needed → external MCP with credentials in Databricks Secrets. Custom MCP only when no managed/external server covers the capability. Never rebuild; never hardcode keys.
- **Fresh Q A:** Agent needs UC-governed SQL answers + an internal legacy SOAP service no MCP server exists for → managed Genie MCP + custom MCP (hosted e.g. on Databricks Apps) for the SOAP wrapper.
- **Fresh Q B:** Where does the external MCP server's API key belong and why not env-hardcoded in the agent code? → Databricks Secrets (rotatable, access-controlled, not in code/repo/logs).

## Q10 — SME feedback consistency [MUST KNOW]

- **Objective:** Incorporate SME feedback to improve agent performance.
- **Scenario:** Four experts rate weekly samples in MLflow; ratings vary wildly for identical responses; evaluation data unreliable.
- **Answer: B — define clear rubrics, calibrate the SMEs, feed the aligned judgments into `mlflow.genai.evaluate()`.**
- **Why:** disagreement signals an under-specified *measurement instrument*, not bad raters. Fix the rubric, align raters on shared examples, then the labels are trustworthy inputs to evaluation.
- **Why distractors fail:** A (LLM judge as source of truth) replaces noisy human labels with an *uncalibrated* judge — you still have no ground truth to validate it against. C (average the scores) launders noise into a stable-looking but meaningless number. D (keep only unanimous cases) biases the set toward easy examples — exactly the disputed, hard cases are where the model needs improvement.
- **Decision rule:** High inter-rater disagreement ⇒ rubric + calibration FIRST. Never average away disagreement, never discard hard cases, never crown an LLM judge without human-aligned ground truth.
- **Fresh Q A:** After calibration, agreement is high; SME time is now the bottleneck → NOW an LLM judge aligned to the calibrated labels can scale scoring (humans audit samples).
- **Fresh Q B:** Two SMEs score "completeness" 1 and 5 on the same answer; what does that most likely indicate? → the dimension is undefined/ambiguous in the rubric, not that one SME is wrong.

---

## Style conclusions for question writing (used in `09_question_bank/`)

1. One buried decisive constraint per question; all options plausible in *some* scenario.
2. Multi-selects (Q1, Q9) = "pick the two independent correct levers."
3. Distractors recycle real techniques mismatched to the constraint (fine-tuning for volatile facts, reranking under latency pressure, averaging under disagreement).
4. Security questions always include one "credential in the client" trap.
5. "Least code / least maintenance / managed available" ⇒ the managed Databricks capability is the answer.
