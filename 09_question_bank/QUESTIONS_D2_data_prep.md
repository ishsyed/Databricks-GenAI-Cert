# Question Bank — Domain 2: Data Preparation (14%)

42 original questions, March-2026 exam version. Style follows `00_exam_strategy/OFFICIAL_SAMPLE_ANALYSIS.md`: one buried decisive constraint per scenario; distractors are real techniques mismatched to the constraint; multi-selects ask for two independent correct levers. No exam-dump content — all derived from objectives + docs (`13_sources/research_vector_search_serving.md`).

Coverage: chunking strategy/constraints Q1–Q8 (vector-count arithmetic: Q2, Q3, Q4, Q5; dimension trap: Q5, Q6) · filtering extraneous content Q9–Q12 · extraction packages Q13–Q18 · Delta/UC writes Q19–Q23 · source-document selection Q24–Q28 · retrieval metrics Q29–Q34 · advanced chunking Q35–Q38 · reranking Q39–Q42. Multi-selects (Choose TWO): Q3, Q12, Q23, Q28, Q38, Q42.

---

### Q1 [difficulty: easy] [objective: Apply a chunking strategy for a given document structure and model constraints]
A team creates a Delta Sync vector index over a chunked document corpus. Which factor determines the NUMBER OF RECORDS (rows) in the index?

A. The embedding model's output dimension
B. The chunk size and overlap used to split the corpus
C. Whether the endpoint is standard or storage-optimized
D. The distance metric (L2 vs cosine) configured on the index

<details><summary>Answer</summary>

**Correct:** B
**Why:** One chunk = one embedded record. Record count is purely a function of how the corpus is split: total text volume divided by the effective stride (chunk size minus overlap).
**Distractors:** A — dimension sets the SIZE (bytes) of each vector, not how many exist. C — endpoint type sets capacity/latency characteristics, not how many rows you produce. D — the metric affects similarity scoring, never row count.
**Decision rule:** Vector COUNT = chunking (size ↑, overlap ↓ ⇒ count ↓). Vector SIZE = embedding dimension. Never mix the axes.
</details>

### Q2 [difficulty: medium] [objective: Apply a chunking strategy for a given document structure and model constraints]
A GenAI engineer must estimate index size before provisioning. The corpus totals 40 million tokens. The pipeline uses 500-token chunks with a 100-token overlap between consecutive chunks. Approximately how many vector records will the index contain?

A. 80,000
B. 100,000
C. 125,000
D. It cannot be estimated without knowing the embedding model's dimension

<details><summary>Answer</summary>

**Correct:** B
**Why:** With overlap, the effective stride is 500 − 100 = 400 tokens per new chunk. 40,000,000 / 400 = 100,000 chunks ⇒ ~100,000 records.
**Distractors:** A — 40M / 500 ignores the overlap; overlapping chunks re-cover text, so you get MORE chunks than the no-overlap division. C — plausible-looking number from a wrong stride. D — the dimension trap: dimension sets bytes per record, never the record count.
**Decision rule:** Record count ≈ total tokens ÷ (chunk size − overlap). Dimension is irrelevant to count.
</details>

### Q3 [difficulty: medium] [objective: Apply a chunking strategy for a given document structure and model constraints]
A team's Delta Sync index has grown to 4× more records than budgeted, and monthly cost scales with the number of embedded records. The current pipeline uses 256-token chunks with 50% overlap. The corpus itself cannot be reduced. Which TWO changes will reduce the number of records in the index? (Choose TWO.)

A. Increase the chunk size from 256 to 1,024 tokens
B. Reduce the overlap from 50% to 10%
C. Switch from a 1,536-dimension to a 384-dimension embedding model
D. Store the embeddings with scalar quantization to compress each vector
E. Split the corpus across two separate vector indexes

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** Both raise the effective stride, so the same corpus splits into fewer chunks: bigger chunks cover more text each; less overlap stops re-embedding the same text repeatedly.
**Distractors:** C — dimension shrinks each vector's bytes; the same number of chunks still gets embedded (count unchanged). D — quantization compresses storage per record, not the record count that drives the bill. E — the same total records now sit in two indexes; nothing is reduced.
**Decision rule:** Only chunking parameters move record count. Dimension/quantization move bytes; splitting moves location.
</details>

### Q4 [difficulty: medium] [objective: Apply a chunking strategy for a given document structure and model constraints]
A pipeline chunks a 72-million-token corpus into 400-token chunks with a 200-token overlap, producing about 360,000 records. To cut index cost, the team reduces the overlap to 40 tokens, leaving everything else unchanged. Approximately how many records will the rebuilt index contain?

A. About 360,000 — overlap affects storage per record, not the record count
B. About 324,000 — a 10% reduction matching the overlap percentage
C. About 200,000
D. About 180,000

<details><summary>Answer</summary>

**Correct:** C
**Why:** Old stride: 400 − 200 = 200 ⇒ 72M / 200 = 360,000. New stride: 400 − 40 = 360 ⇒ 72M / 360 = 200,000 records.
**Distractors:** A — inverts the truth: overlap is precisely a count lever, and has nothing to do with per-record storage. B — overlap does not map linearly to count; the stride does. D — 72M / 400 is the zero-overlap count; 40 tokens of overlap still inflates it above that.
**Decision rule:** Recompute count from the stride (chunk − overlap), not from percentage intuition.
</details>

### Q5 [difficulty: hard] [objective: Apply a chunking strategy for a given document structure and model constraints]
A RAG corpus currently produces 150 million records using 256-token chunks with a 64-token overlap. The vector platform the team must use caps an index at 100 million records, and the chosen embedding model has a maximum input length of 512 tokens. The corpus cannot be trimmed. Which change satisfies BOTH constraints?

A. Re-chunk at 512 tokens with a 64-token overlap
B. Re-chunk at 1,024 tokens with a 64-token overlap
C. Keep the chunking and switch to a 384-dimension embedding model
D. Keep the chunking and increase the overlap to 128 tokens

<details><summary>Answer</summary>

