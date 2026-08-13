# Question Bank — Domain 1: Design Applications (42 questions)

Original questions derived from the March 2026 exam guide objectives and current Databricks docs.
Style follows `00_exam_strategy/OFFICIAL_SAMPLE_ANALYSIS.md`: one buried decisive constraint per
scenario; distractors are real techniques mismatched to the constraint. No exam-dump content.

Objectives covered (Section 1, ≥3 scenario questions each):
1. Design prompts that elicit responses in a specifically described format — Q1–Q7
2. Select model tasks to accomplish a given business requirement — Q8–Q13
3. Select chain components for a desired model input and output — Q14–Q20
4. Translate business use case goals into inputs/outputs for the AI pipeline — Q21–Q27
5. Define and order tools that gather knowledge or take actions for multi-stage reasoning — Q28–Q34
6. When/how to use Agent Bricks (Knowledge Assistant, Multi-Agent Supervisor, Information Extraction) and the prompt/chain/RAG/agent/custom boundary — Q35–Q42

Tally: 11 easy · 25 medium · 6 hard. Multi-select ("Choose TWO"): Q5, Q13, Q19, Q25, Q32, Q41.

---

### Q1 [difficulty: easy] [objective: Design prompts that elicit responses in a specifically described format]
A GenAI engineer needs an LLM to always return a valid JSON object with the keys `category`, `priority`, and `summary`. Which prompting technique most reliably elicits this format?
A. Set temperature to 0 so the model becomes deterministic
B. Ask the model to "respond accurately and professionally"
C. Include the exact output schema in the instructions plus one or two few-shot examples of correctly formatted responses
D. Increase `max_tokens` so the model has room to complete the full JSON object
<details><summary>Answer</summary>

**Correct:** C

**Why:** Format adherence is driven by explicit format specification plus demonstration. Showing the schema tells the model *what* structure is required; few-shot exemplars show *exactly how* a compliant response looks, which is the strongest lever for structural compliance.

**Distractors:**
A — Temperature 0 makes sampling greedy/deterministic but does nothing to specify what the format should be; a deterministic wrong format is still wrong.
B — A quality/tone instruction contains no structural specification at all.
D — `max_tokens` prevents truncation; it cannot cause the model to adopt a schema it was never shown.

**Decision rule:** To get a specific format, *specify* the format and *demonstrate* it (schema + few-shot); sampling parameters control variability, not structure.
</details>

### Q2 [difficulty: easy] [objective: Design prompts that elicit responses in a specifically described format]
A zero-shot prompt asking for "a bulleted list of risks" returns inconsistently formatted output across calls (sometimes numbered lists, sometimes paragraphs). Why does adding two few-shot examples of the desired bullet format typically fix this?
A. Few-shot examples increase the model's effective context window
B. The examples act as in-context demonstrations that anchor the model's output distribution to the shown structure
C. Few-shot examples lower the model's temperature automatically
D. The examples fine-tune the model's weights for the formatting task
<details><summary>Answer</summary>

**Correct:** B

**Why:** In-context learning: exemplars in the prompt condition the model to continue in the demonstrated pattern, sharply narrowing the space of plausible output structures without any weight change.

**Distractors:**
A — Examples *consume* context; they don't enlarge it.
C — Sampling parameters are set by the caller, never altered by prompt content.
D — Few-shot prompting changes no weights; that is fine-tuning, a different (offline, costly) mechanism.

**Decision rule:** Few-shot = in-context demonstration (no training); it is the cheap, immediate lever for consistent structure.
</details>

### Q3 [difficulty: medium] [objective: Design prompts that elicit responses in a specifically described format]
An insurance company's claims-triage LLM returns JSON, but responses begin with conversational text like "Sure! Here is the triage result:" before the JSON block. The response body is passed directly to an automated downstream service that calls `json.loads()` on it, and the service is now throwing parse errors. What is the best prompt-design fix?
A. Set temperature to 0 to remove response variability
B. Add explicit instructions to return only the raw JSON object with no preamble, explanation, or code fences, and include a compliant example
C. Fine-tune the model on a corpus of JSON documents
D. Wrap the call in a retry loop that re-invokes the model until the output parses
<details><summary>Answer</summary>

**Correct:** B

**Why:** The buried constraint is that the *entire response body* is parsed. The failure is prose surrounding valid JSON, so the prompt must explicitly forbid any non-JSON content and demonstrate a bare-JSON response.

**Distractors:**
A — Temperature 0 makes the same preamble appear *consistently*; determinism doesn't remove the prose.
C — Fine-tuning is a heavyweight mechanism for a problem instructions solve; also JSON-corpus tuning teaches syntax the model already knows, not "no preamble."
D — Retrying treats the symptom at added latency/cost and may never converge, since nothing tells the model the preamble is the problem.

**Decision rule:** When a downstream parser consumes the whole response, the prompt must prohibit all extra-format content ("only the JSON, nothing else") — don't reach for tuning or retries before fixing the instruction.
</details>

### Q4 [difficulty: medium] [objective: Design prompts that elicit responses in a specifically described format]
A retail bank uses an LLM to tag support tickets with one of eight approved categories that feed a regulatory report. The model keeps inventing new category names like "card-dispute-misc" that don't exist in the taxonomy. Which prompt change addresses this?
A. Enumerate the eight allowed category values verbatim in the prompt and instruct the model to respond with exactly one of them and nothing else
B. Add chain-of-thought instructions so the model reasons before answering
C. Lower `top_p` so the model samples from fewer candidate tokens
D. Increase `max_tokens` so the category name is never cut off
<details><summary>Answer</summary>

**Correct:** A

**Why:** The output must come from a closed set. Enumerating the permitted values and constraining the response to exactly one of them turns an open-ended generation into a constrained selection, which is the standard fix for invented labels.

**Distractors:**
B — Chain-of-thought improves reasoning quality but does not constrain the final label to a fixed vocabulary — the model can reason its way to an invented label.
C — Restricting nucleus sampling narrows token choice but the model can still fluently emit an out-of-taxonomy label it considers likely.
D — Truncation isn't the failure mode; the labels are complete, just not in the taxonomy.

**Decision rule:** Closed label set ⇒ enumerate the allowed values in the prompt and demand exactly one; sampling knobs cannot enforce a vocabulary.
</details>

### Q5 [difficulty: medium] [objective: Design prompts that elicit responses in a specifically described format]
A logistics company's LLM output is consumed by an automated ETL job. Outputs currently vary: sometimes markdown-fenced JSON, sometimes JSON with a trailing explanation. Which TWO prompt changes most directly make the output machine-parseable? (Choose TWO)
A. Provide the exact target schema and a fully compliant example response in the prompt
B. Raise temperature so the model explores better formats
C. Add more retrieved context documents to the prompt
D. Instruct the model to output the JSON object only — no markdown code fences, no commentary before or after
E. Ask the model to "double-check its work" before responding
<details><summary>Answer</summary>

