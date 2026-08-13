# MOCK EXAM 5 — FINAL READINESS

**Databricks Certified Generative AI Engineer Associate (March 2026 exam version)**

- 45 questions. Time limit: **90 minutes** (set a timer before Question 1; the real exam is 45 scored items in 90 minutes).
- Single-select unless marked **(Choose TWO)** — this form has 6 multi-selects. Multi-selects score only when BOTH choices are correct.
- Calibrated to a live form: blueprint-weighted across all six domains, difficulty spread matching the real exam. Questions are shuffled — do not expect domain grouping.
- **No answers in this file.** Grade only after finishing, against `answers/MOCK_5_KEY.md`.
- Write your answers on paper or in a scratch file as you go. Flag-and-return is allowed, but do not exceed 2 minutes per question on the first pass.

---

**Q1.** A national public-health agency wants a Q&A chatbot over 4,000 clinical guidance PDFs stored in a Unity Catalog volume. Answers must include citations to the source documents, the team has no ML engineers available, and medical reviewers want to improve answer quality by giving natural-language feedback on examples. Which approach best fits?

- A. Agent Bricks Custom LLM trained on the guidance documents
- B. A custom LangGraph RAG agent authored with ResponsesAgent and deployed via `agents.deploy()`
- C. Agent Bricks Knowledge Assistant pointed at the UC volume
- D. A Genie space configured over the volume of PDFs

**Q2. (Choose TWO)** A pharmaceutical company's RAG corpus is chunked at 256 tokens with 50% overlap, producing roughly 190 million chunks. The Vector Search bill is far too high, and the platform team asks for the number of records in the index to be cut substantially without dropping source documents. Which TWO changes reduce the record count?

- A. Switch from a 1024-dimension embedding model to a 384-dimension model
- B. Increase chunk size from 256 tokens to 1,024 tokens
- C. Increase chunk overlap from 50% to 60%
- D. Reduce chunk overlap from 50% to about 10%
- E. Reduce `num_results` on `similarity_search` from 10 to 3

**Q3.** A SaaS engineering team is unsure when to use `mlflow.genai.evaluate()` versus production monitoring for their new support agent. Which statement correctly distinguishes the two?

- A. Evaluation runs before deployment against a curated dataset and acts as a quality gate; monitoring scores a sample of live production traces after deployment and surfaces regressions
- B. Evaluation runs on live traffic; monitoring runs on curated offline datasets in CI
- C. They are interchangeable — monitoring is simply evaluation executed on a schedule against the same static dataset
- D. Evaluation requires ground truth for every scorer, while monitoring never uses scorers

**Q4.** A logistics company's agent must call a third-party carrier-tracking API through an external MCP server that requires an API key. Following Databricks guidance, where should the credential live?

- A. As an environment variable defined in the agent's model serving configuration
- B. In the agent's source code, read from a constants module committed to the Git repo
- C. In the Unity Catalog HTTP connection backing the external MCP integration, so Databricks stores and refreshes the credential and the agent code never sees it
- D. In the agent's system prompt so the LLM can pass it to the tool when needed

**Q5. (Choose TWO)** An insurance team has SMEs curating `expectations` (with `expected_facts`) for their evaluation dataset. Which TWO built-in MLflow judges actually REQUIRE that ground truth to run?

- A. RetrievalGroundedness
- B. Correctness
- C. Safety
- D. RelevanceToQuery
- E. RetrievalSufficiency

**Q6.** A telecom call center wants each finished support call's transcript condensed into a single-sentence wrap-up note displayed in the CRM. Which NLP task category best matches this requirement?

- A. Text classification
- B. Named entity recognition
- C. Sentence segmentation
- D. Summarization

**Q7.** A legal-tech startup chunks contracts at up to 900 tokens per chunk. Cost and latency matter more than squeezing out maximum retrieval quality. Which embedding model should they select?

- A. Context length 512, 0.1 GB, 384 dimensions
- B. Context length 1,024, 0.3 GB, 512 dimensions
- C. Context length 8,192, 5 GB, 1,024 dimensions
- D. Context length 32,768, 14 GB, 4,096 dimensions

**Q8.** An airline's fare-search assistant queries a 70-million-vector index (768-dim embeddings) at roughly 60 QPS. p95 query latency is the team's most critical metric, and the fare data must sync continuously as prices change. Which Vector Search configuration is correct?

- A. Standard endpoint with continuous sync
- B. Storage-optimized endpoint with triggered sync, since it is cheaper per vector
- C. Storage-optimized endpoint with continuous sync for freshness
- D. Standard endpoint, but re-embed at 4,096 dimensions to improve ranking quality