**Correct:** A
**Why:** Current stride = 256 − 64 = 192. New stride = 512 − 64 = 448, so the count scales by 192/448 ≈ 0.43 ⇒ ~64M records, under the 100M cap — and 512-token chunks exactly fit the embedding model's input limit.
**Distractors:** B — stride 960 cuts the count even further, but 1,024-token chunks exceed the 512-token model limit, so every chunk gets silently truncated and half the text is never embedded. C — the dimension trap: 150M records remain 150M records; only bytes shrink. D — MORE overlap shrinks the stride to 128 and pushes the count UP (~225M).
**Decision rule:** Solve count with chunking, then verify chunk size ≤ embedding context length. A count fix that breaches the model constraint is not a fix.
</details>

### Q6 [difficulty: easy] [objective: Apply a chunking strategy for a given document structure and model constraints]
An engineer proposes replacing a 1,536-dimension embedding model with a 384-dimension model "to bring the index under the platform's maximum record limit." What is the actual effect of this change?

A. It reduces the record count by 4×, resolving the limit breach
B. It reduces the storage per record, but the record count — and the limit breach — are unchanged
C. It reduces both the record count and per-record storage proportionally
D. It has no effect on either storage or record count

<details><summary>Answer</summary>

**Correct:** B
**Why:** Every chunk still gets embedded once; the vectors are just smaller. A record-count limit measures rows, and the row count is set by chunking alone.
**Distractors:** A/C — conflate dimension with count; the 4× factor applies to bytes per vector only. D — overshoots: storage genuinely drops, so "no effect" is also wrong.
**Decision rule:** Row/record limits respond only to chunking changes; dimension changes respond only to storage/latency concerns.
</details>

### Q7 [difficulty: medium] [objective: Apply a chunking strategy for a given document structure and model constraints]
A hospital is building a RAG assistant over clinical standard-operating-procedure documents. Each SOP is organized into numbered sections averaging 300 tokens, and a retrieved answer must never blend steps from two different procedures. The embedding model accepts up to 512 tokens. Which chunking strategy fits?

A. Fixed 1,000-token sliding-window chunks with 20% overlap
B. Split on section boundaries, one section per chunk, capped at 512 tokens
C. Embed each full SOP document as a single chunk
D. Sentence-level chunks with 50% overlap for maximum retrieval granularity

<details><summary>Answer</summary>

**Correct:** B
**Why:** The decisive constraint is the boundary requirement: chunks must not mix procedures. Structure-aware splitting on section boundaries guarantees each chunk belongs to exactly one procedure; 300-token sections fit comfortably under the 512-token model limit.
**Distractors:** A — 1,000-token windows exceed the model input (silent truncation) and slide across procedure boundaries, exactly what is forbidden. C — full documents blow past 512 tokens; everything after truncation is never embedded. D — sentence fragments strip the surrounding step context and individual sentences from different procedures can look nearly identical.
**Decision rule:** When the document has meaningful structural units that fit the model's context, chunk on the structure — especially when mixing units is a stated safety/quality constraint.
</details>

### Q8 [difficulty: medium] [objective: Apply a chunking strategy for a given document structure and model constraints]
A support team indexes an FAQ corpus in which each question-and-answer pair averages 80 tokens. The current pipeline uses fixed 512-token chunks, so each chunk concatenates about six unrelated Q&A pairs, and all top-K chunks are injected into the generator's prompt verbatim. Users complain answers cite unrelated FAQs. What should the engineer change?

A. Increase K so more chunks are retrieved per query
B. Chunk on Q&A-pair boundaries so each chunk contains exactly one pair
C. Add a re-ranking stage after retrieval
D. Increase the chunk overlap so pairs appear in multiple chunks

<details><summary>Answer</summary>

**Correct:** B
**Why:** The buried constraint is that whole chunks are injected verbatim — every retrieved chunk drags five unrelated pairs into the prompt. Aligning chunks to the natural semantic unit (one Q&A pair) makes each retrieved record fully relevant.
**Distractors:** A — more chunks means MORE unrelated pairs in the prompt, not fewer. C — reranking reorders chunks; the best-ranked chunk still carries five unrelated pairs inside it. D — overlap duplicates pairs across chunks; every chunk still bundles unrelated content.
**Decision rule:** When documents are collections of small self-contained units, chunk per unit; fixing chunk *granularity* beats fixing retrieval *ranking*.
</details>

---

### Q9 [difficulty: easy] [objective: Filter extraneous content that degrades RAG quality]
Why does repeated boilerplate (navigation menus, footers, cookie banners) left in a chunked corpus degrade RAG answer quality?

A. Boilerplate increases the embedding dimension of affected chunks
B. Boilerplate-heavy chunks form near-duplicate records that match many queries, crowding relevant content out of the top-K and wasting the generator's context
C. Vector Search refuses to index chunks containing HTML artifacts
D. Boilerplate causes the sync pipeline to fail Change Data Feed validation

<details><summary>Answer</summary>

**Correct:** B
**Why:** Identical boilerplate embedded hundreds of times creates clusters of near-duplicate vectors with generic similarity to many queries; they occupy top-K slots and prompt tokens that should carry substantive content.
**Distractors:** A — dimension is fixed by the model, never by content. C — the index happily stores any text. D — CDF tracks row changes; it does not inspect content.
**Decision rule:** Extraneous content harms RAG through retrieval crowding and context dilution — filter it out BEFORE chunking and embedding.
</details>

### Q10 [difficulty: medium] [objective: Filter extraneous content that degrades RAG quality]
A team scraped its public support site into a vector index. In production traces, most queries retrieve several near-identical chunks containing the site's cookie-consent text and footer links, pushing relevant articles out of the top 5. Where should this be fixed?

A. Increase `num_results` so relevant chunks also make it into the prompt
B. Add the built-in reranker to demote the boilerplate chunks at query time
C. Strip navigation, footer, and consent elements during HTML parsing, then re-chunk and re-index
D. Switch the index query type to hybrid search

<details><summary>Answer</summary>

**Correct:** C
**Why:** The corpus itself is polluted; hundreds of boilerplate records exist as first-class chunks. Removing the elements at parse time (e.g., dropping nav/footer nodes with BeautifulSoup) fixes every future query at zero query-time cost.
**Distractors:** A — enlarges the prompt and still injects the junk chunks. B — a real technique, but it pays latency on every query forever to compensate for a one-time data-cleaning omission — and near-duplicates may still score well. D — hybrid changes HOW chunks match, but the boilerplate chunks remain valid matches.
**Decision rule:** Corpus pollution is fixed in the ingestion pipeline (once), not compensated at query time (every request).
</details>