**Correct:** A, D

**Why:** Two independent levers: (A) specify and demonstrate the exact structure; (D) explicitly forbid the two observed contaminants (fences, commentary). Together they define what must appear and what must not.

**Distractors:**
B — Higher temperature *increases* output variability — the opposite of the requirement.
C — More context helps answer quality, not output structure; it can even crowd out format instructions.
E — "Double-check" is a vague quality nudge with no structural specification; the model may double-check and still fence the JSON.

**Decision rule:** Machine-parseable output = positive spec (schema + example) AND negative spec (forbid everything outside the format); pick the two levers that each independently attack the observed failure.
</details>

### Q6 [difficulty: medium] [objective: Design prompts that elicit responses in a specifically described format]
A field-service app renders the LLM's response directly into its UI with no post-processing. Product requires a markdown table with exactly the columns `Part`, `Qty`, `ETA` for every response. The current prompt says "present the parts information clearly." What should the engineer do?
A. Post-process the model output with a regex that extracts part information into a table
B. Switch to a larger model that produces more professional formatting
C. Rewrite the prompt to specify the required markdown table with the exact column headers, and include an example response containing one filled-in row
D. Ask the model to "format the response as a table if appropriate"
<details><summary>Answer</summary>

**Correct:** C

**Why:** The buried constraint is "rendered directly with no post-processing" — the model itself must emit the exact table. "Clearly" is unspecified; the fix is to state the precise structure (headers, markdown table syntax) and demonstrate it with an example row.

**Distractors:**
A — Real technique, but the scenario states there is no post-processing layer; adding one changes the architecture when a prompt fix suffices.
B — Model size improves capability, not knowledge of an unstated requirement; a larger model still can't guess the three column names.
D — "If appropriate" delegates the formatting decision back to the model — the requirement is unconditional.

**Decision rule:** When output is rendered verbatim, the prompt must fully and unconditionally specify the structure — never leave format to the model's judgment with words like "clearly" or "if appropriate."
</details>

### Q7 [difficulty: hard] [objective: Design prompts that elicit responses in a specifically described format]
A credit-decisioning assistant must produce carefully reasoned recommendations, and evaluation showed that suppressing intermediate reasoning measurably degrades decision quality. The serving layer, however, parses the model's entire response as JSON and rejects any request whose body is not a single valid JSON object. How should the engineer reconcile these requirements in the prompt design?
A. Instruct the model to think step by step in plain text and then append the JSON object at the end of the response
B. Instruct the model to return a single JSON object whose schema includes a dedicated `reasoning` field for the step-by-step analysis alongside the decision fields
C. Remove the reasoning instructions so the response is a clean, minimal JSON object
D. Keep the current prompt and raise temperature so the model finds a workable compromise between reasoning and format
<details><summary>Answer</summary>

**Correct:** B

**Why:** Two constraints must both hold: reasoning must happen in-band (it improves quality) and the whole body must be one JSON object. Putting the chain-of-thought *inside* the schema as a `reasoning` field satisfies both — the model still reasons before emitting the decision fields, and the response stays parseable.

**Distractors:**
A — Classic CoT-then-answer layout, but plain-text reasoning before the JSON makes the body invalid JSON — it violates the stated parser constraint.
C — Restores parseability by sacrificing the measured quality gain from reasoning; the scenario says suppressing reasoning degrades decisions.
D — Temperature cannot negotiate between two hard requirements; it just adds variance.

**Decision rule:** When reasoning is required but the whole response must be structured, move the reasoning *into* the structure (a dedicated field or a separate upstream step) — never interleave free text with the parsed format.
</details>

---

### Q8 [difficulty: easy] [objective: Select model tasks to accomplish a given business requirement]
A utilities company wants each multi-page incident report condensed into a two-sentence digest for an on-call dashboard. Which model task best matches this requirement?
A. Text classification
B. Summarization
C. Named entity recognition
D. Sentence splitting (sentencization)
<details><summary>Answer</summary>

**Correct:** B

**Why:** Long text in, short faithful text out is the definition of summarization — the most specific task category matching the requirement.

**Distractors:**
A — Classification outputs a label from a fixed set, not a prose digest.
C — NER pulls out entities (names, dates); it doesn't condense meaning into sentences.
D — Sentencization merely splits existing text at sentence boundaries; it generates nothing.

**Decision rule:** Long text → short faithful text = summarization; always pick the most specific task category that fits.
</details>

### Q9 [difficulty: easy] [objective: Select model tasks to accomplish a given business requirement]
A SaaS vendor receives thousands of inbound support emails daily and must route each to exactly one of six specialist queues. Which model task should the design specify?
A. Text generation
B. Summarization
C. Text classification
D. Machine translation
<details><summary>Answer</summary>

**Correct:** C

**Why:** Mapping an input document to one label from a fixed set of six queues is exactly text classification.

**Distractors:**
A — Generation produces open-ended text; routing needs a constrained label, and free text would then need a second mapping step.
B — A summary still has to be routed; it doesn't produce the queue decision.
D — Translation changes language, irrelevant to routing.

**Decision rule:** Output is one label from a fixed set ⇒ classification, never generation.
</details>

### Q10 [difficulty: medium] [objective: Select model tasks to accomplish a given business requirement]
An accounts-payable team wants `{vendor_name, invoice_total, due_date, po_number}` pulled from each incoming invoice and loaded into a downstream ERP system as structured records. Which model task should the pipeline be designed around?
A. Summarization of each invoice into a short paragraph
B. Information extraction producing the defined fields as structured output
C. Sentiment analysis of the invoice text
D. Open-ended text generation describing the invoice
<details><summary>Answer</summary>

**Correct:** B

**Why:** The requirement is specific named fields lifted out of unstructured documents into a structured record — information extraction (entity/field extraction with a schema), which downstream systems can ingest directly.

**Distractors:**
A — A prose paragraph would still need parsing to recover the four fields; summarization discards the field structure the ERP needs.
C — Sentiment yields an attitude label; invoices have no useful sentiment dimension.
D — Free-form description is the least structured possible output for a structured-record requirement.

**Decision rule:** "Pull these named fields out of documents into rows" = extraction with a schema; summarization compresses meaning, extraction preserves fields.
</details>

### Q11 [difficulty: medium] [objective: Select model tasks to accomplish a given business requirement]
An internal helpdesk tool takes an employee's question together with the single most relevant knowledge-base article (already retrieved) and must produce a direct answer grounded in that article. Which task category does the LLM perform in this design?
A. Question answering over provided context
B. Document summarization
C. Topic modeling
D. Text classification
<details><summary>Answer</summary>

**Correct:** A

**Why:** Given a question plus a context passage, producing the answer supported by that passage is (reading-comprehension style) question answering — the generation step of a RAG pattern.