**Q9.** A gaming platform's community chatbot runs on a pay-per-token Foundation Model API endpoint. Players are submitting jailbreak attempts and toxic prompts. The team wants these blocked at the platform level without redeploying the application. What should they do?

- A. Fine-tune the model to refuse toxic requests
- B. Enable AI Gateway guardrails safety filtering on the serving endpoint
- C. Set temperature to 0 so the model stops complying with jailbreaks
- D. Ship a keyword blocklist in the client application

**Q10.** A manufacturer receives supplier invoices as scanned .png and .tiff images. A first pass with pypdf returned empty strings for every file. Which Python package should the ingestion pipeline use instead?

- A. beautifulsoup4
- B. scrapy
- C. python-docx
- D. pytesseract

**Q11.** A telco's RAG assistant answers plan and policy questions well, but fails questions like "how many GB have I used this month?" even though usage data lives in governed Delta tables. What is the best fix?

- A. Export nightly usage CSVs and add them to the vector search index
- B. Fine-tune the LLM on recent usage snapshots
- C. Add a Genie space over the usage tables as a sub-agent and route structured account questions to it
- D. Increase `num_results` so more context is retrieved per question

**Q12.** An engineer must register a newly logged agent so it can be governed, versioned, and referenced by alias for deployment. Which is the correct Unity Catalog approach?

- A. Register to the workspace model registry and transition it through the Staging and Production stages
- B. Call `mlflow.set_registry_uri("databricks-uc")`, register with a three-level name like `prod.agents.support_bot`, and reference versions via aliases
- C. Copy the model artifacts into a UC volume and load them by path at serving time
- D. Skip registration — `agents.deploy()` accepts a run URI directly for production deployments

**Q13.** Four hospital SMEs rate agent answers weekly in MLflow, and their scores for identical responses vary wildly, making the evaluation data unusable. What should the team do FIRST?

- A. Average the four scores per response to smooth out the noise
- B. Keep only responses where all four SMEs agree
- C. Replace the SMEs with an LLM judge as the source of truth
- D. Define clear rubrics, calibrate the SMEs on shared examples, then feed the aligned labels into evaluation

**Q14.** A commercial real-estate firm holds 500,000 lease PDFs and needs a table with one row per lease: rent, start/end dates, parties, and a renewal-type field constrained to an enum. Minimal engineering effort is required. Which capability fits best?

- A. Agent Bricks Information Extraction with a defined output schema
- B. Agent Bricks Knowledge Assistant over the lease volume
- C. Agent Bricks Multi-Agent Supervisor orchestrating a lease-QA agent
- D. A Genie space over the raw PDF volume

**Q15. (Choose TWO)** An education platform wants to evaluate its retriever before touching generation quality. It has a labeled set of query → relevant-chunk pairs for part of the corpus. Which TWO are appropriate retrieval evaluation approaches?

- A. Compute recall@k against the labeled query→relevant-chunk pairs
- B. Compute BLEU between generated answers and reference answers
- C. Track tokens-per-second throughput of the embedding endpoint
- D. Run the RetrievalRelevance judge over traces for queries with no labels
- E. Measure the LLM's perplexity on the corpus

**Q16.** A team is starting a brand-new agent in 2026 and wants the currently recommended MLflow authoring interface, with streaming and tool-calling message support. Which do they use?

- A. ChatModel
- B. StringResponse
- C. ResponsesAgent
- D. ChatAgent

**Q17.** A media company must tag sentiment and topic for 20 million archived articles every night. Which approach is the most operationally simple and cost-effective on Databricks?

- A. Keep a provisioned throughput endpoint running and write custom Python that submits micro-batches of 100 articles
- B. Run a single `ai_query()` SQL statement over the whole table against a Databricks-hosted foundation model endpoint with `failOnError => false`
- C. Loop over rows on the driver, calling the serving REST API one article at a time
- D. Stand up a real-time streaming endpoint and replay the archive through it article by article

**Q18.** A healthcare provider serves a RAG endpoint whose generated (non-streaming) responses sometimes echo patient PII to a broad internal audience. The compliance requirement: redact PII from responses with no application code changes. Which control satisfies this?

- A. Apply Unity Catalog column masks to the source Delta tables
- B. Add the Safety judge to production monitoring so PII responses are flagged
- C. Enable AI Gateway PII detection on the endpoint with output mode set to Mask
- D. Add a regex-based post-processing step in the application before rendering