### Q11 [difficulty: medium] [objective: Filter extraneous content that degrades RAG quality]
PDF extraction of a regulatory manual injects the running header, footer, and page number into the text every ~500 words, splitting sentences mid-chunk ("...the limit is\nACME Corp Confidential — Page 47\n$500 per..."). Generated answers occasionally quote the confidentiality banner. What is the appropriate fix?

A. Instruct the generator LLM in the system prompt to ignore page furniture
B. Remove headers, footers, and page numbers during extraction (e.g., positional filtering with a layout-aware parser) before chunking
C. Increase chunk size so the banners represent a smaller fraction of each chunk
D. Lower the generator's temperature so it stops quoting banners

<details><summary>Answer</summary>

**Correct:** B
**Why:** Page furniture is deterministic noise introduced at extraction; a layout-aware parser (e.g., pdfplumber with bounding-box filtering, or a regex pass) removes it once, restoring unbroken sentences before chunking and embedding.
**Distractors:** A — spends prompt tokens and reliability on every request to mask a data defect; embeddings are still contaminated. C — dilutes but does not remove the noise; sentences remain severed at page breaks. D — temperature governs sampling randomness, not what content the context contains.
**Decision rule:** Noise that enters at extraction is removed at extraction; prompt-side workarounds leave the index contaminated.
</details>

### Q12 [difficulty: medium] [objective: Filter extraneous content that degrades RAG quality]
Before embedding a support-article corpus, an engineer can apply preprocessing steps. Which TWO will improve retrieval quality? (Choose TWO.)

A. Remove the identical marketing banner paragraph that appears at the top of every article
B. Deduplicate near-identical articles left over from multiple published revisions
C. Remove all stopwords ("the", "is", "of") to make the embeddings more information-dense
D. Lowercase all text and strip punctuation, including from product codes
E. Replace each article with a 50-token automatic summary to shrink the index

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** Both remove content that creates misleading near-duplicate vectors: repeated banners produce generic high-match chunks; stale revisions retrieve outdated variants alongside (or instead of) the current article.
**Distractors:** C — a bag-of-words-era habit; transformer embeddings are trained on natural text, and stopword removal destroys the syntax they use. D — modern embeddings don't need it, and mangling product codes/SKUs breaks exact-term matching (especially hybrid search). E — discards the substantive detail users ask about; index size was never the stated problem.
**Decision rule:** Filter what is *extraneous or duplicated*; never "clean away" the natural language or identifiers that embeddings and keyword matching depend on.
</details>

---

### Q13 [difficulty: easy] [objective: Choose the appropriate Python package to extract document content]
Which pairing of source format to Python extraction package is correct?

A. Scanned .png contract images → scrapy
B. Live e-commerce website crawling → pytesseract
C. .docx policy documents → BeautifulSoup
D. .docx policy documents → python-docx

<details><summary>Answer</summary>