**Distractors:**
B — Summarizing the article would compress everything, not answer the specific question asked.
C — Topic modeling discovers themes across a corpus; it operates on many documents and returns topics, not answers.
D — There is no fixed label set; the output is free-form but grounded text.

**Decision rule:** Question + supporting context → grounded answer = QA; if no question drives the output, it's summarization.
</details>

### Q12 [difficulty: medium] [objective: Select model tasks to accomplish a given business requirement]
A consumer-electronics brand wants every product review scored as positive, negative, or neutral to feed a weekly brand-health dashboard consumed by an automated reporting job. Which task selection is correct?
A. Text generation with a prompt asking for "thoughts on the review"
B. Summarization of each review
C. Named entity recognition on product mentions
D. Sentiment classification into the three fixed labels
<details><summary>Answer</summary>

**Correct:** D

**Why:** The buried constraint is the automated dashboard: it needs one of three fixed values per review. Sentiment analysis is classification into a small fixed label set — the most specific matching task.

**Distractors:**
A — Open-ended "thoughts" cannot be aggregated by an automated job without another parsing/classification pass.
B — A summary preserves content but produces no positive/negative/neutral signal.
C — Extracting product names identifies *what* is discussed, not *how* the customer feels.

**Decision rule:** Downstream aggregation over a small fixed label set ⇒ (sentiment) classification; generation is wrong whenever the consumer is a machine expecting labels.
</details>

### Q13 [difficulty: medium] [objective: Select model tasks to accomplish a given business requirement]
A global airline records support calls in 40+ languages. Compliance requires that an English version of every transcript be stored verbatim (content-complete, not condensed), and each transcript must be tagged with the language originally spoken. Which TWO model tasks does the pipeline require? (Choose TWO)
A. Summarization
B. Machine translation
C. Language identification (classification)
D. Named entity recognition
E. Sentence splitting
<details><summary>Answer</summary>

**Correct:** B, C

**Why:** Two independent requirements map to two tasks: "English version stored verbatim" ⇒ translation (content-preserving language conversion); "tagged with the language spoken" ⇒ language identification, a classification task.

**Distractors:**
A — "Verbatim, not condensed" explicitly rules out summarization — a real technique excluded by the buried constraint.
D — No requirement asks for entities to be extracted.
E — Splitting sentences serves neither the translation nor the tagging requirement.

**Decision rule:** Decompose the business requirement into atomic capabilities and map each to its most specific task; watch for words like "verbatim" that eliminate compression tasks.
</details>

---

### Q14 [difficulty: easy] [objective: Select chain components for a desired model input and output]
In a RAG chain, which component converts the user's question into the numeric representation used to search the vector index?
A. The output parser
B. The prompt template
C. The embedding model
D. The foundation LLM that generates the final answer
<details><summary>Answer</summary>

**Correct:** C

**Why:** The embedding model maps query text to a dense vector; similarity search then compares it against the stored chunk vectors.

**Distractors:**
A — Output parsers structure the *end* of the chain, after generation.
B — The prompt template assembles text for the LLM; it produces no vectors.
D — The generator LLM consumes retrieved context; it doesn't perform the vector encoding for retrieval.

**Decision rule:** Text → vector for similarity search is always the embedding model's job — and it must be the same model family used to build the index.
</details>

### Q15 [difficulty: easy] [objective: Select chain components for a desired model input and output]
What is the role of the prompt template component in a retrieval-augmented chain?
A. It ranks the retrieved chunks by relevance
B. It merges the user's question and the retrieved context into the final input string sent to the LLM
C. It stores conversation history between turns
D. It validates that the LLM's response matches a schema
<details><summary>Answer</summary>

**Correct:** B

**Why:** The template defines the fixed instruction scaffolding with placeholders (e.g., `{context}`, `{question}`) that are filled at runtime — it is the assembly point between retrieval and generation.

**Distractors:**
A — Ranking is the retriever's (or a reranker's) job, upstream of the template.
C — That is the memory component.
D — That is the output parser, downstream of the LLM.

**Decision rule:** Prompt template = the runtime assembler of instructions + variables into the LLM input; it neither retrieves, remembers, nor validates.
</details>

### Q16 [difficulty: medium] [objective: Select chain components for a desired model input and output]
A telecom's chain answers billing questions correctly, but its raw text output is handed straight to the billing system, which expects `{account_id, adjustment_amount, reason_code}`. Integration keeps failing on free-text responses. Which chain component is missing?
A. A retriever with higher top-k
B. A conversation memory module
C. An output parser that converts the LLM response into the required structured fields
D. A second LLM that reviews the first LLM's answer
<details><summary>Answer</summary>

**Correct:** C

**Why:** The desired chain *output* is a structured record, but the chain currently ends at raw generation. An output parser (typically paired with format instructions) is the component that turns model text into validated structured fields.

**Distractors:**
A — Retrieval depth affects answer content quality; the answers are already correct.
B — Memory addresses multi-turn context, not output structure.
D — A reviewer LLM adds cost and latency and still ends in unstructured text unless a parser is added anyway.

**Decision rule:** Work backward from the required chain output: structured consumer ⇒ output parser at the chain's end; don't fix a structure problem with retrieval or extra models.
</details>

### Q17 [difficulty: medium] [objective: Select chain components for a desired model input and output]
Users of an HR assistant complain that when they ask a follow-up like "and how many days do I get?", the assistant responds as if it were a brand-new conversation. Each request currently sends only the latest user message through the chain. Which component should be added?
A. A conversation memory component that injects prior turns into the model input
B. A larger-context LLM
C. A reranker over the retrieved chunks
D. A stricter output parser
<details><summary>Answer</summary>

**Correct:** A

**Why:** The failure is losing dialogue state: nothing carries earlier turns into the current call. A memory component (chat history buffer/summary injected via the prompt template) restores the referent for follow-up questions.

**Distractors:**
B — A bigger window is pointless when the history is never sent — capacity isn't the bottleneck, plumbing is.
C — Reranking improves which chunks are chosen for the (still context-free) query; it can't recover what "days" refers to.
D — Output structure is unrelated to conversational continuity.

**Decision rule:** "Follow-ups treated as new conversations" ⇒ missing memory/history component, not model size or retrieval quality.
</details>

### Q18 [difficulty: medium] [objective: Select chain components for a desired model input and output]
A legal research chain must display, under every answer, the titles and section numbers of the source documents used. The current retriever returns only the raw chunk text. What is the correct component-level change?
A. Prompt the LLM to recall which documents it was trained on
B. Configure the retriever to return chunk metadata (title, section) and pass it through the prompt template so the generation step can cite it
C. Add a summarization step after generation to compress the answer
D. Fine-tune the LLM on the legal corpus so citations become unnecessary
<details><summary>Answer</summary>

**Correct:** B