**Q19.** An energy utility is designing an outage-support agent with three tools: `verify_identity` (UC function), `outage_lookup` (structured status by account), and `policy_retriever` (vector search over restoration policies). Regulators require that outage details are never revealed before the caller's identity is verified; policies are only needed to explain restoration SLAs after status is known. Which tool design is correct?

- A. Register all three tools and run them in parallel on every turn to minimize latency
- B. Register all three with clear descriptions and orchestrate the sequence verify → lookup → retrieve, gating `outage_lookup` on a successful verification result
- C. Combine all three into a single tool so the LLM cannot call them out of order
- D. Put `policy_retriever` first so the agent always has context before touching account data

**Q20.** A nonprofit's summarizer produces long, discursive paragraphs, but the desired output is exactly three bullet-point takeaways. Which prompt change most reliably shifts the output?

- A. Add few-shot examples demonstrating the exact three-bullet format alongside an explicit format instruction
- B. Raise the temperature so the model explores different formats
- C. Fine-tune the model on bullet-formatted documents before trying anything else
- D. Increase `max_tokens` so the model has room to produce the bullets

**Q21.** Government regulations are stored as Markdown with deeply nested section headers. Fixed 512-token chunking splits legal clauses mid-section, and retrieved chunks lack context about which regulation part they came from. What is the best chunking change?

- A. Reduce the chunk size to 128 tokens for finer granularity
- B. Chunk per individual sentence
- C. Embed each full document as a single chunk
- D. Use structure-aware, header-based chunking that keeps sections intact and attaches section-path metadata

**Q22.** An agent that queries a Vector Search index and calls a foundation-model endpoint works in the development notebook but returns 403 authorization errors once deployed to Model Serving. What is the correct fix?

- A. Add a personal access token as an environment variable on the endpoint
- B. Grant all workspace users access to the index and endpoint
- C. Re-log the model declaring `resources=[DatabricksVectorSearchIndex(...), DatabricksServingEndpoint(...)]` so deployment provisions short-lived credentials, then redeploy
- D. Add retry-with-backoff around the failing calls

**Q23.** An online marketplace wants a custom check — "response cites at least one source URL" — enforced in offline evaluation AND run automatically against sampled production traffic, with minimal maintenance. What should they build?

- A. A class-based `Scorer` subclass, registered for production monitoring
- B. A `@scorer`-decorated function defined in a Databricks notebook, passed to `mlflow.genai.evaluate()` and then registered and started with a `ScorerSamplingConfig` for production
- C. A `@metric`-decorated function passed to `mlflow.evaluate(model_type="databricks-agent")`
- D. A nightly cron job that regex-scans the inference table and writes results to a custom Delta table

**Q24.** A retailer already runs a Knowledge Assistant endpoint (product docs), a Genie space (order tables), and a UC function calling the returns API. They want a single assistant that routes each customer question to the right one and synthesizes answers, with minimal code and per-sub-agent permission enforcement. Which option fits?

- A. A hand-built LangGraph supervisor deployed with `agents.deploy()`
- B. Consolidate all three sources into one large vector index behind one RAG agent
- C. Agent Bricks Custom LLM trained on transcripts from all three systems
- D. Agent Bricks Multi-Agent Supervisor with the three assets registered as sub-agents

**Q25. (Choose TWO)** A SaaS team must cut end-to-end latency of their RAG chatbot while keeping their evaluation quality bar. Which TWO changes directly reduce latency?

- A. Migrate the index from a standard to a storage-optimized Vector Search endpoint
- B. Switch to a smaller LLM that still meets the quality threshold on the eval set
- C. Enable the built-in `databricks_reranker` on every retrieval call
- D. Increase `num_results` from 5 to 20 for richer context
- E. Trim retrieved context — fewer, shorter chunks so the LLM processes fewer input tokens

**Q26.** An internal support portal on Databricks Apps lets employees query an agent endpoint about tickets. Each viewer may only see data they are entitled to, and security forbids long-lived tokens anywhere in the stack. What is the correct auth design?

- A. Enable user authorization so the app receives each user's downscoped token via the `x-forwarded-access-token` header, and have the app backend call the endpoint on the user's behalf
- B. Use only the app's service principal identity, granting it access to all ticket data
- C. Store a PAT in the frontend JavaScript and call the endpoint directly from the browser
- D. Make the serving endpoint public and embed a shared API key in the app config

**Q27.** A hotel group's RAG agent (about 3 QPS, response time dominated by LLM generation) retrieves plausible but imprecisely ranked passages. The team can tolerate up to ~1 second of extra retrieval time. What is the most appropriate quality lever?