**Correct:** D
**Why:** python-docx reads the Word XML format natively — paragraphs, tables, styles.
**Distractors:** A — scrapy crawls websites; it cannot read pixels (that's OCR/pytesseract). B — pytesseract is OCR for images; crawling is scrapy's job. C — BeautifulSoup parses HTML/XML markup, not the .docx container.
**Decision rule:** Match package to source format: images/scans → pytesseract (OCR); HTML files → BeautifulSoup; site crawling → scrapy; text-layer PDFs → pypdf/pdfplumber; .docx → python-docx; many formats → unstructured.
</details>

### Q14 [difficulty: medium] [objective: Choose the appropriate Python package to extract document content]
A pipeline ingests vendor invoices as PDFs. `pypdf` runs without errors but returns empty strings for every page. What is the most likely cause, and the correct next step?

A. The PDFs are corrupt; re-download them from the vendor portal
B. The PDFs are scans with no embedded text layer; route them through an OCR path such as pytesseract
C. pypdf cannot parse multi-page PDFs; switch to BeautifulSoup
D. The PDFs are encrypted; extraction requires python-docx

<details><summary>Answer</summary>

**Correct:** B
**Why:** A text-layer extractor reads embedded text objects; a scanned PDF is just page images, so extraction "succeeds" with nothing to return. The content lives in pixels and needs OCR (pytesseract, or an OCR-capable document parser).
**Distractors:** A — corruption would raise errors, not clean empty output. C — pypdf handles multi-page PDFs fine; BeautifulSoup is for HTML markup. D — encrypted PDFs raise exceptions, and python-docx reads Word files, not PDFs.
**Decision rule:** Empty text from a PDF extractor = no text layer = scan ⇒ switch to the OCR path.
</details>

### Q15 [difficulty: medium] [objective: Choose the appropriate Python package to extract document content]
A knowledge base has already been exported as thousands of .html files sitting in a Unity Catalog volume. The team needs to extract the article bodies while dropping the `<nav>` and `<footer>` elements. Which package should they use?

A. scrapy, to spider through the article set
B. BeautifulSoup, to parse each file and select/remove elements
C. pytesseract, to read the rendered pages
D. Selenium, to load each page in a headless browser

<details><summary>Answer</summary>

**Correct:** B
**Why:** The decisive detail: the files are ALREADY exported locally. There is nothing to crawl or render — this is pure markup parsing plus element removal, exactly BeautifulSoup's job.
**Distractors:** A — scrapy is a crawling framework for fetching pages over HTTP; the fetch already happened. C — OCR reads images; these are text files. D — a browser is for pages that require JavaScript rendering; static exported HTML doesn't, and it adds massive overhead.
**Decision rule:** Files on disk → parse (BeautifulSoup). Pages to fetch → crawl (scrapy). Pixels → OCR (pytesseract).
</details>

### Q16 [difficulty: medium] [objective: Choose the appropriate Python package to extract document content]
A RAG corpus spans PDFs, Word documents, PowerPoint decks, HTML pages, and emails. The team wants a single extraction interface with the least custom code. Which approach fits?

A. Write per-format extractors with pypdf, python-docx, python-pptx, and BeautifulSoup, unified behind a custom dispatcher
B. Use the `unstructured` library, which partitions all of these formats through one API
C. Convert every file to an image and run pytesseract on all of them uniformly
D. Use scrapy with custom middlewares per file type

<details><summary>Answer</summary>

**Correct:** B
**Why:** The buried constraint is "single interface, least custom code" — `unstructured` exists precisely to partition heterogeneous document formats through one call, returning typed elements ready for chunking.
**Distractors:** A — works, but is exactly the multi-package dispatcher the constraint rules out. C — technically uniform, but lossy, slow, and absurd for files that already contain machine-readable text. D — scrapy is a web crawler, not a document parser.
**Decision rule:** "Many formats + least code" ⇒ a multi-format library (unstructured); per-format packages are for single-format pipelines needing fine control.
</details>

### Q17 [difficulty: easy] [objective: Choose the appropriate Python package to extract document content]
An HR team supplies its policy handbook as .docx files, and the pipeline must preserve the heading hierarchy so chunks can be labeled by section. Which package extracts the text and its paragraph/heading styles?

A. pypdf
B. pytesseract
C. python-docx
D. scrapy

<details><summary>Answer</summary>

**Correct:** C
**Why:** python-docx exposes paragraphs with their styles (Heading 1, Heading 2, body), which is exactly what section-aware chunk labeling needs.
**Distractors:** A — reads PDFs, not the Word XML container. B — OCR on rendered images would lose the style metadata entirely. D — crawls websites.
**Decision rule:** .docx in, structure needed → python-docx; nothing else reads Word styles.
</details>

### Q18 [difficulty: medium] [objective: Choose the appropriate Python package to extract document content]
A pipeline ingests quarterly financial report PDFs (digitally generated, with a text layer). Answers depend on large tables where each value must stay associated with its row and column headers. Plain `pypdf` extraction scrambles the reading order of table cells. Which package is the better fit?

A. pdfplumber, which uses page layout geometry to extract tables with their structure
B. pytesseract, to OCR the tables from page images
C. python-docx, after converting the PDFs to Word
D. BeautifulSoup, to parse the PDF's internal structure

<details><summary>Answer</summary>

**Correct:** A
**Why:** The decisive constraint is table structure preservation. pdfplumber reads character positions and rules/lines to reconstruct tables as rows × columns, keeping values bound to their headers.
**Distractors:** B — OCR is for missing text layers; these PDFs have one, and OCR adds recognition errors to precise financial figures. C — a lossy format conversion inserted to reach the wrong tool. D — BeautifulSoup parses HTML/XML markup; PDF is not markup.
**Decision rule:** Text-layer PDF + tables/layout matter → pdfplumber; text-layer PDF + plain prose → pypdf; no text layer → OCR.
</details>

---

### Q19 [difficulty: medium] [objective: Identify the operations and sequence to write chunked text into Delta tables in Unity Catalog]
Which sequence correctly prepares a document corpus for a Delta Sync vector index with Databricks-managed embeddings?

A. Parse documents → chunk → clean → save chunks as CSV files in DBFS → create the index on the CSV directory
B. Parse documents → clean/filter → chunk → write chunks to a Unity Catalog Delta table with a primary-key column → enable Change Data Feed → create the Delta Sync index pointing at the table's text column
C. Create the Delta Sync index directly over the raw PDF files in a UC volume → configure the index to parse and chunk automatically
D. Parse documents → clean/filter → chunk → write chunks as Parquet files in cloud storage → create the index on the Parquet path

<details><summary>Answer</summary>

**Correct:** B
**Why:** A Delta Sync index syncs from a UC-governed Delta table: chunks (with a unique key and metadata) land in the table first, CDF enables incremental sync (standard endpoints), and the index then computes embeddings from the designated text column.
**Distractors:** A — CSV in DBFS is not a UC Delta table; Delta Sync cannot source from it. C — indexes ingest rows from Delta tables; they do not parse or chunk raw files. D — bare Parquet lacks the Delta transaction log and CDF that sync depends on, and sits outside UC governance.
**Decision rule:** extract → clean → chunk → UC Delta table (PK + CDF) → index. Cleaning precedes chunking; the Delta table precedes the index.
</details>

### Q20 [difficulty: easy] [objective: Identify the operations and sequence to write chunked text into Delta tables in Unity Catalog]
Why must Change Data Feed be enabled on the source Delta table backing a Delta Sync index on a standard Vector Search endpoint?

A. It encrypts the chunk text before embedding
B. It lets the index sync incrementally by identifying which rows were inserted, updated, or deleted since the last sync
C. It is required to grant Unity Catalog permissions on the table
D. It enables hybrid keyword search on the index

<details><summary>Answer</summary>

**Correct:** B
**Why:** CDF records row-level changes, so a sync processes only the delta instead of re-reading and re-embedding the entire table each time.
**Distractors:** A — CDF has nothing to do with encryption. C — UC grants work on any table regardless of CDF. D — hybrid search is a query-type setting, unrelated to the change feed.
**Decision rule:** CDF = incremental sync. It's a prerequisite for Delta Sync on standard endpoints, and its purpose is change tracking.
</details>

### Q21 [difficulty: medium] [objective: Identify the operations and sequence to write chunked text into Delta tables in Unity Catalog]
A team fine-tuned its own embedding model and wants to precompute embeddings itself rather than letting Databricks compute them (self-managed embeddings, Delta Sync index). What must the source Delta table contain?

A. Only the chunk text column; the index computes vectors from it automatically
B. A primary-key column, the chunk text/metadata, and an embedding column of type array<float> populated before sync
C. The embeddings serialized as JSON strings in a STRING column
D. A column literally named `_id` holding the embeddings

<details><summary>Answer</summary>

**Correct:** B
**Why:** With self-managed embeddings the pipeline computes vectors upstream and writes them into an `array<float>` column; the index syncs those vectors as-is (and cannot later be converted to managed embeddings).
**Distractors:** A — text-only is the Databricks-MANAGED embedding pattern, the opposite of what was asked. C — the required type is `array<float>`, not JSON text. D — `_id` is a RESERVED column name in Vector Search, and embeddings don't go in the key column.
**Decision rule:** Managed = you supply text + model endpoint. Self-managed = you supply the `array<float>` vectors yourself, plus a primary key.
</details>

### Q22 [difficulty: hard] [objective: Identify the operations and sequence to write chunked text into Delta tables in Unity Catalog]
A documentation corpus is republished nightly: most articles are unchanged, some are edited, a few are added or removed. Retrieval must reflect the new content by the next morning, cost should stay low, and a full index rebuild is unacceptable. Which update pattern fits?

A. Drop and recreate the vector index from scratch after each publish
B. MERGE the re-chunked articles into the source Delta table (upserting changed rows, deleting removed ones), then run a scheduled triggered sync
C. Enable continuous sync so the index tracks the table in near-real time
D. Switch to a Direct Vector Access index and push vectors via the API after each publish

<details><summary>Answer</summary>

**Correct:** B
**Why:** MERGE captures upserts and deletes as row changes; CDF exposes exactly those rows; a nightly triggered sync embeds only what changed. All three constraints hold: next-morning freshness, minimal compute, no rebuild.
**Distractors:** A — is precisely the forbidden rebuild, re-embedding the unchanged majority nightly. C — continuous sync is a real feature, but it keeps provisioned compute running for real-time freshness nobody asked for — cost without benefit on a nightly cadence. D — Direct Vector Access abandons automatic sync entirely; the team takes on hand-rolled update code to replicate what Delta Sync already does.
**Decision rule:** Batch-refreshed corpus ⇒ MERGE + triggered sync. Continuous sync is for near-real-time requirements; Direct Vector Access is for when you must manage vectors yourself.
</details>

### Q23 [difficulty: hard] [objective: Identify the operations and sequence to write chunked text into Delta tables in Unity Catalog]
Which TWO operations are REQUIRED when preparing a chunk table for a Delta Sync index with Databricks-managed embeddings on a standard endpoint? (Choose TWO.)

A. Store the chunks in a Unity Catalog Delta table that includes a unique primary-key column
B. Enable Change Data Feed on that source table
C. Precompute the embeddings into an array<float> column before creating the index
D. Create the endpoint as storage-optimized so embeddings can be computed automatically
E. Ensure the embedding dimension is evenly divisible by 16

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** Delta Sync sources from a UC Delta table whose rows are uniquely keyed, and standard endpoints require CDF so sync can track row changes incrementally.
**Distractors:** C — precomputed vectors are the SELF-managed pattern; with managed embeddings Databricks computes them from the text column. D — endpoint type is orthogonal; managed embeddings work on standard endpoints (storage-optimized is about scale/cost, and supports triggered sync only). E — the divisible-by-16 constraint applies to precomputed embeddings on storage-optimized endpoints, not here.
**Decision rule:** Managed + standard = UC Delta table + PK + CDF. Keep the self-managed and storage-optimized constraints in their own boxes.
</details>

---

### Q24 [difficulty: medium] [objective: Identify needed source documents that provide necessary knowledge for a RAG application]
An HR assistant receives each user's employee_id with every request. It answers policy questions ("how does parental leave work?") well, but fails questions like "how many vacation days do I have left this year?". What should be added?

A. The vacation policy documents, re-chunked at finer granularity
B. A structured lookup (table or function tool) keyed by employee_id returning the employee's remaining balance
C. Fine-tuning on an export of current employee vacation balances
D. More HR handbook editions in the vector index to broaden coverage

<details><summary>Answer</summary>

**Correct:** B
**Why:** The app already holds the key (employee_id), and the failing answers are per-person, volatile values. That is a keyed structured lookup, not a knowledge-retrieval problem — no document in any index contains this user's current balance.
**Distractors:** A — the policy text explains rules; it can never contain an individual's live balance. C — bakes volatile per-person facts into weights: stale on day one, retrained forever, and a privacy hazard. D — more of the wrong knowledge type.
**Decision rule:** Answer = a specific value keyed by an ID ⇒ structured table/tool lookup. RAG is for unstructured knowledge; fine-tuning is for style/format, never volatile facts.
</details>

### Q25 [difficulty: medium] [objective: Identify needed source documents that provide necessary knowledge for a RAG application]
A device-support assistant answers installation and troubleshooting questions accurately for older product lines, but for the newly launched "Aurora" series it either hallucinates or says it doesn't know. Evaluation shows retrieval returns nothing relevant for Aurora queries. The Aurora manuals exist but were written after the corpus was ingested. What is the right fix?

A. Ingest the Aurora manuals and support articles into the vector index
B. Add a lookup table keyed by product serial number
C. Fine-tune the generator LLM on Aurora question-answer pairs
D. Raise K so the retriever returns more chunks per query

<details><summary>Answer</summary>

**Correct:** A
**Why:** The failures concern general explanatory knowledge (how to install/troubleshoot a product line) that simply is not in the corpus. This is the textbook case where adding documents IS the fix.
**Distractors:** B — a keyed lookup answers per-entity values; these questions are generic product knowledge, not per-serial facts. C — expensive, slow to update with each firmware release, and unnecessary when the knowledge exists as documents. D — retrieving more of a corpus that lacks Aurora content still returns zero Aurora chunks.
**Decision rule:** Missing general knowledge ⇒ add documents. Missing keyed values ⇒ add structured lookup. Diagnose which one is failing before choosing.
</details>

### Q26 [difficulty: easy] [objective: Identify needed source documents that provide necessary knowledge for a RAG application]
Which knowledge need is the POOREST fit for a vector-store RAG corpus?

A. Product installation manuals
B. Troubleshooting guides and how-to articles
C. Each customer's current outstanding account balance
D. Company policy and compliance documents

<details><summary>Answer</summary>

**Correct:** C
**Why:** Per-customer balances are volatile values keyed by an identifier; they belong in a governed table queried at runtime. Embedding them would make them stale immediately and retrievable by semantic accident rather than by key.
**Distractors:** A/B/D — all are stable unstructured prose: exactly what semantic retrieval over documents is for.
**Decision rule:** Unstructured, explanatory, relatively stable ⇒ RAG corpus. Structured, per-entity, volatile ⇒ table/tool lookup.
</details>

### Q27 [difficulty: medium] [objective: Identify needed source documents that provide necessary knowledge for a RAG application]
An e-commerce assistant quotes product prices from its vector index, but prices change hourly and customers are being told yesterday's numbers. The assistant receives the product SKU in context. Which design change fixes the staleness?

A. Re-embed the entire product catalog every hour
B. Have the assistant call a tool that queries the live price table by SKU at answer time
C. Fine-tune the model weekly on the current price list
D. Add a disclaimer to the prompt that prices may have changed

<details><summary>Answer</summary>

**Correct:** B
**Why:** The SKU is a key; the price is a volatile structured fact. A runtime lookup returns the value that is true at answer time — no index freshness race at all.
**Distractors:** A — heavy hourly embedding cost merely narrows the staleness window; between syncs it's still wrong, and price-by-SKU was never a semantic-similarity problem. C — weekly-stale by design, and retraining for data updates is the classic anti-pattern. D — an admission of wrong data, not a fix; customers asked for the price, not a caveat.
**Decision rule:** Freshness problems on keyed values are solved by moving the fact OUT of the index and INTO a runtime lookup — never by embedding faster.
</details>

### Q28 [difficulty: hard] [objective: Identify needed source documents that provide necessary knowledge for a RAG application]
An insurance assistant receives the caller's policy_id. Evaluation shows two distinct failure clusters: (1) "What is MY deductible?" — answers are generic or wrong; (2) any question about the new "CyberShield" product line — retrieval returns nothing relevant because the product launched after ingestion. Which TWO additions fix both clusters? (Choose TWO.)

A. A structured lookup keyed by policy_id returning the caller's coverage terms and deductible
B. Ingesting the CyberShield product documentation into the vector index
C. Fine-tuning the generator on a sample of customer policy records
D. Increasing K and adding a reranker to surface deeper results
E. Re-chunking the existing corpus with more overlap

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** The two clusters have different root causes needing different knowledge sources: cluster 1 is a keyed per-customer value ⇒ structured lookup; cluster 2 is missing general product knowledge ⇒ add the documents. One lever per failure mode.
**Distractors:** C — volatile private per-customer facts in model weights: stale, unretrainable at policy-change speed, and a privacy exposure. D — ranking harder within a corpus that contains neither the caller's deductible nor any CyberShield content retrieves nothing new. E — overlap changes chunk arithmetic, not corpus coverage.
**Decision rule:** Diagnose each failure cluster separately: keyed value ⇒ lookup; absent topic ⇒ ingest documents. No retrieval tuning can recover knowledge the corpus doesn't hold.
</details>

---

### Q29 [difficulty: easy] [objective: Identify the tools and metrics needed to evaluate retrieval performance]
Which statement correctly distinguishes Recall@K from Precision@K for retrieval evaluation?

A. Recall@K measures the fraction of the relevant documents that appear in the top K; Precision@K measures the fraction of the top K that are relevant
B. Recall@K measures ranking order; Precision@K measures embedding quality
C. Recall@K is computed over the whole corpus; Precision@K only over labeled queries
D. They are identical whenever K is greater than 1

<details><summary>Answer</summary>

**Correct:** A
**Why:** Both are set-based metrics over the top-K results: recall asks "did we find the relevant items?", precision asks "how much of what we returned is relevant?".
**Distractors:** B — neither metric is rank-sensitive (that's MRR/NDCG) and neither directly measures embeddings. C — both are computed per labeled query over its top-K results. D — they coincide only in degenerate cases, not as a rule.
**Decision rule:** Recall = coverage of relevant items in top K; Precision = purity of the top K. Rank order needs MRR or NDCG.
</details>

### Q30 [difficulty: medium] [objective: Identify the tools and metrics needed to evaluate retrieval performance]
A RAG pipeline retrieves 5 chunks and injects all of them into the generator's prompt. Offline tests show the generator reliably ignores irrelevant passages but cannot answer when the single gold passage is absent. Each eval query has exactly one labeled gold chunk. Which retrieval metric should be optimized first?

A. Precision@5
B. Recall@5
C. NDCG@5
D. Mean Reciprocal Rank

<details><summary>Answer</summary>

**Correct:** B
**Why:** The buried constraint: irrelevant passages are harmless, missing the gold passage is fatal, and all 5 are injected regardless of order. The only thing that matters is whether the gold chunk is IN the top 5 — that is Recall@5 (equivalently hit rate here).
**Distractors:** A — precision penalizes the harmless irrelevant passages. C — NDCG rewards ranking quality, but the generator sees all 5 positions identically. D — MRR cares where in the list the gold chunk sits; position 1 vs 5 changes nothing downstream.
**Decision rule:** When all K passages are consumed equally by the generator, presence (recall/hit rate) is the metric; rank-sensitive metrics matter only when position affects consumption.
</details>

### Q31 [difficulty: medium] [objective: Identify the tools and metrics needed to evaluate retrieval performance]
An internal enterprise search page shows a ranked result list. Analytics show users almost always click only the first result, and each query has a single correct document. Which metric best captures search quality for this UI?

A. Recall@100
B. Precision@20
C. Mean Reciprocal Rank (MRR)
D. Total indexed document count

<details><summary>Answer</summary>

**Correct:** C
**Why:** With one correct document per query and users consuming only the top of the list, quality = how high the first (only) correct result ranks. MRR averages 1/rank of the first relevant hit — exactly that.
**Distractors:** A — the correct document being "somewhere in 100" is worthless to a user who reads one result. B — precision over 20 slots misweights a UI where slot 1 dominates. D — corpus size is not a quality metric at all.
**Decision rule:** Single relevant item + position-sensitive consumption ⇒ MRR. The metric must mirror how results are actually consumed.
</details>

### Q32 [difficulty: medium] [objective: Identify the tools and metrics needed to evaluate retrieval performance]
A team builds a retrieval evaluation set where SMEs label each query-document pair on a graded scale (2 = highly relevant, 1 = partially relevant, 0 = irrelevant), and the product displays a ranked list where order matters throughout. Which metric uses both the graded labels and the ranking positions?

A. Hit rate
B. Recall@K
C. Precision@K
D. NDCG

<details><summary>Answer</summary>

**Correct:** D
**Why:** NDCG is the only listed metric that consumes graded (non-binary) relevance AND discounts by position, rewarding lists that put highly relevant items first.
**Distractors:** A/B/C — all binarize relevance and ignore order within the top K; the SMEs' 2-vs-1 distinction would be thrown away.
**Decision rule:** Graded relevance labels + order matters ⇒ NDCG. Binary labels + presence only ⇒ recall/hit rate.
</details>

### Q33 [difficulty: easy] [objective: Identify the tools and metrics needed to evaluate retrieval performance]
An evaluation set has exactly one labeled gold chunk per query. The team reports "hit rate @ 10". How does this relate to Recall@10?

A. They are equal in this setting — with one relevant item, "at least one hit in 10" and "fraction of relevant items found in 10" coincide
B. Hit rate is always strictly higher than recall
C. Hit rate measures latency, recall measures quality
D. Hit rate requires graded relevance labels, recall requires binary ones

<details><summary>Answer</summary>

**Correct:** A
**Why:** With a single gold item, the query either retrieves it (recall 1, hit 1) or not (0, 0) — the metrics are identical per query and in aggregate.
**Distractors:** B — with multiple relevant items per query hit rate ≥ recall, but not "always strictly higher," and here they're equal. C — both are quality metrics; neither measures latency. D — inverted nonsense: both work from binary labels.
**Decision rule:** Single ground-truth item per query ⇒ hit rate@K ≡ Recall@K; the distinction only appears with multiple relevant items.
</details>

### Q34 [difficulty: hard] [objective: Identify the tools and metrics needed to evaluate retrieval performance]
A RAG endpoint injects K = 20 retrieved passages (~300 tokens each) into every prompt. Offline evaluation: Recall@20 = 0.98, Precision@20 = 0.15. Token spend is the team's top cost driver, and answer quality must not regress. What should the team do?

A. Increase K to 50 to push recall toward 1.0
B. Rerank the top 20 and pass only the top 5 to the generator, verifying Recall-after-rerank@5 stays near 0.98
C. Switch to a lower-dimension embedding model to reduce token spend
D. Keep K = 20 but truncate each passage to 50 tokens

<details><summary>Answer</summary>

**Correct:** B
**Why:** Precision 0.15 means ~17 of 20 injected passages are noise — the token budget is buying irrelevance. The gold content is almost always within the 20 (recall 0.98), so a reranker can lift it into a top-5 slice, cutting prompt tokens ~4× while the recall check guards the "no quality regression" constraint.
**Distractors:** A — recall is already 0.98; K = 50 multiplies the dominant cost for a ~0.02 headroom. C — dimension affects vector storage/search cost, not the LLM prompt-token bill the scenario names. D — indiscriminate truncation mutilates the relevant passages too, attacking quality directly.
**Decision rule:** High recall + low precision + token cost pressure ⇒ overfetch, rerank, cut K — and re-measure recall at the new K before shipping.
</details>

---

### Q35 [difficulty: medium] [objective: Apply advanced chunking strategies in retrieval system design]
A team's 128-token chunks retrieve very precisely (the matched chunk is nearly always on-topic), but generated answers are wrong because each chunk lacks the surrounding procedure steps the generator needs. An earlier experiment with 1,000-token chunks hurt retrieval precision. Which strategy resolves the tension?

A. Return to 1,000-token chunks and accept the precision loss
B. Parent-document (small-to-big) retrieval: embed and search the small chunks, but return each match's parent section to the generator
C. Increase K so more 128-token fragments are retrieved
D. Add a reranker over the 128-token results

<details><summary>Answer</summary>

**Correct:** B
**Why:** The constraint pair — small chunks retrieve best, large contexts generate best — is exactly what parent-document retrieval decouples: precision at search time from context completeness at generation time.
**Distractors:** A — re-accepts the precision loss the team already measured. C — more disjoint fragments are not contiguous procedure context, and K passages may come from unrelated documents. D — reranking reorders the fragments; each is still 128 tokens of missing context.
**Decision rule:** "Retrieves the right spot but the generator lacks context" ⇒ search small, return big (parent/section retrieval) — not bigger chunks, not more chunks.
</details>

### Q36 [difficulty: medium] [objective: Apply advanced chunking strategies in retrieval system design]
A documentation set covers 12 products with deeply nested Markdown headings, and many sections in different products share nearly identical wording ("Configuring authentication", "Rotating keys"). Retrieved chunks are frequently from the wrong product. Which chunking approach addresses this?

A. Header-aware splitting that stores the heading path (product → guide → section) with each chunk — prepended to the text and kept as filterable metadata
B. Fixed 512-token chunks with higher overlap so headings appear in more chunks
C. Semantic chunking based on embedding-similarity breakpoints
D. Reducing chunk size so each chunk carries less ambiguous content

<details><summary>Answer</summary>

**Correct:** A
**Why:** The failure is lost provenance: near-identical section text is only disambiguated by WHERE it sits in the hierarchy. Splitting on the explicit Markdown structure and carrying the heading breadcrumb makes each chunk self-identifying — embeddable context plus a metadata filter (the biggest retrieval-quality lever).
**Distractors:** B — overlap duplicates ambiguous text; a heading string incidentally caught in some chunks is not systematic provenance. C — a real technique, but it finds topical boundaries the Markdown already declares explicitly, and adds nothing about which product a chunk belongs to. D — smaller chunks carry LESS disambiguating context, worsening the confusion.
**Decision rule:** When documents have explicit hierarchy and cross-document ambiguity, chunk on the structure and attach the hierarchy path as content + metadata.
</details>

### Q37 [difficulty: easy] [objective: Apply advanced chunking strategies in retrieval system design]
What does SEMANTIC chunking do, in contrast to fixed-size chunking?

A. Splits text wherever the embedding similarity between adjacent segments drops, so chunk boundaries fall at topic shifts rather than at arbitrary token counts
B. Splits text into equal token counts but names each chunk with an LLM-generated title
C. Groups documents into chunks according to their metadata fields
D. Compresses each chunk with an LLM summary before embedding

<details><summary>Answer</summary>

**Correct:** A
**Why:** Semantic chunking measures adjacent-segment embedding similarity and cuts where similarity falls, aligning boundaries with meaning so a single chunk holds one coherent topic.
**Distractors:** B — titling doesn't move the boundaries; it's still fixed-size. C — metadata grouping is corpus organization, not boundary detection. D — that describes summary/contextual compression, a different technique.
**Decision rule:** Semantic chunking = similarity-driven boundary placement; use it when documents lack explicit structure and fixed-size cuts split topics mid-thought.
</details>

### Q38 [difficulty: hard] [objective: Apply advanced chunking strategies in retrieval system design]
A RAG app over 10-K financial filings fails numeric questions. Root cause: fixed 512-token chunking slices large financial tables mid-row, separating values from their headers, and plain table text embeds poorly against natural-language questions. Which TWO changes address this? (Choose TWO.)

A. Treat each table as an atomic unit during chunking — never split a table across chunks
B. Store an LLM-generated natural-language summary (or header-preserving row serialization) of each table as the embedded representation, linked to the full table for the generator
C. Reduce the chunk size to 128 tokens for finer granularity
D. Increase the chunk overlap to 50% so rows repeat across chunks
E. Re-run OCR on the filings at a higher resolution

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** Two independent failures need two levers: (A) structural integrity — extract tables as whole elements so values stay bound to headers; (B) retrievability — raw table cells embed poorly against prose questions, so embed a natural-language surrogate (summary or serialized rows with headers) that points back to the intact table.
**Distractors:** C — smaller chunks slice the tables into even more fragments. D — overlap duplicates fragments; rows still detach from their headers at every boundary. E — extraction quality was not the failure; the text is already correct, just split and embedded badly.
**Decision rule:** Tables in RAG: keep them atomic, and embed a text representation built for semantic matching — chunk-arithmetic knobs (size/overlap) cannot fix structural splitting.
</details>

---

### Q39 [difficulty: easy] [objective: Describe the role of re-ranking in retrieval systems]
In a retrieve-then-rerank-then-generate pipeline, what is the correct division of labor?

A. The retriever scores every corpus document jointly with the query; the reranker samples candidates; the LLM ranks them
B. The retriever (bi-encoder + ANN index) rapidly produces a broad candidate set from millions of documents; the reranker (cross-encoder) rescores that small set with joint query-document attention for precision; the LLM generates the answer from the final top results
C. The reranker runs before the retriever to prune the corpus; the retriever then orders what remains
D. The LLM retrieves and ranks documents; the reranker verifies the generated answer

<details><summary>Answer</summary>

**Correct:** B
**Why:** The stages trade scope for accuracy: precomputed document embeddings make ANN retrieval fast but query-agnostic; the cross-encoder reads query and document together — far more accurate, far too slow for the full corpus, ideal for reordering a few dozen candidates before generation.
**Distractors:** A — joint scoring of the whole corpus per query is computationally impossible at scale; the roles are scrambled. C — reranking by definition operates ON retrieved candidates; nothing exists to rerank before retrieval. D — the LLM neither searches the index nor is "verified" by a reranker.
**Decision rule:** Retriever = broad and fast (recall). Reranker = narrow and accurate (precision on candidates). LLM = synthesis. Each stage narrows the previous stage's output.
</details>

### Q40 [difficulty: medium] [objective: Describe the role of re-ranking in retrieval systems]
Evaluation of a Vector Search-backed RAG agent shows Recall@50 = 0.95 but Recall@5 = 0.42, and the generator receives only 5 passages. LLM generation dominates end-to-end latency. What should the engineer do?

A. Pass all 50 passages to the generator
B. Enable the built-in reranker (`databricks_reranker`) on `similarity_search` so the overfetched candidates are reordered and the top 5 passed on
C. Replace the embedding model and rebuild the index
D. Switch the endpoint to storage-optimized for better ranking

<details><summary>Answer</summary>

**Correct:** B
**Why:** The gold passage is almost always in the top 50 but rarely in the top 5 — a pure ordering problem, the reranker's exact job. The built-in reranker overfetches (~50 docs) and reranks in under a second (~15% typical quality gain); with LLM latency dominating, the added time is marginal.
**Distractors:** A — a 10× prompt-token bill and context stuffed with noise, to avoid a sub-second fix. C — candidate generation is already succeeding (0.95 @ 50); rebuilding the index attacks the healthy stage at maximum cost. D — endpoint type governs scale/cost/latency and actually ADDS query latency; it does not change ranking quality.
**Decision rule:** High recall at large K + low recall at the K you serve ⇒ rerank the overfetched candidates. Rebuild the retriever only when recall is poor even at large K.
</details>

### Q41 [difficulty: medium] [objective: Describe the role of re-ranking in retrieval systems]
A product team wants reranking for its catalog search bar, which must keep p99 end-to-end latency under 100 ms. Which approach is appropriate on Databricks?

A. Use the built-in `databricks_reranker`, which reranks 50 overfetched results per query
B. Rerank the candidates with a foundation-model LLM prompt per query
C. Deploy a lightweight cross-encoder (e.g., a TinyBERT MS-MARCO model) on a custom Model Serving endpoint and rerank a small candidate set
D. Switch the index to a storage-optimized endpoint to speed up reranking

<details><summary>Answer</summary>

**Correct:** C
**Why:** The decisive constraint is the <100 ms budget. The built-in reranker takes roughly 250 ms–1 s over its ~50 overfetched results — fine for RAG agents where LLM latency dominates, disqualifying here. The documented pattern for tight budgets is a small self-served cross-encoder over few candidates.
**Distractors:** A — the right tool for agent/RAG latency profiles, mismatched to a sub-100 ms search bar. B — an LLM call per query is the slowest possible reranker. D — storage-optimized endpoints ADD ~250 ms query latency and have no reranking role.
**Decision rule:** Reranking choice is a latency-budget decision: LLM-dominated pipelines → built-in reranker; sub-100 ms interactive search → lightweight self-hosted cross-encoder (or no reranking).
</details>

### Q42 [difficulty: medium] [objective: Describe the role of re-ranking in retrieval systems]
During an architecture review of a RAG system, engineers debate what adding a reranker can and cannot do. Which TWO statements are correct? (Choose TWO.)

A. A cross-encoder reranker processes the query and each candidate document together, making it more accurate than bi-encoder similarity but too expensive to score the entire corpus
B. The ANN retriever can search millions of documents in milliseconds because document embeddings are precomputed independently of the query
C. A well-configured reranker can surface relevant documents that the retriever never returned in its candidate set
D. Reranking increases the total number of relevant documents available to the pipeline
E. The generator LLM should be used to rank the full corpus whenever answer quality matters

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** These state the two complementary halves of the architecture: query-conditioned cross-attention buys the reranker its precision and costs it its scalability; query-independent precomputation buys the retriever its speed and costs it precision.
**Distractors:** C — a reranker only reorders the candidates it is given; a document the retriever missed is invisible to it (recall ceiling is set upstream). D — same fallacy: reranking redistributes rank, it adds nothing to the pool. E — running an LLM over the full corpus per query is neither feasible nor its role.
**Decision rule:** Rerankers raise precision within the retrieved set; only the retriever (or a bigger overfetch) can raise the recall ceiling.
</details>