**Why:** Citations must trace to what was *retrieved at query time*. That requires the retriever to surface metadata alongside chunk text and the template to carry it into generation (and/or the response assembly), so the cited sources are exactly the grounding documents.

**Distractors:**
A — Training-data recall is unreliable and unrelated to which documents grounded *this* answer — a hallucination generator.
C — Compression is orthogonal and would more likely destroy citation detail.
D — Fine-tuning bakes knowledge into weights, making provenance *less* traceable — the opposite of a citation requirement.

**Decision rule:** Source attribution is a metadata-flow problem: retrieve metadata with the chunks and thread it through the chain; never ask the model to invent provenance.
</details>

### Q19 [difficulty: medium] [objective: Select chain components for a desired model input and output]
An engineering team has a minimal chain — prompt template → LLM — for an internal assistant. New requirements: answers must be grounded in the company's engineering wiki, and responses must be emitted as JSON for a downstream service. Which TWO components should be added? (Choose TWO)
A. A retriever over an index of the wiki content
B. A second LLM for creative rewriting
C. A translation step
D. An output parser enforcing the JSON structure
E. A conversation memory buffer
<details><summary>Answer</summary>

**Correct:** A, D

**Why:** Each new requirement maps to one component: grounding in the wiki ⇒ a retriever feeding context into the template; JSON output for a service ⇒ an output parser at the chain's tail. These are independent levers, one per requirement.

**Distractors:**
B — No requirement calls for stylistic rewriting; it adds cost with no mapped need.
C — No multilingual requirement exists.
E — Real component, but nothing in the scenario mentions multi-turn continuity — memory solves a requirement that wasn't stated.

**Decision rule:** Map each stated I/O requirement to exactly one chain component (grounding→retriever, structure→parser); reject components that answer requirements the scenario never made.
</details>

### Q20 [difficulty: hard] [objective: Select chain components for a desired model input and output]
A product-support RAG chain performs well on first questions but badly on follow-ups: after "Tell me about the X200 router," the follow-up "what about its battery?" retrieves battery articles for unrelated products. Chat history is already included in the *generation* prompt, but the retrieval step embeds only the raw latest user message. Latency budget allows one additional model call. What is the best design change?
A. Increase the retriever's top-k so the right chunks are likely included anyway
B. Switch the generator to a model with a longer context window
C. Add more chunk overlap when building the index
D. Insert a query-transformation step that rewrites the latest message plus history into a standalone query (e.g., "X200 router battery") before the retriever
<details><summary>Answer</summary>

**Correct:** D

**Why:** The buried constraint is that *retrieval* sees only the raw follow-up — the referent ("its" = X200) is invisible to the embedding step even though generation has history. A history-aware query rewriter placed *before* the retriever restores the missing entity; the one-extra-call latency budget explicitly permits it.

**Distractors:**
A — Top-k widens an already misdirected search — "battery" chunks for other products fill the extra slots.
B — Generation isn't the failing stage; the wrong chunks arrive no matter how much context the generator can hold.
C — Overlap changes chunk boundaries at indexing time; it cannot inject the missing product name into the query.

**Decision rule:** Diagnose which *stage* lacks the information: if retrieval embeds an under-specified query, fix the query (condense history into a standalone question) upstream of the retriever — not the generator, not the index.
</details>

---

### Q21 [difficulty: easy] [objective: Translate business use case goals into a description of the desired inputs and outputs for the AI pipeline]
Why should a GenAI engineer define the pipeline's exact inputs and outputs before selecting models or architecture?
A. Because model selection is only possible after the vector index is built
B. Because the I/O definition determines the model task, the data that must be prepared, and the metrics the system will be evaluated against
C. Because Databricks requires an input signature before any workspace resources can be created
D. Because prompts cannot be written until an endpoint exists
<details><summary>Answer</summary>

**Correct:** B

**Why:** The I/O contract is the design anchor: what comes in and what must come out dictates the task category, the source data and preparation, the components required, and how success is measured. Everything downstream derives from it.

**Distractors:**
A — Index construction is a data-prep activity that itself depends on knowing the I/O, not the reverse.
C — Model signatures matter at logging/serving time; they are not a prerequisite for workspace resources.
D — Prompts can be drafted and tested long before any endpoint exists (e.g., in AI Playground).

**Decision rule:** Design flows from the I/O contract outward: inputs/outputs → task → data → components → evaluation.
</details>

### Q22 [difficulty: medium] [objective: Translate business use case goals into a description of the desired inputs and outputs for the AI pipeline]
A telecom's business goal is to cut average handle time for support agents, and policy states that agents must remain accountable for every message sent to a customer. Which input/output definition correctly translates this goal?
A. Input: customer message; Output: reply sent automatically to the customer
B. Input: the entire knowledge base; Output: a fine-tuned model
C. Input: ticket text plus conversation history; Output: a suggested draft reply presented to the agent for review and editing
D. Input: ticket text; Output: a sentiment score for the customer
<details><summary>Answer</summary>

**Correct:** C

**Why:** The buried constraint is agent accountability — the human must stay in the loop. Drafting (not sending) directly attacks handle time while keeping the agent as sender. Inputs include history because a useful draft needs the conversation state.

**Distractors:**
A — Auto-send optimizes the same metric but violates the stated accountability policy — right goal, forbidden output.
B — Confuses pipeline I/O with build-time artifacts; a fine-tuned model is not a runtime output of the pipeline.
D — Sentiment is a real output for other use cases but doesn't reduce drafting time.

**Decision rule:** Translate the goal into runtime I/O and honor stated human-in-the-loop constraints: "human remains accountable" ⇒ the output is a *draft for review*, never an auto-sent message.
</details>

### Q23 [difficulty: medium] [objective: Translate business use case goals into a description of the desired inputs and outputs for the AI pipeline]
An operations VP asks for "insights from our 10,000 monthly support call transcripts." The insights will be consumed by an automated BI dashboard refreshed weekly. Which output specification is correct for this pipeline?
A. A conversational chatbot interface over the transcripts
B. One long narrative report per month written in prose
C. An email digest sent to the VP after every call
D. A structured record per call (e.g., topic, sentiment, resolution status) written to a table the dashboard queries
<details><summary>Answer</summary>

**Correct:** D

**Why:** The buried constraint is the consumer: an automated BI dashboard needs queryable structured rows, so the per-call output must be a fixed-schema record landed in a table. "Insights" becomes concrete fields aggregated by the dashboard.

**Distractors:**
A — A chatbot serves interactive humans; dashboards cannot query a chat UI.
B — Prose defeats automated aggregation; someone would have to re-extract structure from it.
C — Per-call emails to one person neither scale to 10,000 calls nor feed a dashboard.

**Decision rule:** Specify outputs for the *consumer*: machine/dashboard consumer ⇒ structured records in a table; human-interactive consumer ⇒ conversational or prose output.
</details>