- A. Reranking is unnecessary if the embedding model is good enough, so fine-tune embeddings first
- B. Reranking only functions when hybrid search is enabled, so switch `query_type` to HYBRID first
- C. Pass the built-in `databricks_reranker` in `similarity_search`, letting it overfetch ~50 candidates and rerank them for a meaningful quality lift
- D. Deploy a custom cross-encoder model on Model Serving and rerank client-side

**Q28.** A telco needs every request/response payload of its production agent endpoint captured automatically for debugging and future evaluation datasets — SQL-queryable and governed in Unity Catalog, with no application changes. What should be enabled?

- A. MLflow experiment tracing only, since experiments store all traces indefinitely
- B. AI Gateway-enabled inference tables on the endpoint, which log payloads to a UC Delta table within about an hour
- C. Client-side logging of payloads to CSV files in DBFS
- D. Verbose stdout logging on the serving container

**Q29.** An agricultural co-op needs the model to return strictly `{"field_id": ..., "crop": ..., "risk_level": ...}` for downstream parsing. Which prompt-engineering approach is most reliable?

- A. Instruct the model to output only JSON, specify the exact schema, and include a valid example response in the prompt
- B. Ask the model to "please respond with structured data"
- C. Set temperature to 0 and keep the prompt unchanged
- D. Let the model answer freely and extract fields with regex afterward

**Q30. (Choose TWO)** A pharma research agent needs (1) natural-language answers over UC-governed clinical-operations tables and (2) access to a legacy internal SOAP inventory service for which no MCP server exists anywhere. The team must minimize maintenance. Which TWO integration choices are correct?

- A. Build one custom MCP server that wraps both the tables and the SOAP service
- B. Cache the SOAP service's data into a Delta table nightly and query the copy
- C. Use the managed Genie MCP server over the clinical-operations tables
- D. Use browser automation to drive the inventory service's admin UI
- E. Build a custom MCP server on Databricks Apps (streamable HTTP transport) wrapping the SOAP service

**Q31.** A legal RAG app's evaluation shows low Correctness and failing RetrievalSufficiency, while RetrievalGroundedness passes. Traces reveal that retrieved chunks frequently cut clauses and liability tables in half. What is the right fix?

- A. Increase `num_results` so more of the fragmented chunks are retrieved
- B. Re-chunk with a structure-aware strategy (larger, clause/table-preserving chunks) and rebuild the index
- C. Switch the judge to a larger model so it scores the current answers more leniently
- D. Raise the generation temperature to let the model fill in missing clause details

**Q32.** A media startup wants to bulk-ingest articles scraped from third-party news sites into the RAG corpus behind its paid product. What must the team confirm FIRST?

- A. Nothing — internal RAG usage of public web content is always fair use
- B. That the system prompt credits each publisher, which satisfies attribution obligations
- C. That the sites' robots.txt allowed the crawler
- D. That the sources' licenses/terms permit commercial use of the content in their product, obtaining licensed data where they do not

**Q33.** A SaaS analytics team must pick a model from a model hub to summarize ~120K-token quarterly reports in a single pass; moderate summary quality is acceptable. Based on model-card metadata, which is the right choice?

- A. An 8B model with the best summarization benchmark and an 8K context window
- B. A mid-size model with a 200K context window and solid summarization scores
- C. A 400B flagship model with a 32K context window
- D. The model with the highest MMLU score, which has a 4K context window

**Q34.** An e-commerce team is creating a Delta Sync index with Databricks-managed embeddings on a standard Vector Search endpoint. Which prerequisite must be true of the source table?

- A. Change Data Feed is enabled on the source Delta table
- B. The table already contains a precomputed `array<float>` embeddings column
- C. The table is served from a storage-optimized endpoint
- D. The table is converted to an external table first

**Q35. (Choose TWO)** A SaaS platform's Foundation Model API spend is climbing. Leadership wants per-team cost attribution AND hard consumption limits. Which TWO actions deliver this?

- A. Enable AI Gateway usage tracking and analyze `system.serving.endpoint_usage`, passing `usage_context` for team attribution
- B. Disable inference tables to save on storage
- C. Migrate every workload to the largest provisioned throughput tier
- D. Configure AI Gateway rate limits (QPM/TPM) per user group on the endpoints
- E. Raise the temperature so responses finish in fewer tokens

**Q36.** A documentation chatbot's corpus was scraped from HTML pages, and retrieval keeps returning chunks full of navigation menus, cookie banners, and footer links. What is the correct remedy?