### Q24 [difficulty: medium] [objective: Translate business use case goals into a description of the desired inputs and outputs for the AI pipeline]
An e-commerce assistant receives `customer_id` and `order_id` with every request. It answers product and return-policy questions well but fails whenever customers ask "where is my order?", because expected-delivery data exists only in an internal fulfillment system. What must be added to the pipeline's *input* design?
A. A structured lookup that fetches shipment status and expected delivery date keyed by the provided order_id
B. More return-policy documents in the vector index
C. A prompt instruction telling the model to estimate delivery as order date plus five business days
D. Fine-tuning the model on historical delivery dates
<details><summary>Answer</summary>

**Correct:** A

**Why:** The buried clue is that the request *already carries order_id* — the missing answers are per-order structured facts. The pipeline input spec must include a keyed lookup against the fulfillment data; retrieval over documents can't produce this order's ETA.

**Distractors:**
B — Policy documents answer generic questions, not "this order's" status — semantic retrieval can't do a keyed lookup.
C — Hardcoding an estimate fabricates data; it's a guess dressed as an answer.
D — Fine-tuning bakes volatile per-order facts into static weights — stale on arrival and operationally absurd.

**Decision rule:** If the failing questions need a specific value keyed by an ID the pipeline already receives, add a structured data input/lookup — not documents, not weights, not heuristics.
</details>

### Q25 [difficulty: medium] [objective: Translate business use case goals into a description of the desired inputs and outputs for the AI pipeline]
A CHRO asks for "GenAI to improve new-hire onboarding." Before proposing any architecture, which TWO questions must the engineer answer to turn this goal into a pipeline specification? (Choose TWO)
A. Which GPU type will serve the model?
B. What inputs will the system receive at runtime (e.g., a new hire's question, their role and start date)?
C. What chunk size should the vector index use?
D. What output must the system produce, in what format, and who or what consumes it?
E. Which LLM vendor has the best benchmark scores this quarter?
<details><summary>Answer</summary>

**Correct:** B, D

**Why:** Translating a business goal into a pipeline spec means pinning the runtime I/O contract: what arrives as input, and what must be produced for which consumer in what format. Those two answers define the task, the data, and the evaluation.

**Distractors:**
A — Infrastructure sizing follows the design; it can't precede knowing what the system does.
C — Chunking is a data-prep decision that presupposes a retrieval design, which presupposes the I/O spec.
E — Model choice is meaningful only once the task derived from the I/O contract is known.

**Decision rule:** Goal → spec starts with two questions: "what comes in?" and "what must come out, for whom?" — everything about models and infrastructure comes after.
</details>

### Q26 [difficulty: medium] [objective: Translate business use case goals into a description of the desired inputs and outputs for the AI pipeline]
A product manager requests "a bot that knows everything about our products." The engineering lead should respond by:
A. Building a RAG index over all product documentation immediately, since more coverage is always better
B. Eliciting the concrete user questions the bot must handle and defining the required answer content and format, then scoping the pipeline to those inputs and outputs
C. Fine-tuning a foundation model on the full product corpus to internalize the knowledge
D. Selecting the largest available foundation model so capability is never the constraint
<details><summary>Answer</summary>

**Correct:** B

**Why:** "Knows everything" is not a specification. The design step is to convert the aspiration into concrete inputs (representative user questions, available context) and outputs (answer content, format, consumers) — which then determine architecture, data, and evaluation scope.

**Distractors:**
A — Indexing everything without a question inventory produces an unfocused corpus and no way to define success; coverage without a spec is not a design.
C — Fine-tuning is a technique choice made before knowing the task — and the wrong default for factual product knowledge that changes.
D — Model size cannot substitute for an undefined problem statement.

**Decision rule:** Vague goal ⇒ first artifact is the I/O specification (real questions in, required answers out); architecture decisions made before that are premature.
</details>

### Q27 [difficulty: hard] [objective: Translate business use case goals into a description of the desired inputs and outputs for the AI pipeline]
A bank must produce quarterly risk summaries from analyst reports. Regulators receive the system's output exactly as generated — compliance has ruled out human editing before submission. The submission format is fixed by the regulator: named sections in a prescribed order, each claim traceable to a source report. Which output specification is correct?
A. Free-form executive prose per quarter, since summaries are inherently narrative
B. A template-constrained document with the prescribed named sections in order, each generated claim carrying a citation to the specific source report, validated against the required structure before release
C. A ranked list of the riskiest analyst reports with links, for a compliance officer to write up
D. A conversational interface where regulators can ask questions about the quarter's risks
<details><summary>Answer</summary>

**Correct:** B

**Why:** Two buried constraints compound: no human edit (the raw output IS the submission) and a regulator-fixed structure with traceability. The output spec must therefore encode the exact template, section order, per-claim citations, and automated structural validation — nothing less survives both constraints.

**Distractors:**
A — Free-form prose fails the fixed-format requirement and offers no per-claim traceability.
C — Real pattern (human-in-the-loop drafting aid), but compliance ruled out human editing/authorship of the submission — it answers a different constraint set.
D — Interactive Q&A produces no fixed submission artifact at all.

**Decision rule:** When output goes to an external authority unedited, the I/O spec must carry the full compliance burden: exact structure, provenance per claim, and machine validation — human-review patterns are unavailable by definition.
</details>

---

### Q28 [difficulty: easy] [objective: Define and order tools that gather knowledge or take actions for multi-stage reasoning]
An agent has access to several tools. What most determines whether the LLM selects the correct tool for a given user request?
A. The alphabetical ordering of the tools in the configuration
B. Clear, distinct tool descriptions stating each tool's purpose and when to use it, plus well-typed parameter definitions
C. The network latency of each tool's backing service
D. Registering all tools in the same Unity Catalog schema
<details><summary>Answer</summary>

**Correct:** B

**Why:** The model chooses tools by reading their names, descriptions, and parameter schemas. Distinct purposes, explicit "use this when…" guidance, and typed parameters are what make selection reliable.

**Distractors:**
A — Listing order is not a documented selection signal and cannot disambiguate purpose.
C — Latency affects execution speed, invisible at selection time.
D — Catalog placement governs permissions and organization, not the model's choice.

**Decision rule:** Tool selection quality is a documentation problem: the description and schema are the model's only evidence — write them like API docs for a new team member.
</details>

### Q29 [difficulty: easy] [objective: Define and order tools that gather knowledge or take actions for multi-stage reasoning]
A team defines agent tools as Unity Catalog functions using `create_python_function` from the UC AI client. Which requirement applies to the Python function being registered?
A. It must accept `*args` and `**kwargs` for flexibility
B. It must be decorated as an MLflow pyfunc model
C. It must have type hints on all parameters and a docstring describing the function and its arguments
D. It must return a JSON string in all cases
<details><summary>Answer</summary>

**Correct:** C

**Why:** UC function tooling generates the tool's interface from the code itself: type hints define the parameter schema and the (Google-style) docstring supplies the descriptions the LLM uses — both are mandatory; `*args/**kwargs` are unsupported.

**Distractors:**
A — Variadic parameters are explicitly not supported — the schema must be concrete.
B — pyfunc wrapping is for logging models, not defining UC function tools.
D — No universal JSON-return mandate; returns follow the declared types.

**Decision rule:** UC function tools are self-describing: typed signature + docstring = the tool's contract; no variadics.
</details>

### Q30 [difficulty: medium] [objective: Define and order tools that gather knowledge or take actions for multi-stage reasoning]
A refunds agent has three tools: `lookup_order(order_id)` (structured order facts), `search_refund_policy(query)` (retrieves policy passages), and `issue_refund(order_id, amount)` — the last of which is irreversible once called. In what order should the agent's design sequence these tools for a typical "I want a refund for order 4417" request?
A. issue_refund → lookup_order → search_refund_policy, so the customer gets the fastest resolution
B. search_refund_policy → issue_refund → lookup_order
C. lookup_order → search_refund_policy → issue_refund, with the action gated on the gathered facts and policy
D. Run all three tools in parallel to minimize latency
<details><summary>Answer</summary>

**Correct:** C

**Why:** Knowledge-gathering precedes action: fetch the order's facts (amount, date, status), retrieve the applicable policy, then — only if eligibility is established — take the irreversible action last. The buried constraint ("irreversible") forces the action to the final, fully-informed position.

**Distractors:**
A — Acting first performs an irreversible operation with zero information — speed is a real goal applied to the wrong step.
B — Policy without the order's facts can't determine eligibility, and refunding before the order lookup is acting on unverified data.
D — Parallelism is a real latency lever, but the stages are dependent, and racing an irreversible action against its own eligibility checks is the worst possible failure mode.

**Decision rule:** Order tools information-first: structured lookups and retrieval before any action; irreversible actions go last, gated on everything learned before them.
</details>

### Q31 [difficulty: medium] [objective: Define and order tools that gather knowledge or take actions for multi-stage reasoning]
An agent has two tools: `search_web(query)` described as "search for information" and `search_product_docs(query)` described as "search for information about products." For internal product questions, the agent frequently calls `search_web` and returns off-brand answers. What is the best fix?
A. Remove the web search tool entirely
B. Rewrite both descriptions to state distinct scopes and explicit use-when guidance (e.g., "ALWAYS use for questions about <company> products; contains the authoritative internal documentation" vs "ONLY for public information not covered by internal docs")
C. Increase the model's temperature so it explores the other tool more often
D. Duplicate the product-docs tool under a second name to increase its selection probability
<details><summary>Answer</summary>

**Correct:** B

**Why:** The two descriptions are nearly indistinguishable, so the model's tool choice is a coin flip. Making the scopes disjoint and adding explicit precedence guidance gives the model the evidence it needs to route correctly.

**Distractors:**
A — The web tool presumably exists for legitimate out-of-corpus questions; deleting capability to fix documentation is over-correction.
C — Temperature adds randomness to selection — the failure is ambiguity, not insufficient exploration.
D — Duplicating tools pollutes the tool list and is not a documented or reliable selection mechanism.

**Decision rule:** Overlapping tool descriptions cause misrouting; the fix is disjoint scopes and explicit use-when/precedence language, not deleting tools or adding randomness.
</details>

### Q32 [difficulty: medium] [objective: Define and order tools that gather knowledge or take actions for multi-stage reasoning]
A multi-stage reasoning agent intermittently calls tools with malformed arguments and sometimes picks a tool unsuited to the step. Which TWO design changes most directly improve its tool-use reliability? (Choose TWO)
A. Define a strict typed parameter schema (names, types, required fields, constraints) for every tool
B. Add ten more tools so the agent has more options at each step
C. Merge all tools into one universal `do_anything(payload)` tool
D. Write each tool description to state precisely what it does and the conditions under which it should be chosen
E. Raise the agent LLM's temperature to diversify its choices
<details><summary>Answer</summary>

**Correct:** A, D

**Why:** The two failure modes map to two independent levers: malformed arguments ⇒ strict parameter schemas the model must satisfy; wrong tool for the step ⇒ precise, condition-bearing descriptions that disambiguate selection.

**Distractors:**
B — More options increase selection entropy; nothing about the added tools fixes schemas or descriptions.
C — A universal tool erases the schema and description signals entirely — the model must now guess the payload format, making both failure modes worse.
E — Randomness degrades both argument formatting and selection consistency.

**Decision rule:** Reliable tool use = strict schemas (argument correctness) + sharp use-when descriptions (selection correctness); never widen or merge the tool surface to fix precision problems.
</details>

### Q33 [difficulty: medium] [objective: Define and order tools that gather knowledge or take actions for multi-stage reasoning]
An IT-operations agent has diagnostic tools (`get_service_status`, `search_runbooks`) and an action tool (`create_incident_ticket`). In production it often files tickets immediately, before running any diagnostics, producing noisy, unactionable tickets. What design change best fixes this?
A. Give the ticket tool a shorter description so it attracts less attention
B. Remove the diagnostic tools so the agent's behavior is at least consistent
C. Reorder and re-describe the tools so diagnostics are positioned as prerequisite steps, and state in the agent's instructions and the ticket tool's description that a ticket may only be created after status and runbook checks have been performed
D. Lower the model's temperature to zero
<details><summary>Answer</summary>

**Correct:** C

**Why:** Multi-stage tool design includes *ordering semantics*: the system prompt and the action tool's own description should encode its precondition (diagnostics first). Making the dependency explicit is what changes the agent's plan structure.

**Distractors:**
A — Vaguer descriptions reduce selection *quality*; the goal is correct sequencing, not obscurity.
B — Deleting the knowledge-gathering tools guarantees uninformed tickets — it institutionalizes the failure.
D — Determinism without ordering guidance just repeats the same premature-ticket plan every time.

**Decision rule:** Encode stage ordering explicitly — state action-tool preconditions in the instructions and in the tool's description ("only after X and Y") — rather than hoping selection pressure produces the right sequence.
</details>

### Q34 [difficulty: hard] [objective: Define and order tools that gather knowledge or take actions for multi-stage reasoning]
A quoting agent for an industrial supplier must answer "quote 500 units of part K-88 for our Berlin subsidiary, in euros." Available tools: `get_part_price(part_id)` (returns USD list price), `get_fx_rate(from_ccy, to_ccy)` (current exchange rate), `get_customer_discount(customer_id)` (returns discount tier terms, retrieved from contract documents), and `generate_quote_pdf(...)` — which requires the final currency-converted, discount-applied line amounts as inputs. Which tool ordering is correct?
A. generate_quote_pdf → get_part_price → get_fx_rate → get_customer_discount, so the customer document is ready first
B. get_part_price → get_customer_discount → get_fx_rate → generate_quote_pdf, with the PDF generated only after all pricing inputs are resolved
C. get_fx_rate → generate_quote_pdf → get_part_price → get_customer_discount
D. get_part_price → generate_quote_pdf → get_fx_rate → get_customer_discount, applying the FX conversion afterward
<details><summary>Answer</summary>

**Correct:** B

**Why:** The buried constraint is the PDF tool's declared inputs: it *requires* final converted, discounted amounts, so it must come last, after every value it depends on exists. The knowledge-gathering tools (price, discount terms, FX) have no dependencies among their outputs' acquisition but all feed the computation that precedes the PDF; any order that places `generate_quote_pdf` before its inputs is structurally invalid.

**Distractors:**
A — Generates the document before any of its required inputs exist — the dependency graph is inverted.
C — Same flaw: the PDF is produced with neither price nor discount resolved.
D — Producing the PDF mid-sequence means the USD, undiscounted amount is committed to the document; "applying conversion afterward" would require regenerating the artifact.

**Decision rule:** Order tools by their data dependencies: a tool that consumes other tools' outputs (especially one that produces the final artifact) must run after all of its inputs are resolved — read each tool's required inputs to reconstruct the dependency graph.
</details>

---

### Q35 [difficulty: easy] [objective: Identify when and how to use Agent Bricks (Knowledge Assistant, Multi-Agent Supervisor, Information Extraction)]
A legal-operations team has 25,000 unlabeled vendor contracts in a Unity Catalog volume and wants a table with one row per contract containing the parties, effective date, renewal terms, and liability cap. Which Agent Bricks capability matches this use case?
A. Knowledge Assistant
B. Multi-Agent Supervisor
C. Information Extraction
D. AI Playground
<details><summary>Answer</summary>

**Correct:** C

**Why:** Information Extraction is purpose-built for transforming volumes of unstructured documents into a structured table — one row of schema-defined fields per document.

**Distractors:**
A — Knowledge Assistant builds a Q&A chatbot with citations, not a bulk document-to-table pipeline.
B — Supervisor orchestrates multiple existing agents/tools; there is nothing to orchestrate here.
D — Playground is a no-code prototyping chat surface, not a batch extraction product.

**Decision rule:** Documents in → structured table out (schema-defined fields per document) = Information Extraction.
</details>

### Q36 [difficulty: easy] [objective: Identify when and how to use Agent Bricks (Knowledge Assistant, Multi-Agent Supervisor, Information Extraction)]
Which statement correctly characterizes the Agent Bricks Knowledge Assistant?
A. It generates SQL against curated tables to answer questions about structured business data
B. It creates a RAG-based Q&A agent endpoint over provided knowledge sources, returns answers with citations, and improves via SME natural-language feedback — without custom code
C. It requires the team to author a LangGraph orchestration in Python
D. It fine-tunes a foundation model on the documents so retrieval is unnecessary
<details><summary>Answer</summary>

**Correct:** B

**Why:** Knowledge Assistant is the declarative doc-Q&A capability: point it at UC volumes/tables/vector indexes, get a queryable agent endpoint with citations, and refine quality through natural-language guidelines from SMEs.

**Distractors:**
A — Natural-language-to-SQL over curated tables is Genie, not Knowledge Assistant.
C — Requiring custom Python orchestration is precisely what Agent Bricks removes; that describes the custom Agent Framework path.
D — It is retrieval-based (RAG with an instructed retriever), not a fine-tuning product.

**Decision rule:** Doc Q&A + citations + no code + SME feedback loop = Knowledge Assistant; NL-over-structured-data = Genie.
</details>

### Q37 [difficulty: medium] [objective: Identify when and how to use Agent Bricks (Knowledge Assistant, Multi-Agent Supervisor, Information Extraction)]
An HR department wants an internal chatbot answering benefits questions from ~400 policy PDFs stored in a Unity Catalog volume. Answers must cite the source document. The department has no ML engineers available to build or maintain code. Which approach fits best?
A. A custom RAG chain built with LangChain, logged with MLflow and deployed to Model Serving
B. Fine-tune a foundation model on the policy PDFs
C. Agent Bricks Knowledge Assistant pointed at the UC volume
D. Agent Bricks Multi-Agent Supervisor over the PDFs
<details><summary>Answer</summary>

**Correct:** C

**Why:** The buried constraint is "no ML engineers to build or maintain code." Knowledge Assistant matches the pattern exactly (doc Q&A over UC-volume PDFs, built-in citations) and is declarative — configure, don't code.

**Distractors:**
A — Entirely valid architecture, but it creates a codebase the team explicitly cannot maintain — real technique, forbidden constraint.
B — Fine-tuning bakes changing policy text into weights, loses citations, and requires the most ML skill of all options.
D — Supervisor orchestrates multiple existing agents; a single doc-Q&A need has nothing to supervise.

**Decision rule:** Use case fits a named Agent Bricks pattern + "least engineering effort/maintenance" ⇒ the Agent Bricks capability wins over custom code.
</details>

### Q38 [difficulty: hard] [objective: Identify when and how to use Agent Bricks (Knowledge Assistant, Multi-Agent Supervisor, Information Extraction)]
A pharma company has three working assets: a Genie space over clinical-trial operational tables, a Knowledge Assistant over regulatory submission documents, and a custom Agent Framework endpoint that forecasts enrollment. Leadership wants one chat interface that routes each question to the right asset and synthesizes answers. Access control matters: a user must not be able to reach data through the combined interface that they cannot access directly. The platform team wants minimal new code. What should they build?
A. A custom LangGraph supervisor agent that calls all three assets, deployed via the Agent Framework
B. Rebuild all three capabilities inside a single Knowledge Assistant so there is only one agent
C. Export the trial tables to documents so the Knowledge Assistant can cover both structured and unstructured questions
D. An Agent Bricks Multi-Agent Supervisor with the Genie space, the Knowledge Assistant, and the forecasting endpoint registered as subagents — noting that end users need explicit permission on each subagent
<details><summary>Answer</summary>

**Correct:** D

**Why:** Orchestrating *existing* agents/endpoints/Genie spaces into one interface is exactly the Multi-Agent Supervisor's job, with routing driven by per-subagent descriptions. Two buried constraints both point to it: "minimal new code" (declarative product beats a LangGraph build) and the access-control requirement (MAS requires end users to hold explicit permission on each subagent, so the combined interface cannot become a privilege-escalation path).

**Distractors:**
A — Fully capable, but it is the maximum-code option and re-implements routing/permission handling the managed product ships with — the "minimal new code" constraint eliminates it.
B — Knowledge Assistant cannot query structured tables like Genie or host a custom forecasting model; rebuilding working assets also maximizes effort.
C — Exporting tables to documents destroys the structured-query capability (aggregations, filters) and creates a stale, ungoverned copy of governed data.

**Decision rule:** "One interface over existing agents/spaces/endpoints, least code" ⇒ Multi-Agent Supervisor; its per-subagent permission requirement is the answer to combined-interface access-control concerns, not a workaround.
</details>

### Q39 [difficulty: medium] [objective: Identify when and how to use Agent Bricks (Knowledge Assistant, Multi-Agent Supervisor, Information Extraction)]
A fintech team is designing an agent that must follow a bespoke multi-step workflow: conditional branching that depends on risk thresholds, human confirmation before specific tool calls, and orchestration logic written in LangGraph that the team already maintains. None of the declarative Agent Bricks capabilities exposes this control flow. What is the right approach?
A. Author a custom agent in code wrapping the LangGraph logic in the MLflow ResponsesAgent interface via the Agent Framework
B. Use Agent Bricks Knowledge Assistant and encode the workflow in its SME guidelines
C. Use Agent Bricks Information Extraction with a schema describing the workflow steps
D. Wait for Agent Bricks to add the needed options, using AI Playground in the interim
<details><summary>Answer</summary>

**Correct:** A

**Why:** The buried constraint is custom control flow the declarative products don't expose. That is the documented boundary: Agent Bricks for named patterns, custom Python agents (any framework, wrapped in ResponsesAgent for logging/tracing/eval/deployment) when you need full control over orchestration and tool-confirmation logic.

**Distractors:**
B — Guidelines tune answer quality/behavior within the Q&A pattern; they cannot implement branching workflows or gated tool calls.
C — Information Extraction turns documents into tables; a schema is not an orchestration language.
D — Deferring a current business requirement to a roadmap is not a design; Playground is prototyping, not production control flow.

**Decision rule:** Requirement includes control flow/tooling the declarative capability doesn't expose ⇒ custom Agent Framework code (ResponsesAgent), keeping MLflow integration; Agent Bricks only when the task fits a named pattern.
</details>

### Q40 [difficulty: medium] [objective: Identify when and how to use Agent Bricks (Knowledge Assistant, Multi-Agent Supervisor, Information Extraction)]
A marketing team wants drafts rewritten into the company's brand voice. The style is fully demonstrated by a half-dozen before/after examples, the content comes entirely from the draft the user submits, and no company data beyond those examples is needed. What is the simplest adequate design?
A. A RAG pipeline with a vector index over the brand guidelines
B. A prompt-engineered call to a foundation model using few-shot before/after examples in the prompt
C. A multi-agent system with a routing supervisor
D. A custom Agent Framework agent with a web-search tool
<details><summary>Answer</summary>

**Correct:** B

**Why:** The buried constraints — style fits in a handful of in-prompt examples, all content arrives with the request, no external knowledge needed — mean a single well-designed few-shot prompt meets the requirement. The simplest architecture that satisfies the spec wins.

**Distractors:**
A — Retrieval adds infrastructure to fetch knowledge the prompt doesn't need; there is no corpus-lookup requirement.
C — There are no multiple agents or routing decisions to supervise.
D — No dynamic tool decisions or external actions exist in this task — an agent adds nondeterminism and cost for nothing.

**Decision rule:** Escalate architecture only when forced: knowledge fits in the prompt and no tools/retrieval are needed ⇒ prompt-only; add RAG for external knowledge, agents for dynamic tool use.
</details>

### Q41 [difficulty: medium] [objective: Identify when and how to use Agent Bricks (Knowledge Assistant, Multi-Agent Supervisor, Information Extraction)]
A design review is deciding between a fixed chain and an agent for a new workload. Which TWO characteristics of the workload indicate that an agent (dynamic, tool-using) is required rather than a deterministic chain? (Choose TWO)
A. The steps needed to answer vary per request and depend on intermediate results discovered along the way
B. The knowledge corpus is too large to fit in the model's context window
C. Responses must strictly follow a JSON schema
D. The system must decide at runtime which of several tools (SQL lookup, document search, API action) to invoke, sometimes several in sequence
E. The workload must handle very high request volume
<details><summary>Answer</summary>

**Correct:** A, D

**Why:** Agents earn their cost when the *control flow itself* is model-decided: step sequences that depend on intermediate findings, and runtime selection among heterogeneous tools. A fixed chain cannot express either.

**Distractors:**
B — Corpus larger than context ⇒ RAG (retrieval inside a chain solves it deterministically); not an agent signal.
C — Strict output format is a prompting/output-parser concern, available in plain chains.
E — High QPS is a serving/scaling concern; if anything it argues for the cheaper deterministic chain.

**Decision rule:** Choose an agent only when the path is dynamic (steps and tool choices decided at runtime); big corpora ⇒ RAG, strict formats ⇒ prompting/parsers, scale ⇒ serving config.
</details>

### Q42 [difficulty: hard] [objective: Identify when and how to use Agent Bricks (Knowledge Assistant, Multi-Agent Supervisor, Information Extraction)]
A procurement organization has 40,000 vendor contracts (PDFs in a UC volume). Requirements: (1) key terms (parties, renewal dates, spend caps) must land in a Delta table for BI reporting; (2) category managers must ask natural-language questions answered from BOTH the extracted terms table AND the original contract text, in a single chat interface; (3) the platform team insists on the smallest amount of custom code to build and maintain. Which design satisfies all three?
A. One custom LangGraph agent that performs extraction, SQL generation, and document Q&A, deployed via the Agent Framework
B. Agent Bricks Knowledge Assistant alone over the contract PDFs, since it can answer any contract question
C. Agent Bricks Information Extraction to populate the terms table; a Genie space over that table; a Knowledge Assistant over the contract documents; and a Multi-Agent Supervisor routing the chat interface across the Genie space and the Knowledge Assistant
D. Fine-tune a Custom LLM on the contracts so it can both extract terms and answer questions
<details><summary>Answer</summary>

**Correct:** C

**Why:** Each requirement maps to a declarative capability: doc→table = Information Extraction; NL over the structured terms table = Genie; NL over the document text = Knowledge Assistant; one interface over both = Multi-Agent Supervisor with the two as subagents. The buried constraint — smallest custom-code footprint — selects the all-managed composition over any hand-built agent.

**Distractors:**
A — Can meet requirements 1–2 but is the maximum-code, maximum-maintenance option, violating the decisive constraint.
B — Knowledge Assistant answers from documents but cannot populate a Delta table for BI (req 1) nor execute structured aggregations across 40,000 contracts the way NL-to-SQL over the extracted table can.
D — Fine-tuning memorizes contract text into weights: no table output, no citations, stale on every new contract — wrong tool for both requirements.

**Decision rule:** Decompose multi-part requirements and map each part to its named managed capability (IE = doc→table, Genie = NL over tables, KA = NL over docs, MAS = one interface over many); "least code/maintenance" means composing managed capabilities beats building one custom super-agent.
</details>