- A. Increase chunk size so boilerplate is diluted by real content
- B. Instruct the LLM in the system prompt to ignore navigation text
- C. Parse the HTML (e.g., with BeautifulSoup), strip navigation/footer/boilerplate, and re-chunk and re-index only the main content
- D. Increase `num_results` so some clean chunks are retrieved along with the noisy ones

**Q37.** A telco assistant should tailor answers using the customer's plan name, tenure, and the detected intent of their message. How should the prompt be constructed per request?

- A. Fine-tune a separate model for each customer segment
- B. Look up the customer's structured fields, classify the intent, and inject both into the prompt template before calling the LLM
- C. Use a larger model that can infer the user's plan from conversation style
- D. Ask the user to restate their plan details in every message

**Q38.** An experiment compares four chat models for a claims-processing assistant. The requirement: answer-quality score at least 0.85 and p95 latency at most 2 seconds — then minimize cost. Which model should be selected?

- A. Model W — quality 0.92, p95 3.4 s, $4.00 per 1K requests
- B. Model X — quality 0.84, p95 0.8 s, $1.00 per 1K requests
- C. Model Y — quality 0.87, p95 1.7 s, $2.00 per 1K requests
- D. Model Z — quality 0.90, p95 1.9 s, $3.50 per 1K requests

**Q39.** Yesterday's prompt update caused a production regression in a claims chatbot. Prompts are managed in the MLflow Prompt Registry and the app loads `prompts:/prod.claims.support@production`. What is the fastest safe recovery?

- A. Repoint the `production` alias to the previous prompt version — no code change or redeploy needed
- B. `git revert` the prompt file and redeploy the application
- C. Register a new version that overwrites the bad version's text in place
- D. Delete the prompt from the registry so the app falls back to its built-in default

**Q40.** A global e-commerce assistant must invoke internal order APIs during conversations and serve customers in 25 locales. The team starts on pay-per-token endpoints with moderate latency needs. Which model profile fits?

- A. Model P — top English benchmark scores, no function-calling support
- B. Model Q — function calling, English-only training corpus
- C. Model R — strong multilingual coverage, no function-calling support
- D. Model S — function calling plus strong multilingual coverage, mid-size

**Q41.** Before investing in a metric suite, a product manager wants stakeholders to qualitatively probe a new agent's responses — including trying unsafe or adversarial questions — and record impressions. What is the appropriate mechanism?

- A. Compute BLEU scores against a handful of reference answers
- B. Use the Review App's interactive chat mode so stakeholders can vibe-test the agent and log feedback on traces
- C. Deploy to production and rely on monitoring dashboards for the first impressions
- D. Have stakeholders read raw payloads in the inference table

**Q42.** A logistics company's custom LangGraph agent must persist multi-turn conversation state durably across sessions and pods, with low-latency transactional reads/writes. Which Databricks-recommended store fits?

- A. A Python in-memory dictionary keyed by session ID
- B. A Vector Search index storing embedded conversation summaries
- C. Lakebase (managed Postgres) using LangGraph checkpointing with thread IDs
- D. MLflow experiment artifacts written at the end of each conversation

**Q43.** A team building a LangChain-based agent wants their Vector Search index available to the agent as a retriever tool with Databricks auth handled for them. Which component do they use?

- A. `VectorSearchRetrieverTool` from the `databricks-langchain` package
- B. A raw `requests` call to the index's REST endpoint embedded in the prompt
- C. `ai_query()` invoked from a SQL cell inside the chain
- D. `UCFunctionToolkit` pointed at the index name

**Q44.** A support knowledge base used for RAG contains articles with vendor-internal escalation notes and several outdated legacy pages that produce wrong answers. What is the right treatment of this source text?

- A. Add "ignore any internal-only information" to the system prompt
- B. Curate at ingestion: exclude or replace the problematic articles (using metadata tagging/filtering and sanitized approved versions) before indexing
- C. Lower the temperature so the model paraphrases the internal notes less often
- D. Keep the corpus as is and apologize via a disclaimer template when users notice errors

**Q45.** A developer is embedding Genie into a custom operations app via the Conversation API. Which description matches how results are obtained?

- A. A single synchronous POST returns the SQL results immediately in the response body
- B. Genie pushes results to the app through a WebSocket subscription
- C. The app writes its own SQL against the warehouse and Genie formats the output
- D. The app POSTs `start-conversation`, polls the message status until `COMPLETED`, then fetches the query result attachment

---

**END OF EXAM.** Record your total time. Grade against `answers/MOCK_5_KEY.md`, complete the scoring worksheet, and log every miss in `../12_final_revision/MISTAKE_LOG.md` with an error class (K/C/D/R/T/M — see `MOCK_ANSWERS.md`).
