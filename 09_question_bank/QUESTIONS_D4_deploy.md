# QUESTIONS_D4_deploy — Assembling & Deploying (Domain 4, 22%)

68 original questions. Style follows the official March 2026 sample items (see `00_exam_strategy/OFFICIAL_SAMPLE_ANALYSIS.md`): one buried decisive constraint per scenario; distractors are real techniques mismatched to the constraint. Facts sourced from `13_sources/research_vector_search_serving.md` and `13_sources/research_agents_mcp_apps.md` (verified 2026-08-07).

Sections: pyfunc chains Q1–Q5 · endpoint resource access Q6–Q10 · simple chains Q11–Q13 · RAG packaging Q14–Q17 · UC registration Q18–Q21 · Vector Search create+query Q22–Q26 · FMAPI serving Q27–Q30 · Vector Search config/concepts Q31–Q39 · ai_query batch Q40–Q43 · persistent memory Q44–Q47 · CI/CD Q48–Q52 · MCP Q53–Q58 · prompt lifecycle Q59–Q61 · UI + auth Q62–Q66 · Vector Search concepts (coverage-audit additions) Q67–Q68.

---

### Q1 [difficulty: medium] [objective: Create and deploy a pyfunc model chain with pre- and post-processing]
A GenAI engineer deploys this custom pyfunc model to Mosaic AI Model Serving. Outputs are correct, but under load the endpoint's P99 latency is far above target and CPU utilization spikes on every request.

```python
import mlflow

class TicketSummarizer(mlflow.pyfunc.PythonModel):
    def predict(self, context, model_input):
        from transformers import pipeline
        summarizer = pipeline("summarization",
                              model=context.artifacts["model_dir"])
        cleaned = [strip_html(t) for t in model_input["ticket_text"]]
        outputs = summarizer(cleaned)
        return [o["summary_text"].strip() for o in outputs]
```

Which change fixes the performance problem?

A. Move the `pipeline(...)` construction into `load_context()` so the model is loaded once per replica instead of once per request
B. Replace the `strip_html` list comprehension with a pandas `apply` for vectorized pre-processing
C. Return the raw `outputs` list and move the `.strip()` post-processing into the client application
D. Enable scale-to-zero on the endpoint so idle replicas do not consume CPU

<details><summary>Answer</summary>

**Correct:** A
**Why:** `predict()` runs on every request; `load_context()` runs once when a replica initializes. Rebuilding the transformers pipeline per request is the classic pyfunc anti-pattern — expensive one-time initialization belongs in `load_context()`, per-request pre/post-processing belongs in `predict()`.
**Distractors:** B — string cleanup is trivial; the cost is model loading, not the comprehension. C — post-processing is microseconds; moving it breaks the "single deployable unit" benefit and fixes nothing. D — scale-to-zero saves idle cost; it does nothing for per-request latency under load.
**Decision rule:** Heavy init → `load_context()`; per-request transforms → `predict()`. A model rebuilt inside `predict()` is always the bug.
</details>

### Q2 [difficulty: medium] [objective: Create and deploy a pyfunc model chain with pre- and post-processing]
A pyfunc RAG chain queries a Vector Search index by reading a personal access token from a `DATABRICKS_TOKEN` environment variable set on the serving endpoint. A security review flags the long-lived token, and the endpoint broke last month when the token expired. The team wants the platform-recommended fix.

A. Rotate the PAT automatically every 30 days with a scheduled job that updates the endpoint's environment variables
B. Move the PAT into a Databricks secret scope and read it in `load_context()` at container startup
C. Re-log the model declaring `DatabricksVectorSearchIndex` (and any called endpoints) in the `resources` parameter of `mlflow.pyfunc.log_model()`, then redeploy so serving injects short-lived, auto-rotated credentials
D. Replace the user PAT with a service principal PAT that has workspace-admin permissions

<details><summary>Answer</summary>

**Correct:** C
**Why:** Automatic authentication passthrough is the documented pattern: declare dependent Databricks resources at logging time via `resources=`, and deployment provisions short-lived, automatically rotated credentials scoped to exactly those resources. No stored token, no expiry incident, least privilege.
**Distractors:** A — automates the problem instead of removing it; the credential is still long-lived between rotations. B — better hygiene but still a static token doing what the platform does natively. D — swaps one long-lived token for a *more* privileged one; worse.
**Decision rule:** For Databricks-resource access from a served model, the answer is `resources=` at log time — never a stored token of any kind.
</details>

### Q3 [difficulty: easy] [objective: Create and deploy a pyfunc model chain with pre- and post-processing]
In a custom `mlflow.pyfunc.PythonModel` that wraps an LLM with input cleaning and output formatting, which placement of logic is correct?

A. One-time expensive initialization (loading artifacts, building clients) in `load_context()`; per-request pre-processing, inference, and post-processing in `predict()`
B. All logic in `__init__()`, since MLflow serializes the fully constructed object
C. Pre-processing in `load_context()`, inference in `predict()`, post-processing in a separate registered model
D. All logic in `predict()`, since `load_context()` is only called during local testing

<details><summary>Answer</summary>

**Correct:** A
**Why:** The pyfunc contract: `load_context()` fires once per replica at initialization with access to logged artifacts; `predict(context, model_input)` fires per request and should contain the request-scoped pre/post-processing around inference.
**Distractors:** B — `__init__` runs before artifacts/credentials exist and constructed clients often can't be pickled. C — per-request pre-processing in a once-per-replica hook is wrong; splitting post-processing into a second model destroys the single-unit chain. D — `load_context()` runs in serving too; putting init in `predict()` is the Q1 latency bug.
**Decision rule:** Once-per-replica → `load_context()`; once-per-request → `predict()`.
</details>

### Q4 [difficulty: medium] [objective: Create and deploy a pyfunc model chain with pre- and post-processing]
A telecom must deploy an assistant that (1) redacts account numbers using company-specific regex rules before the text reaches a Foundation Model API endpoint, and (2) reshapes the model's answer into an internal JSON envelope consumed by three downstream systems. Compliance requires the redaction logic to be **versioned and reviewed as part of the deployed model itself**. What should the engineer build?

A. Enable AI Gateway PII detection in Mask mode on the FM endpoint and let each consumer reshape the response
B. A custom pyfunc `PythonModel` whose `predict()` applies the regex redaction, calls the FM endpoint, and formats the JSON envelope — logged and served as one model
C. A system prompt instructing the model to ignore any account numbers and to always answer in the internal JSON format
D. A shared client library that every consumer application imports to redact inputs and parse outputs

<details><summary>Answer</summary>

**Correct:** B
**Why:** The buried constraint is that the pre/post-processing must ship *inside the versioned model artifact*. A pyfunc chain packages regex redaction (pre), the endpoint call, and JSON shaping (post) as one logged, registered, reviewable, deployable unit.
**Distractors:** A — Gateway PII masking is generic, not the company's specific regex rules, and does no response reshaping. C — prompting is not a guardrail; the account numbers still reach the model and JSON compliance is best-effort. D — logic duplicated at every consumer is exactly what "versioned with the model" forbids.
**Decision rule:** "Custom pre/post logic must be versioned/deployed with the model" ⇒ custom pyfunc chain, not gateway toggles, prompts, or client code.
</details>

### Q5 [difficulty: hard] [objective: Create and deploy a pyfunc model chain with pre- and post-processing]
A team logs this agent and deployment to Model Serving fails; after they force it through, the served model gets `PERMISSION_DENIED` calling the index. **Choose TWO changes required for this model to deploy and run correctly.**

```python
class DocsAgent(mlflow.pyfunc.PythonModel):
    def load_context(self, context):
        self.index = VectorSearchClient().get_index(
            index_name="prod.rag.docs_idx")

    def predict(self, context, model_input):
        docs = self.index.similarity_search(
            query_text=model_input["question"][0],
            columns=["chunk"], num_results=5)
        return build_answer(docs)

with mlflow.start_run():
    mlflow.pyfunc.log_model(name="docs_agent",
                            python_model=DocsAgent())
```

A. Log the model with a signature (e.g., by providing an `input_example`), since Model Serving requires one
B. Declare `resources=[DatabricksVectorSearchIndex(index_name="prod.rag.docs_idx")]` in `log_model()` so serving provisions credentials for the index
C. Remove `load_context()` — custom pyfunc models may only define `predict()`
D. Rename `predict()` to `run()` to match the serving invocation contract
E. Replace `pip` dependencies with a `conda_env`, which serving requires

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** Two independent defects: (1) no signature/input example was logged, and Model Serving cannot stand up an endpoint without a model signature; (2) the Vector Search dependency was never declared via `resources=`, so no short-lived credentials are provisioned and every `similarity_search` call is denied.
**Distractors:** C — `load_context()` is a supported (and recommended) hook. D — `predict(context, model_input)` is the correct contract. E — pip requirements are fully supported; conda is not mandated.
**Decision rule:** Serving deployment checklist: signature + dependencies + `resources=` for every Databricks resource the model touches.
</details>

### Q6 [difficulty: medium] [objective: Control access to resources from model serving endpoints]
A RAG agent works perfectly when invoked in the author's notebook. After `agents.deploy()`, every request fails with `PERMISSION_DENIED` when the agent queries its Vector Search index. What is the most likely cause?

A. The author lost `SELECT` on the index's source Delta table when the model was deployed
B. The index's endpoint must be scaled up before a serving endpoint may query it
C. In the notebook the agent used the author's credentials; the deployed agent has none for the index because it was not declared in `resources=` at logging time
D. Model Serving blocks outbound calls to Vector Search unless the workspace is on serverless compute

<details><summary>Answer</summary>

**Correct:** C
**Why:** In a notebook, ambient user credentials make everything work. A deployed model runs with only the short-lived credentials minted for resources declared at `log_model()` time. Docs explicitly say: auth errors in a deployed agent → check the logged `resources`. Fix: re-log with `DatabricksVectorSearchIndex(...)` declared and redeploy.
**Distractors:** A — the author's grants are irrelevant to the serving identity, and nothing revokes them at deploy. B — capacity issues produce timeouts/5xx, not permission errors. D — no such block; serverless is a Vector Search prerequisite, not a serving egress rule.
**Decision rule:** "Works in notebook, 403 when deployed" ⇒ missing `resources=` declaration, not missing user grants.
</details>

### Q7 [difficulty: medium] [objective: Control access to resources from model serving endpoints]
A deployed analytics agent queries UC tables where row filters restrict each analyst to their own region. Requests must execute with **the querying analyst's own permissions**, not a shared identity. Which logging approach is correct?

A. Grant the endpoint's service principal `SELECT` on all regional tables and instruct the LLM to filter rows by the user's region
B. Log the agent with `auth_policy=AuthPolicy(system_auth_policy=..., user_auth_policy=UserAuthPolicy(api_scopes=[...]))` and create the `WorkspaceClient` with `ModelServingUserCredentials()` inside the agent to act on behalf of the user
C. Deploy one serving endpoint per region, each with a region-scoped service principal
D. Require callers to include their personal access token in the request payload and use it for table queries

<details><summary>Answer</summary>

**Correct:** B
**Why:** On-behalf-of-user authorization is the mechanism for per-user enforcement: declare a `UserAuthPolicy` with downscoped API scopes at log time, then obtain the end user's identity at request time via `ModelServingUserCredentials`. UC row filters then apply to the actual caller.
**Distractors:** A — a shared over-privileged SP plus prompt-level "filtering" is not enforcement; the LLM can leak any row it can read. C — endpoint-per-region explodes operations and still doesn't identify the individual user. D — PATs in payloads are long-lived secrets in transit/logs; the anti-pattern every time.
**Decision rule:** "Results must respect the *caller's* permissions" ⇒ OBO (`AuthPolicy` + `ModelServingUserCredentials`), never a broad service principal.
</details>

### Q8 [difficulty: hard] [objective: Control access to resources from model serving endpoints]
A workspace admin has enabled on-behalf-of-user authorization, and an agent is logged with a valid `AuthPolicy`. Deployed requests still fail when the agent constructs its client:

```python
class HrAgent(mlflow.pyfunc.PythonModel):
    def __init__(self):
        self.w = WorkspaceClient(
            credentials_strategy=ModelServingUserCredentials())

    def predict(self, context, model_input):
        return answer_from(self.w, model_input)
```

What is wrong?

A. `ModelServingUserCredentials` requires the endpoint to run with scale-to-zero disabled
B. The `WorkspaceClient` must be created inside `predict()` (or `predict_stream()`), because the end user's identity is only available at request time — `__init__` runs before any user context exists
C. `HrAgent` must also pass the user's OAuth token explicitly as a `predict()` argument
D. On-behalf-of-user authorization only works for agents authored with LangChain

<details><summary>Answer</summary>

**Correct:** B
**Why:** The documented rule: instantiate the OBO client inside `predict`/`predict_stream`, not in `__init__` (or `load_context`), because the querying user's identity is only known when a request arrives. At construction time there is no user, so the credential strategy cannot resolve.
**Distractors:** A — scale-to-zero is unrelated to identity resolution. C — the platform forwards the downscoped user token; it is never passed manually through the payload. D — OBO is framework-agnostic; it's an MLflow/serving capability.
**Decision rule:** OBO client construction is per-request (`predict`), never per-replica (`__init__`/`load_context`).
</details>

### Q9 [difficulty: easy] [objective: Control access to resources from model serving endpoints]
What happens when an agent is logged with `resources=[DatabricksServingEndpoint(...), DatabricksVectorSearchIndex(...)]` and then deployed?

A. Deployment provisions short-lived, automatically rotated credentials that let the served agent access exactly the declared resources
B. The declared resources are copied into the serving container image for offline access
C. Every workspace user gains `CAN QUERY` on the declared resources
D. The endpoint runs with the logging user's full workspace permissions

<details><summary>Answer</summary>

**Correct:** A
**Why:** That is automatic authentication passthrough: the `resources` declaration tells deployment which Databricks dependencies to mint scoped, short-lived, auto-rotated credentials for.
**Distractors:** B — nothing is copied; access is live at request time. C — declarations affect the *endpoint's* identity, not user grants. D — the served agent gets least-privilege scoped credentials, not the author's identity.
**Decision rule:** `resources=` ⇒ scoped short-lived credentials for the endpoint — no data copies, no user grants, no author identity.
</details>

### Q10 [difficulty: medium] [objective: Control access to resources from model serving endpoints]
A RAG agent retrieves context with `similarity_search()` against `prod.kb.docs_index` and generates answers by calling the `databricks-claude-sonnet` pay-per-token endpoint. **Choose TWO resources that must be declared in `resources=` when logging the agent.**

A. `DatabricksVectorSearchIndex(index_name="prod.kb.docs_index")`
B. `DatabricksServingEndpoint(endpoint_name="databricks-claude-sonnet")`
C. `DatabricksTable(table_name="prod.kb.docs_source")` — the index's source Delta table
D. `DatabricksSQLWarehouse(warehouse_id=...)` for the retrieval queries
E. A secret scope containing the author's personal access token

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** The agent touches exactly two Databricks resources at request time: the Vector Search index it queries and the foundation-model serving endpoint it calls. Both must be declared for auth passthrough — the classic RAG pair from the docs.
**Distractors:** C — retrieval goes through the index, not the source table; the table is a sync-time dependency, not a runtime one. D — `similarity_search` doesn't use a SQL warehouse. E — PATs are never part of the pattern.
**Decision rule:** Declare what the agent calls at *serving time*: index + LLM endpoint for a standard RAG agent.
</details>

### Q11 [difficulty: medium] [objective: Code a simple chain using LangChain or a similar tool]
Which composition correctly assembles a simple RAG chain so the retriever's documents and the user's question both reach the prompt, and the model output is returned as a plain string?

A. `chain = prompt | retriever | llm | StrOutputParser()`
B. `chain = {"context": retriever | format_docs, "question": RunnablePassthrough()} | prompt | llm | StrOutputParser()`
C. `chain = retriever | llm | prompt | StrOutputParser()`
D. `chain = {"context": retriever | format_docs, "question": RunnablePassthrough()} | llm | prompt | StrOutputParser()`

<details><summary>Answer</summary>

**Correct:** B
**Why:** Data must flow inputs → prompt → model → parser: build the prompt's variables (retrieved context plus passed-through question), render the prompt, invoke the LLM, parse to string.
**Distractors:** A — the prompt can't render before retrieval supplies `context`, and a retriever can't consume a rendered prompt. C — the LLM runs before any prompt exists. D — swaps `llm` and `prompt`; the model would receive an unrendered variable dict.
**Decision rule:** LCEL order is fixed: input mapping → prompt → llm → output parser.
</details>

### Q12 [difficulty: medium] [objective: Code a simple chain using LangChain or a similar tool]
An engineer is coding a LangChain RAG chain that must call a Claude model served on a workspace Foundation Model API endpoint and retrieve from a Mosaic AI Vector Search index, using the supported integration with workspace-native authentication. Which components should they use?

A. `ChatDatabricks(endpoint="databricks-claude-sonnet")` and the Vector Search retriever/tool from the `databricks-langchain` package
B. `ChatOpenAI(base_url="https://<workspace>/serving-endpoints", api_key=<PAT>)` and a FAISS store loaded from an index export
C. Raw `requests.post()` calls to the serving endpoint inside a `RunnableLambda`, with the index queried over REST using a hardcoded token
D. `ChatDatabricks` for generation, with the source Delta table read directly via Spark for retrieval

<details><summary>Answer</summary>

**Correct:** A
**Why:** `databricks-langchain` is the supported integration: `ChatDatabricks` targets workspace serving endpoints and the Vector Search retriever/`VectorSearchRetrieverTool` queries the index — both using Databricks unified auth rather than embedded tokens.
**Distractors:** B — bolting a PAT into an OpenAI client loses the native integration and plants a long-lived secret. C — hand-rolled REST with a hardcoded token is the credential anti-pattern and reimplements the SDK. D — scanning the source table with Spark is not similarity search; the index exists precisely for ANN retrieval.
**Decision rule:** On Databricks, chain components come from `databricks-langchain` (ChatDatabricks + Vector Search retriever) — never PAT-configured generic clients.
</details>

### Q13 [difficulty: medium] [objective: Code a simple chain using LangChain or a similar tool]
This chain deploys successfully, but answers never reflect the retrieved documents, even though the retriever returns relevant chunks when tested alone:

```python
prompt = ChatPromptTemplate.from_template(
    "You are a support assistant. Answer the question.\n"
    "Question: {question}")

chain = ({"context": retriever | format_docs,
          "question": RunnablePassthrough()}
         | prompt | llm | StrOutputParser())
```

What is the bug?

A. `num_results` on the retriever is too low, so no documents reach the chain
B. The prompt template never references `{context}`, so the retrieved documents are computed and then silently dropped
C. `RunnablePassthrough()` must come first in the input mapping dict
D. `StrOutputParser()` strips the context from the model's response

<details><summary>Answer</summary>

**Correct:** B
**Why:** The input map builds a `context` key, but the template only interpolates `{question}` — the retrieved text is never rendered into the prompt, so the LLM answers from parametric knowledge alone. Fix: add `Context: {context}` to the template.
**Distractors:** A — the retriever demonstrably returns chunks; they're lost after retrieval, not before. C — dict key order is irrelevant to LCEL. D — the parser converts the model message to a string; it can't remove context the model never saw.
**Decision rule:** Every key produced by the input mapping must appear as a variable in the prompt template — orphaned keys are silently ignored.
</details>

### Q14 [difficulty: medium] [objective: Identify the elements needed to package a RAG application (flavor, signature, input example, dependencies)]
Before a RAG chain goes to production, the platform team requires that (1) the serving endpoint rejects malformed request payloads and (2) the serving container reproduces the exact Python environment used in development. **Choose TWO logging-time actions that satisfy these requirements.**

A. Log the model with an `input_example` so a model signature is inferred and enforced at serving time
B. Pin the chain's dependencies via `pip_requirements` (or ensure they are captured) when logging the model
C. Tag the registered model version with `env=prod` in Unity Catalog
D. Increase the endpoint's workload size to absorb malformed requests
E. Add a README artifact documenting the expected request schema

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** The signature (inferred from the input example or supplied explicitly) is what serving uses to validate request schemas; logged pip requirements are what the serving container installs to reproduce the environment. Two requirements, two logging-time levers.
**Distractors:** C — tags are metadata; they enforce nothing. D — capacity doesn't validate payloads. E — documentation isn't enforcement.
**Decision rule:** Schema enforcement ⇐ signature/input_example; environment reproducibility ⇐ logged dependencies. Both are set at `log_model()` time.
</details>

### Q15 [difficulty: easy] [objective: Identify the elements needed to package a RAG application (flavor, signature, input example, dependencies)]
What is the role of the `input_example` when logging a RAG chain with MLflow?

A. It is used to fine-tune the chain's LLM on a representative request
B. It lets MLflow infer and store the model signature, validates that the logged model can score a real payload, and serves as a sample request for consumers
C. It replaces the need to declare dependencies, since MLflow infers packages from the example
D. It sets the default response returned when the endpoint receives an invalid request

<details><summary>Answer</summary>

**Correct:** B
**Why:** The input example drives signature inference, is executed against the model at logging time as a smoke test, and is displayed as a sample payload — the packaging triad the exam expects.
**Distractors:** A — nothing is trained. C — dependency capture is separate (`pip_requirements`/inference). D — invalid requests are rejected via the signature, not defaulted.
**Decision rule:** `input_example` ⇒ signature inference + logging-time validation + documentation; it never affects training or dependencies.
</details>

### Q16 [difficulty: medium] [objective: Identify the elements needed to package a RAG application (flavor, signature, input example, dependencies)]
A team's agent object holds an authenticated SDK client and fails to log with a serialization error when passed as `python_model=AgentInstance()`. Databricks documentation recommends a different pattern for agents. Which one, and why?

A. Models-from-code: pass the path to the agent's source file (`python_model="agent.py"`), so the model is re-instantiated from reviewable code at load time instead of being pickled
B. Wrap the agent in `cloudpickle.dumps()` manually before logging
C. Log the agent with the `sklearn` flavor, which skips serialization
D. Remove the SDK client from the agent and re-create it in every consumer application

<details><summary>Answer</summary>

**Correct:** A
**Why:** Models-from-code is the documented agent pattern (`mlflow.pyfunc.log_model(python_model="agent.py", ...)`): the artifact is source code, not a pickled object graph, so unserializable state (clients, connections) is constructed fresh at load time and the logged artifact is code-reviewable.
**Distractors:** B — same serialization problem, done by hand. C — flavor mismatch; sklearn has nothing to do with agents. D — pushes the chain's internals onto every consumer, breaking the packaged-unit model.
**Decision rule:** Agents/chains with live clients ⇒ models-from-code (file path), not pickled instances.
</details>

### Q17 [difficulty: medium] [objective: Identify the elements needed to package a RAG application (flavor, signature, input example, dependencies)]
A chain runs in the development notebook (where `%pip install databricks-langchain` was executed) but the serving endpoint fails at startup with `ModuleNotFoundError: databricks_langchain`. What is the correct fix?

A. Run `%pip install databricks-langchain` in a notebook attached to the serving endpoint
B. Re-log the model declaring the package in `pip_requirements`/`extra_pip_requirements` so the serving container installs it, then redeploy
C. Install the package on the cluster that hosts the endpoint via cluster libraries
D. Add `import databricks_langchain` to the top of the scoring script so MLflow detects it at serving time

<details><summary>Answer</summary>

**Correct:** B
**Why:** The serving container builds its environment from the dependencies logged with the model. A notebook `%pip` install never travels with the artifact — dependencies are a packaging element declared at log time.
**Distractors:** A — you can't attach notebooks to serving endpoints; serving is not a cluster you shell into. C — serverless Model Serving has no user-managed cluster libraries. D — imports at serving time can't install anything; detection happens at logging, and it clearly missed or was overridden.
**Decision rule:** Serving environment = what was logged with the model. Dependency errors in serving are fixed at `log_model()` time, not on the endpoint.
</details>

### Q18 [difficulty: easy] [objective: Register a model to Unity Catalog using MLflow]
A notebook currently registers models to the legacy workspace registry. **Choose TWO changes required to register the chain to Unity Catalog instead.**

A. Call `mlflow.set_registry_uri("databricks-uc")` before registering
B. Use a three-level name, e.g. `registered_model_name="prod.genai.support_chain"`
C. Create a "Production" stage in the target catalog before registering
D. Enable Change Data Feed on the model's schema
E. Ask an admin to enable model version stages on the metastore

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** Registering to UC requires pointing the MLflow client at the UC registry (`databricks-uc`) and using `<catalog>.<schema>.<model>` three-level naming.
**Distractors:** C/E — UC has no stages; aliases replaced them, and there's nothing to enable. D — CDF is a Delta table property for Vector Search sync, irrelevant to model registration.
**Decision rule:** UC registration = registry URI `databricks-uc` + three-level name. Stages don't exist in UC.
</details>

### Q19 [difficulty: medium] [objective: Register a model to Unity Catalog using MLflow]
A serving endpoint is configured to load `models:/prod.genai.support_agent@champion`, currently resolving to version 6. Version 7 has passed evaluation. How does the team ship version 7 **without changing endpoint configuration or application code**?

A. `client.set_registered_model_alias("prod.genai.support_agent", "champion", 7)`
B. Delete version 6 so the URI falls through to the next available version
C. Rename version 7 to "champion" in the UC model page
D. Re-register version 7 under a new model name and update DNS

<details><summary>Answer</summary>

**Correct:** A
**Why:** Aliases are mutable named pointers to immutable versions. Repointing `champion` from 6 to 7 changes what the `models:/name@alias` URI resolves to; consumers loading by alias pick up the new version with zero config change — and rollback is repointing back to 6.
**Distractors:** B — deleting versions destroys rollback and the URI doesn't "fall through". C — versions have numbers, not names; there is no rename-to-alias. D — a new model name is a *bigger* config change, the opposite of the requirement.
**Decision rule:** Promotion/rollback without redeploy ⇒ repoint the alias; never delete or rename versions.
</details>

### Q20 [difficulty: medium] [objective: Register a model to Unity Catalog using MLflow]
A data scientist's `mlflow.register_model(model_uri, "prod.genai.rag_chain")` call fails with `PERMISSION_DENIED`. Which privilege set does the data scientist need?

A. `USE CATALOG` on `prod`, `USE SCHEMA` on `genai`, and `CREATE MODEL` on the schema
B. `EXECUTE` on the model and `CAN QUERY` on the serving endpoint
C. Metastore admin, since registration writes registry metadata
D. `ALL PRIVILEGES` on the `prod` catalog

<details><summary>Answer</summary>

**Correct:** A
**Why:** Registering a model (creating it and new versions) requires the standard UC write path: USE on catalog and schema plus `CREATE MODEL` on the schema.
**Distractors:** B — `EXECUTE` is the *consumption* privilege for loading models; endpoints aren't involved in registration. C — massively over-privileged; registration is a schema-level right. D — works but violates least privilege — the exam wants the minimal correct set.
**Decision rule:** Register ⇒ USE CATALOG + USE SCHEMA + CREATE MODEL; load/serve ⇒ EXECUTE (+ USE on both levels).
</details>

### Q21 [difficulty: medium] [objective: Register a model to Unity Catalog using MLflow]
A team migrating from the workspace registry asks where `transition_model_version_stage("Staging" → "Production")` went in Unity Catalog. What is the correct replacement workflow?

A. UC preserves stages but renames them to "dev/test/prod" per catalog
B. Stages no longer exist: create aliases (e.g., `@staging`, `@champion`) with `set_registered_model_alias()`, and have each environment load `models:/<catalog>.<schema>.<model>@<alias>`
C. Copy the model file into a different catalog for each environment using `dbutils.fs.cp`
D. Use Git branches to represent stages and redeploy the endpoint from the matching branch

<details><summary>Answer</summary>

**Correct:** B
**Why:** UC-registered models have no stages. The lifecycle primitive is immutable numbered versions plus mutable aliases; promotion is an alias repoint, and environment isolation comes from catalogs/schemas plus aliases.
**Distractors:** A — no renamed stages exist; this invents a feature. C — models aren't files to `cp`, and copying breaks lineage/versioning. D — Git versions code, not registered model artifacts; no runtime indirection.
**Decision rule:** Workspace-registry stages map to UC aliases — promotion = `set_registered_model_alias`, consumption = `models:/name@alias`.
</details>

### Q22 [difficulty: medium] [objective: Create and query a Vector Search index]
A team wants a Delta Sync index on a standard endpoint where **Databricks computes and refreshes the embeddings automatically**. Which configuration is required?

A. A source Delta table with Change Data Feed enabled, a primary key column, the text column to embed, and the name of an embedding model serving endpoint
B. A source Delta table containing a precomputed `array<float>` embeddings column and a primary key
C. A Unity Catalog volume of JSON files and a GPU cluster for index building
D. Only the source table name — embeddings default to `databricks-gte-large-en` with no further configuration

<details><summary>Answer</summary>

**Correct:** A
**Why:** Managed-embeddings Delta Sync = you point at a CDF-enabled source Delta table, identify the primary key and text column, and name the embedding endpoint; Databricks computes embeddings and keeps the index in sync.
**Distractors:** B — a precomputed vector column is the *self-managed* embeddings option. C — indexes build from Delta tables via the service, not volumes plus your GPU cluster. D — the embedding endpoint must be specified; and CDF on the source is a hard requirement on standard endpoints.
**Decision rule:** Managed embeddings ⇒ supply text column + embedding endpoint; self-managed ⇒ supply the vector column. CDF on the source table is required for standard-endpoint Delta Sync.
</details>

### Q23 [difficulty: medium] [objective: Create and query a Vector Search index]
Creating a Delta Sync index on a **standard** endpoint fails during setup against table `prod.kb.chunks`. The table exists, the user has the required privileges, and the endpoint is healthy. What is the most likely missing prerequisite?

A. The table must be converted to a Unity Catalog volume first
B. `delta.enableChangeDataFeed = true` has not been set on the source table, which standard-endpoint Delta Sync requires to track row changes
C. The table lacks a column named `_id`, which every source table must contain
D. The embedding column exceeds the 100KB row limit

<details><summary>Answer</summary>

**Correct:** B
**Why:** Delta Sync on standard endpoints requires Change Data Feed on the source Delta table — it's how incremental row changes propagate to the index. Fix: `ALTER TABLE prod.kb.chunks SET TBLPROPERTIES (delta.enableChangeDataFeed = true)`.
**Distractors:** A — indexes source from Delta tables, not volumes. C — `_id` is a *reserved* name you must NOT use; you designate your own primary key. D — a limit violation would surface per-row at sync, not block setup, and nothing suggests oversized rows.
**Decision rule:** Standard-endpoint Delta Sync prerequisite trio: UC table + privileges + CDF enabled. Sync/creation failures ⇒ check CDF first.
</details>

### Q24 [difficulty: medium] [objective: Create and query a Vector Search index]
Embeddings for a recommendation feature are produced by an external Spark pipeline and there is **no Delta source table**; the team wants to upsert and delete vectors directly through an API and accepts managing updates itself. Which index type fits?

A. Delta Sync index with managed embeddings
B. Delta Sync index with self-managed embeddings
C. Direct Vector Access index
D. Full-text search index on a storage-optimized endpoint

<details><summary>Answer</summary>

**Correct:** C
**Why:** Direct Vector Access is the index type for reading/writing vectors and metadata directly via the API with no source table and no automatic sync — the team owns update management, which they accepted.
**Distractors:** A/B — both Delta Sync variants require a source Delta table to sync from. D — full-text is BM25 keyword search with *no embeddings*; the opposite of a vector upsert API.
**Decision rule:** No Delta table + API-managed writes ⇒ Direct Vector Access; source-of-truth Delta table ⇒ Delta Sync (managed or self-managed embeddings).
</details>

### Q25 [difficulty: medium] [objective: Create and query a Vector Search index]
A support search over a standard-endpoint index performs well on natural-language queries but fails to surface documents for exact part numbers like `"XR-2200-B"`. The team wants the smallest query-side change this sprint. Which modification helps most?

A. Increase `num_results` from 10 to 10,000 so exact matches appear somewhere in the list
B. Add `reranker={"model": "databricks_reranker", ...}` to reorder results
C. Set `query_type="HYBRID"` on `similarity_search()` so BM25 keyword matching is fused with vector similarity via reciprocal rank fusion
D. Re-embed the corpus with a larger-dimension embedding model

<details><summary>Answer</summary>

**Correct:** C
**Why:** Exact alphanumeric tokens are a lexical-matching problem; embeddings tokenize part numbers poorly. Hybrid search is a one-parameter change that adds BM25 keyword scoring fused with ANN results — the documented fix for SKUs/error codes/names.
**Distractors:** A — if the vector similarity never ranks the document, inflating the candidate list doesn't retrieve it (and hybrid caps at 200 anyway). B — a reranker only reorders what was already retrieved; it cannot rescue a document ANN never returned. D — bigger dimensions don't fix lexical mismatch, and re-embedding is far beyond "smallest change this sprint".
**Decision rule:** Misses on exact tokens ⇒ hybrid (BM25); poor ordering of *retrieved* results ⇒ reranker; both only if latency budget allows.
</details>

### Q26 [difficulty: easy] [objective: Create and query a Vector Search index]
Which statement about Delta Sync indexes with **self-managed** embeddings is correct?

A. You precompute embeddings into an `array<float>` column of the source Delta table; syncing remains automatic, and the index cannot later be converted to Databricks-managed embeddings
B. Databricks computes the embeddings, but you must trigger every sync manually
C. Self-managed embeddings are only available on storage-optimized endpoints
D. Self-managed means you must also push vector updates through the Direct Access API

<details><summary>Answer</summary>

**Correct:** A
**Why:** Self-managed = you own embedding computation (precomputed `array<float>` column); the Delta Sync machinery still propagates changes automatically. The managed/self-managed choice is permanent — no later conversion to managed.
**Distractors:** B — inverts the split: who computes embeddings is independent of sync mode. C — both endpoint types support it. D — that describes Direct Vector Access, a different index type.
**Decision rule:** "Managed vs self-managed" answers *who computes embeddings*; "Delta Sync vs Direct Access" answers *how updates flow*. Don't conflate the axes.
</details>

### Q27 [difficulty: easy] [objective: Serve applications using Foundation Model APIs]
Which statement correctly matches Foundation Model API serving modes to their characteristics?

A. Pay-per-token: preconfigured shared endpoints, token-based billing, fastest way to start; provisioned throughput: dedicated capacity with performance guarantees, supports fine-tuned models, recommended for production; external models: third-party-hosted LLMs governed centrally through Databricks
B. Pay-per-token: dedicated capacity for production; provisioned throughput: shared trial endpoints; external models: only open-source models
C. Pay-per-token and provisioned throughput both require you to upload model weights; external models are Databricks-hosted
D. External models offer performance guarantees; provisioned throughput is billed per token; pay-per-token requires reserving GPU capacity

<details><summary>Answer</summary>

**Correct:** A
**Why:** These are the three documented modes: pay-per-token (preconfigured, shared, per-token billing, easiest start), provisioned throughput (recommended for production workloads needing throughput/performance guarantees, fine-tuned models, security requirements), external models (e.g., OpenAI/Anthropic endpoints proxied and governed via Databricks).
**Distractors:** B/C/D — each shuffles the same properties onto the wrong modes.
**Decision rule:** Start fast ⇒ pay-per-token; production guarantees or fine-tuned/custom weights ⇒ provisioned throughput; third-party-hosted ⇒ external models.
</details>

### Q28 [difficulty: medium] [objective: Serve applications using Foundation Model APIs]
A team fine-tuned a Llama-family model on proprietary support transcripts. They must serve it with predictable latency under a contractual SLA and steady high traffic. Which serving option is correct?

A. The pay-per-token endpoint for the corresponding base Llama model
B. A provisioned throughput Foundation Model API endpoint serving the fine-tuned model
C. An external model endpoint pointing at a third-party API
D. AI Playground, which auto-scales to production traffic

<details><summary>Answer</summary>

**Correct:** B
**Why:** Two buried constraints, each independently decisive: fine-tuned weights (pay-per-token serves only the preconfigured Databricks-hosted models, not your fine-tune) and performance guarantees under SLA (the documented reason to choose provisioned throughput, which supports fine-tuned variants of supported architecture families).
**Distractors:** A — serves the *base* model, discarding the fine-tune, with no performance guarantee. C — external endpoints proxy third-party hosts; the fine-tuned model lives in-house. D — Playground is an exploration UI, not a production serving tier.
**Decision rule:** Fine-tuned/custom weights OR contractual performance ⇒ provisioned throughput. Either constraint alone eliminates pay-per-token.
</details>

### Q29 [difficulty: medium] [objective: Serve applications using Foundation Model APIs]
During a two-day internal hackathon, a team wants to prototype a document assistant against a hosted Claude model with **zero infrastructure setup and no capacity commitment**, straight from workspace credentials. What should they use?

A. A provisioned throughput endpoint sized for the expected demo traffic
B. The preconfigured pay-per-token endpoint (e.g., `databricks-claude-sonnet`) available in the workspace
C. An external model endpoint wrapping their personal Anthropic API account
D. Downloading model weights to a GPU cluster for local inference

<details><summary>Answer</summary>

**Correct:** B
**Why:** Pay-per-token endpoints are preconfigured in the workspace: no endpoint creation, no capacity sizing, billed per token — the documented "easiest way to start" and exactly right for a short prototype.
**Distractors:** A — capacity commitment and setup for a hackathon violates both constraints. C — introduces external accounts, key management, and endpoint creation — not zero-setup. D — hosted frontier models don't ship weights, and this is maximal infrastructure.
**Decision rule:** Prototype/experiment ⇒ pay-per-token; commit to provisioned throughput only when production traffic and guarantees demand it.
</details>

### Q30 [difficulty: medium] [objective: Serve applications using Foundation Model APIs]
An enterprise already licenses OpenAI models and wants workspace users to call them **through Databricks** so requests get central credential management, rate limiting, and payload logging — without every team handling the provider key. What is the recommended setup?

A. Each application reads the shared OpenAI key from a config file and calls the OpenAI SDK directly
B. Create an external model serving endpoint configured for the provider, with the API key referenced from a Databricks secret scope, and attach AI Gateway features (rate limits, inference tables) to that endpoint
C. Wrap the OpenAI SDK in a custom pyfunc model with the key hardcoded in the scoring script
D. Provision throughput for the OpenAI model on Databricks-managed GPUs

<details><summary>Answer</summary>

**Correct:** B
**Why:** That is what external model endpoints are for: a Databricks-governed endpoint proxies the third-party provider, the provider key lives once in Databricks Secrets referenced by endpoint config, and AI Gateway adds rate limiting, usage tracking, and inference-table logging centrally.
**Distractors:** A — key sprawl and zero central governance; the situation they're escaping. C — hardcoded credentials in an artifact, plus you now maintain a proxy the platform provides natively. D — you cannot host OpenAI's proprietary weights; provisioned throughput is for Databricks-hosted/fine-tuned models.
**Decision rule:** Third-party provider + central governance ⇒ external model endpoint + secret-referenced key + AI Gateway.
</details>

### Q31 [difficulty: hard] [objective: Configure Mosaic AI Vector Search based on embeddings count, update frequency, latency, and cost]
A media archive needs semantic search over **600M chunks embedded at 768 dimensions**. The corpus refreshes weekly, and consumers are editorial tools where sub-second responses are unnecessary. Which endpoint architecture is viable?

A. One standard endpoint — its capacity comfortably covers 600M vectors at 768 dimensions
B. Two standard endpoints with the corpus split in half and application-side result merging
C. One storage-optimized endpoint with a triggered weekly sync
D. One standard endpoint after switching to a 384-dimension embedding model to fit under the limit

<details><summary>Answer</summary>

**Correct:** C
**Why:** The decisive constraint is scale: standard endpoints cap around ~320M vectors at 768d; 600M exceeds it. Storage-optimized endpoints scale to ~1B vectors at 768d, and the workload's weekly refresh (triggered sync) and relaxed latency (+~250 ms) match storage-optimized's exact trade-offs.
**Distractors:** A — 600M > ~320M; doesn't fit. B — hand-sharding with client-side merge is unmanaged complexity the platform solves with one storage-optimized endpoint. D — dimension shrinks bytes per vector, not the *count*; capacity at a given dimension is the constraint being violated, and halving dimensions to ~squeeze in sacrifices quality while the fit is designed-for on storage-optimized.
**Decision rule:** >~320M vectors @768d ⇒ storage-optimized. Dimension changes vector *size*, not vector *count*.
</details>

### Q32 [difficulty: hard] [objective: Configure Mosaic AI Vector Search based on embeddings count, update frequency, latency, and cost]
A trading-desk assistant retrieves from an index of **40M vectors (768d)**. New research notes must be searchable **within seconds of publication**, and retrieval P95 must stay under 150 ms. Cost is secondary. Which configuration is correct?

A. Storage-optimized endpoint with frequent triggered syncs, since it is cheaper per vector
B. Standard endpoint with a Delta Sync index in continuous mode
C. Storage-optimized endpoint with additional VSUs purchased to offset its query latency
D. Standard endpoint with triggered sync scheduled hourly

<details><summary>Answer</summary>

**Correct:** B
**Why:** Two constraints both eliminate storage-optimized: freshness in seconds requires **continuous sync**, which only standard endpoints support (storage-optimized is triggered-only), and the 150 ms P95 cannot absorb storage-optimized's ~+250 ms added latency. 40M vectors is well inside standard's ~320M capacity, and cost is explicitly secondary.
**Distractors:** A — cheaper, but triggered-only sync can't deliver seconds-level freshness and latency blows the SLA. C — VSUs buy capacity, not lower query latency; the +250 ms is architectural. D — hourly triggered sync fails the "within seconds" requirement even on the right endpoint type.
**Decision rule:** "Fresh within seconds" ⇒ continuous sync ⇒ standard endpoint. Latency SLAs under ~250 ms headroom also force standard.
</details>

### Q33 [difficulty: medium] [objective: Configure Mosaic AI Vector Search based on embeddings count, update frequency, latency, and cost]
A knowledge base holds **130M vectors at 768 dimensions**, refreshed by a nightly pipeline. Finance has mandated minimizing Vector Search spend; users tolerate ~1-second retrieval. Which option best meets the mandate?

A. Standard endpoint with continuous sync for operational simplicity
B. Storage-optimized endpoint with a triggered sync step appended to the nightly pipeline
C. Standard endpoint with triggered sync to avoid continuous-sync compute
D. Direct Vector Access index to eliminate sync costs entirely

<details><summary>Answer</summary>

**Correct:** B
**Why:** The decisive constraint is cost at scale. One VSU covers ~64M vectors on storage-optimized vs ~2M on standard (768d): 130M vectors ≈ 3 VSUs storage-optimized vs ~65 VSUs standard — a massive cost gap. Nightly refresh fits triggered-only sync, and the ~+250 ms penalty is invisible inside a 1-second tolerance.
**Distractors:** A — the most expensive combination; continuous sync keeps compute up for freshness nobody asked for. C — cheaper than A but still ~65 VSUs of standard capacity; ignores the 32× density lever. D — Direct Access changes who manages updates, not the capacity economics, and adds engineering burden for no savings.
**Decision rule:** Large index + relaxed latency + batch refresh ⇒ storage-optimized (64M vs 2M vectors/VSU is the cost driver).
</details>

### Q34 [difficulty: hard] [objective: Configure Mosaic AI Vector Search based on embeddings count, update frequency, latency, and cost]
A product-search API on a standard endpoint has strict query latency targets it barely meets today. Relevance must improve, but **any added per-query latency is unacceptable**. **Choose TWO levers that improve retrieval quality without adding query-time latency.**

A. Invest in fine-tuning (or upgrading to) a better embedding model, re-embedding the corpus offline
B. Apply metadata filters (e.g., category, region) to shrink the searched candidate space
C. Enable `query_type="HYBRID"` to fuse BM25 with vector results
D. Add the built-in `databricks_reranker` to reorder the top results
E. Migrate the index to a storage-optimized endpoint

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** A better embedding model is paid for entirely offline (training + re-embedding) and costs nothing at query time — the official-sample-Q6 lever. Metadata filtering is described in the docs as the biggest retrieval-quality lever and *reduces* the search space (it can improve latency, never worsen it materially).
**Distractors:** C — hybrid adds BM25 scoring + fusion work per query: latency. D — the reranker adds ~250 ms–1 s per query by design. E — storage-optimized *adds* ~250 ms latency; it's a scale/cost lever, not a quality one.
**Decision rule:** Map each quality lever to where its cost lands: embeddings/filters → offline or negative cost; hybrid/reranker → per-query latency; storage-optimized → latency for scale. Spend only where the scenario allows.
</details>

### Q35 [difficulty: medium] [objective: Configure Mosaic AI Vector Search based on embeddings count, update frequency, latency, and cost]
A RAG support agent (where LLM generation dominates end-to-end latency) retrieves the right documents but often ranks the best passage 8th–10th, so it falls outside the 4 chunks passed to the model. The team wants a managed, low-effort fix and can afford a modest retrieval-latency increase. What should they do?

A. Enable the built-in reranker: `reranker={"model": "databricks_reranker", "parameters": {...}}` on `similarity_search()`
B. Pass all 50 retrieved chunks to the LLM so the best passage is always included
C. Fine-tune the embedding model to fix ranking at the source
D. Migrate to a storage-optimized endpoint for better ranking quality

<details><summary>Answer</summary>

**Correct:** A
**Why:** The failure is *ordering of already-retrieved* results — precisely what a reranker fixes (~15% quality lift, overfetches ~50 docs and reorders in under ~1 s). In a RAG agent the LLM dominates latency, so the added ~250 ms+ is acceptable — the documented sweet spot for `databricks_reranker`.
**Distractors:** B — 50 chunks bloat tokens, cost, and can *hurt* answer quality (lost-in-the-middle); it treats a ranking problem with context stuffing. C — a heavyweight project when a one-parameter managed fix exists; wrong effort profile. D — endpoint type affects capacity/latency/cost, not ranking quality.
**Decision rule:** Right docs, wrong order + latency headroom ⇒ reranker. (Docs never retrieved at all ⇒ hybrid/filters instead.)
</details>

### Q36 [difficulty: medium] [objective: Mosaic AI Vector Search concepts]
An e-commerce search bar has a **hard 100 ms retrieval budget** and the team wants cross-encoder reranking to sharpen the top results. What does Databricks guidance recommend?

A. Use `databricks_reranker`, which is optimized for interactive search bars
B. Deploy a lightweight cross-encoder (e.g., a TinyBERT-class model) on a custom Model Serving endpoint and rerank client-side, since the built-in reranker's added latency (~250 ms+) does not fit sub-100 ms budgets
C. Enable hybrid search, which includes reranking automatically
D. Increase VSUs on the endpoint until the built-in reranker fits the budget

<details><summary>Answer</summary>

**Correct:** B
**Why:** The docs draw exactly this line: `databricks_reranker` suits RAG agents at low-to-moderate QPS where LLM latency dominates; for <100 ms search-bar use cases, deploy your own lightweight cross-encoder on custom Model Serving.
**Distractors:** A — its ~250 ms–1 s reranking pass alone exceeds the entire budget. C — hybrid is BM25 fusion, not reranking, and adds its own query-time work. D — VSUs scale capacity; they don't shrink the reranker's inference time.
**Decision rule:** Reranking under ~100 ms ⇒ self-served lightweight cross-encoder; reranking in LLM-dominated RAG flows ⇒ built-in `databricks_reranker`.
</details>

### Q37 [difficulty: medium] [objective: Mosaic AI Vector Search concepts]
**Choose TWO true statements** about standard versus storage-optimized Vector Search endpoints.

A. Storage-optimized endpoints support triggered sync only; continuous sync requires a standard endpoint
B. One vector search unit covers up to ~64M vectors (768d) on storage-optimized endpoints versus ~2M on standard — roughly 32× the density
C. Storage-optimized endpoints deliver lower query latency than standard endpoints
D. Standard endpoints scale to ~1B vectors at 768 dimensions
E. Hybrid search is available only on standard endpoints

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** These are the two headline documented facts: sync-mode restriction (triggered-only on storage-optimized) and VSU density (64M vs 2M vectors per VSU at 768d), which drives the cost advantage.
**Distractors:** C — inverted: storage-optimized adds ~250 ms query latency. D — inverted: ~1B is storage-optimized; standard is ~320M @768d. E — hybrid (`query_type="HYBRID"`) works on both endpoint types.
**Decision rule:** Storage-optimized = more scale + cheaper per vector + faster indexing, paid for with +latency and triggered-only freshness.
</details>

### Q38 [difficulty: medium] [objective: Configure Mosaic AI Vector Search based on embeddings count, update frequency, latency, and cost]
After migrating an index from a standard to a storage-optimized endpoint, this query starts throwing filter errors:

```python
index.similarity_search(
    query_text=q, columns=["chunk", "price"],
    filters={"price <": 200, "category": ["tools", "hardware"]},
    num_results=10)
```

What must change?

A. Storage-optimized endpoints use SQL-like string filters — e.g., `filters='price < 200 AND category IN ("tools", "hardware")'`
B. Filters are unsupported on storage-optimized endpoints and must move client-side
C. `num_results` must be raised to at least 200 on storage-optimized endpoints
D. The `columns` list may not include filterable columns on storage-optimized endpoints

<details><summary>Answer</summary>

**Correct:** A
**Why:** Filter syntax differs by endpoint type: standard uses the dict form (`{"price <": 200}`), storage-optimized takes a SQL-like string (`'price < 200'`, `IN (...)`, `LIKE` with `%`). The migration invalidated the dict syntax.
**Distractors:** B — filtering is fully supported; only the syntax changes. C — `num_results` limits are unrelated to filter errors. D — no such restriction on returned columns.
**Decision rule:** Dict filters ⇒ standard; SQL-string filters ⇒ storage-optimized. Migrations must rewrite filters.
</details>

### Q39 [difficulty: hard] [objective: Configure Mosaic AI Vector Search based on embeddings count, update frequency, latency, and cost]
A 200M-vector index (1536-dim embeddings) is **fully re-embedded every weekend** after a corpus-wide reprocessing job. On the current standard endpoint the index rebuild overruns the weekend window into Monday traffic. All consumers are overnight batch pipelines with no interactive users. What is the best change?

A. Move to a storage-optimized endpoint: indexing is 10–20× faster, the added ~250 ms query latency is irrelevant to batch consumers, and triggered sync matches the weekly rebuild
B. Stay on standard and enable continuous sync so the rebuild streams in gradually
C. Stay on standard and split the rebuild across three standard endpoints
D. Reduce embedding dimensions to 384 to shorten the rebuild

<details><summary>Answer</summary>

**Correct:** A
**Why:** The decisive constraint is *index build time*, and 10–20× faster indexing is storage-optimized's signature strength. Every storage-optimized trade-off is free here: latency doesn't matter to batch consumers, weekly rebuilds are triggered sync's natural shape, and 1536 is divisible by 16 (the storage-optimized dimension requirement). Capacity also fits comfortably.
**Distractors:** B — continuous sync propagates incremental changes; a full corpus re-embed is still a bulk rebuild, and continuous mode adds standing cost. C — sharding triples endpoints and management to attack a problem the other endpoint type solves natively. D — cuts quality corpus-wide to speed a rebuild; treats the symptom and degrades retrieval permanently.
**Decision rule:** Indexing/rebuild throughput as the bottleneck (with latency tolerance) ⇒ storage-optimized. Check the dimension-divisible-by-16 rule when migrating.
</details>

### Q40 [difficulty: medium] [objective: Perform batch inference with ai_query()]
A team must classify sentiment for 10M support tickets stored in a Delta table, finishing overnight, with minimal code and no infrastructure to manage. Which approach does Databricks recommend?

A. A Python loop over the table calling the serving endpoint's REST API row by row with `requests`
B. A single SQL statement applying `ai_query()` with a Databricks-hosted (`databricks-`-prefixed) foundation model endpoint across the whole table
C. Create a provisioned throughput endpoint and stream micro-batches of 1,000 rows to it from a custom driver script
D. Export the tickets to CSV and process them through an external batch API

<details><summary>Answer</summary>

**Correct:** B
**Why:** The documented batch pattern: submit the full dataset in one `ai_query()` (or task-specific AI Function) statement; the platform handles parallelization, retries, and scaling, and Databricks-hosted `databricks-`-prefixed endpoints are recommended for batch as fully managed capacity.
**Distractors:** A — serial REST calls are orders of magnitude too slow and hand-roll retry logic. C — docs explicitly steer batch away from self-provisioned endpoints and note manual mini-batching *reduces* throughput. D — exports data out of governance and adds a pipeline for capability that exists in SQL.
**Decision rule:** Batch LLM over a table ⇒ one `ai_query()`/AI Functions statement on a Databricks-hosted endpoint; never row loops or manual micro-batching.
</details>

### Q41 [difficulty: medium] [objective: Perform batch inference with ai_query()]
An overnight `ai_query()` job over 8M rows died at row ~6M when one malformed input made the model call fail, rolling back hours of work. Throughput was also mediocre because the job ran as 800 sequential 10K-row queries. **Choose TWO corrections aligned with documented best practice.**

A. Set `failOnError => false` so failed rows return a struct with `response` and `errorMessage` instead of failing the statement
B. Combine the 800 small queries into a single `ai_query()` statement over the full dataset so AI Functions manage parallelization and retries
C. Wrap each row's call in a Python `try/except` UDF around the REST API
D. Re-run the entire job on any failure until it completes cleanly
E. Reduce batch size further, to 1,000 rows per query, to isolate failures

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** `failOnError => false` is the documented batch resilience switch — bad rows yield an error struct you can filter afterward, and the statement completes. Submitting the full dataset in one query is the documented throughput pattern; the platform parallelizes and retries internally.
**Distractors:** C — reimplements `failOnError` by hand outside SQL, abandoning the managed path. D — retry-the-world wastes compute and still fails on the same row. E — doubles down on the anti-pattern that reduced throughput.
**Decision rule:** Batch `ai_query()` hygiene = one statement over the full dataset + `failOnError => false`.
</details>

### Q42 [difficulty: medium] [objective: Perform batch inference with ai_query()]
Each `ai_query()` output row must be JSON conforming to a fixed schema (`{"category": ..., "urgency": ..., "summary": ...}`) so a downstream `MERGE` can parse it reliably. Prompt instructions like "respond only in JSON" still yield occasional malformed rows. What is the robust fix?

A. Lower the temperature to 0 so the model always emits valid JSON
B. Use the `responseFormat` argument with a JSON schema (`type: json_schema`) so the endpoint enforces schema-compliant structured output
C. Add three few-shot JSON examples to the prompt
D. Post-process with a regex that extracts the JSON-looking substring from each response

<details><summary>Answer</summary>

**Correct:** B
**Why:** `responseFormat` (`"json_schema"`) is `ai_query()`'s structured-output contract: generation is constrained to the supplied schema instead of hoping the model complies. That, combined with `returnType` for typed parsing, is the reliable pipeline pattern.
**Distractors:** A — determinism ≠ validity; a temperature-0 model can deterministically produce bad JSON. C — few-shots raise compliance probabilistically; "occasional malformed rows" persists. D — regex repair is fragile scaffolding around a problem the API solves natively.
**Decision rule:** Schema-guaranteed output from `ai_query()` ⇒ `responseFormat` with `json_schema`, not prompt persuasion or post-hoc parsing.
</details>

### Q43 [difficulty: easy] [objective: Perform batch inference with ai_query()]
A service principal will run scheduled `ai_query()` batch jobs against a foundation model serving endpoint. Which permission does the service principal need on the endpoint?

A. CAN MANAGE
B. CAN VIEW
C. CAN QUERY
D. EXECUTE on the underlying registered model

<details><summary>Answer</summary>

**Correct:** C
**Why:** `ai_query()` documentation states the caller needs CAN QUERY permission on the target serving endpoint — the invocation privilege.
**Distractors:** A — management rights (config changes) far exceed need. B — viewing metadata doesn't allow querying. D — model-level EXECUTE governs loading the model artifact, not calling an endpoint that serves it.
**Decision rule:** Calling any serving endpoint (including via `ai_query()`) ⇒ CAN QUERY, least privilege.
</details>

### Q44 [difficulty: medium] [objective: Select a persistent datastore for memory and structured state]
A LangGraph customer-service agent on Model Serving must resume multi-turn conversations exactly where they left off — across replica restarts and autoscaling events — with millisecond reads/writes keyed by conversation thread. Which datastore pattern does Databricks recommend?

A. Append each turn to a Delta table and reconstruct state with a Spark job per request
B. LangGraph's built-in checkpointing backed by Lakebase (managed Postgres), keyed by thread ID
C. Read conversation history back from the endpoint's inference tables
D. A Python dict in the serving container, with session affinity pinning users to replicas

<details><summary>Answer</summary>

**Correct:** B
**Why:** Durable, low-latency, per-thread transactional state is an OLTP problem: the documented pattern is LangGraph checkpointing on Lakebase (Databricks' fully managed Postgres) with thread IDs, surviving restarts and scale events.
**Distractors:** A — Delta + Spark per request is analytical machinery misapplied to point reads; latency and concurrency are wrong. C — inference tables populate within ~an hour and exist for logging/monitoring, not as a session store. D — in-memory state is exactly what autoscaling and restarts destroy; the failure mode in the question.
**Decision rule:** Live conversational/session state ⇒ Lakebase (OLTP); Delta ⇒ analytics on history; inference tables ⇒ observability, never state.
</details>

### Q45 [difficulty: medium] [objective: Select a persistent datastore for memory and structured state]
A workspace assistant should remember each user's preferences (preferred report formats, favorite datasets) **across sessions**, with per-user isolation enforced by the platform, Unity Catalog governance, and no database for the team to operate. Which capability fits?

A. Managed agent memory: a UC-governed memory store with user-scoped entries the agent reads and writes via the memory APIs
B. A Lakebase Postgres instance with a hand-built `user_preferences` table and custom access-control code
C. One Delta table of preferences per user, secured by table ACLs
D. Prompt injection of the full chat history from previous sessions

<details><summary>Answer</summary>

**Correct:** A
**Why:** The buried constraints — platform-enforced per-user isolation, UC governance, zero operated infrastructure — describe managed agent memory (Beta): memory stores are UC securables with scope-based user/group isolation and long-term persistence, run by Databricks.
**Distractors:** B — Lakebase works but the team now operates schema + isolation logic; the scenario asked for the managed capability. C — a table per user is unmanageable sprawl and hand-rolled isolation. D — replaying history is context stuffing, not persistent memory, and breaks at context limits.
**Decision rule:** "Cross-session user memory, UC-governed, no infra" ⇒ managed agent memory; "custom state model under your control" ⇒ Lakebase.
</details>

### Q46 [difficulty: easy] [objective: Select a persistent datastore for memory and structured state]
A team stores agent conversation data for two purposes: (1) sub-10 ms reads/writes of active session state during requests, and (2) weekly BI analysis of conversation trends across all users. Which storage pairing is correct?

A. (1) Delta table; (2) Lakebase
B. (1) Lakebase (managed Postgres OLTP); (2) Delta tables queried by SQL/BI tools
C. (1) and (2) both in Lakebase to avoid moving data
D. (1) and (2) both in the endpoint's inference tables

<details><summary>Answer</summary>

**Correct:** B
**Why:** The workloads split cleanly: transactional point reads/writes at request time are OLTP (Lakebase Postgres); large-scale scans and aggregations for BI are the lakehouse's job (Delta).
**Distractors:** A — inverted; Delta point reads can't hit sub-10 ms request-path budgets, and Postgres is the wrong scan engine for BI. C — analytical scans on the OLTP store degrade live traffic. D — inference tables are ~1-hour-delayed observability logs, wrong for both live state and curated trend analysis.
**Decision rule:** Request-path state ⇒ Lakebase; analytics/history ⇒ Delta. Match store to access pattern, not convenience.
</details>

### Q47 [difficulty: hard] [objective: Select a persistent datastore for memory and structured state]
An architect is reviewing a design doc for a stateful agent deployment. **Choose TWO statements that are correct.**

A. Lakebase is a fully managed Postgres OLTP database, appropriate for durable low-latency conversational state
B. Inference tables are Unity Catalog Delta tables populated asynchronously (on the order of an hour), making them unsuitable as a live session-state store
C. Inference tables stream each request synchronously, so agents can read prior turns from them in real time
D. Delta tables are the recommended store for per-request session point-lookups because of their transaction log
E. Managed agent memory requires the team to host and patch its own Postgres instance

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** Lakebase = managed Postgres, the documented self-managed home for conversational state. Inference tables land in UC Delta with ~1-hour population — an audit/monitoring surface, never a request-path dependency.
**Distractors:** C — contradicts the documented asynchronous, delayed population. D — Delta's ACID log serves batch/analytics; it is not an OLTP point-lookup engine. E — "managed" means Databricks runs it; that's the point.
**Decision rule:** State reads during a request must come from an OLTP store (Lakebase) or managed memory — never from logging surfaces (inference tables) or analytical tables.
</details>

### Q48 [difficulty: medium] [objective: Apply CI/CD best practices for GenAI applications]
A CI/CD pipeline evaluates each new prompt version against a curated dataset; on passing, the change must reach production **without redeploying the serving container**, and a bad release must be revertible in seconds. How should promotion be implemented?

A. The pipeline writes the winning prompt into the app's config file and triggers a container rebuild and rolling deploy
B. On evaluation pass, the pipeline repoints the `production` alias of the MLflow Prompt Registry prompt to the new version; the app loads the prompt by alias at request time
C. The pipeline commits the prompt to a `prod` Git branch that the container clones at startup
D. The pipeline stores the prompt in an environment variable on the serving endpoint

<details><summary>Answer</summary>

**Correct:** B
**Why:** Registry versions are immutable and aliases are mutable pointers; a gated pipeline promotes by repointing `production` after the eval gate passes. Apps resolving the alias at runtime pick up the change with no redeploy, and rollback is repointing to the prior version — seconds.
**Distractors:** A — rebuild+redeploy violates the no-redeploy constraint and makes rollback a full release. C — Git gives history but no runtime indirection; startup clones require restarts to change prompts. D — env-var changes force endpoint updates and keep no promotion history.
**Decision rule:** Prompt promotion in CI/CD = eval gate → alias repoint. Any answer requiring rebuild/redeploy/overwrite is wrong.
</details>

### Q49 [difficulty: medium] [objective: Apply CI/CD best practices for GenAI applications]
A RAG app's pull-request checks are flaky and expensive: every PR runs a full LLM-judged evaluation against live endpoints. Reviewers want PR checks that are **fast and deterministic**, while keeping quality evaluation in the lifecycle. What is the right split?

A. On PRs, run component tests — retriever logic, parsers, prompt templating — against fixtures with stubbed/mocked LLM responses; run the full LLM-judged evaluation at a later gate (e.g., nightly or pre-release)
B. Keep full evaluation on every PR but set temperature to 0 to make judges deterministic
C. Delete the evaluation suite and rely on production monitoring to catch regressions
D. Run evaluations only in production against a shadow copy of live traffic

<details><summary>Answer</summary>

**Correct:** A
**Why:** CI/CD component testing means exercising the deterministic parts (retrieval wiring, pre/post-processing, template rendering) in isolation with fixed fixtures and mocked model calls — fast, cheap, repeatable. LLM-judged quality evaluation still runs, but at a stage where cost and nondeterminism are acceptable.
**Distractors:** B — temperature 0 reduces but doesn't remove nondeterminism, and cost/latency on every PR remains. C — abandons pre-deploy gating entirely; monitoring detects, it doesn't prevent. D — shadow evaluation complements but cannot replace pre-merge checks.
**Decision rule:** PR gates = deterministic component tests with mocked LLMs; expensive LLM evaluation = scheduled/pre-release gates. Never conflate the two layers.
</details>

### Q50 [difficulty: medium] [objective: Apply CI/CD best practices for GenAI applications]
A nightly Lakeflow job refreshes the chunked documents Delta table that feeds a Delta Sync index (standard endpoint). The index must reflect the refresh each morning, at minimal cost. How should index updates be handled?

A. Enable continuous sync so changes stream to the index as the ETL writes them
B. Add a final job task that triggers an index sync (via SDK/REST) after the table refresh completes
C. Drop and recreate the index at the end of every nightly run
D. Point the morning queries at the Delta table directly to avoid sync timing issues

<details><summary>Answer</summary>

**Correct:** B
**Why:** For batch-refreshed sources, the CI/CD-friendly pattern is a triggered sync invoked as the last pipeline step: the index updates exactly once per refresh, incrementally, with no standing continuous-sync compute.
**Distractors:** A — continuous sync keeps provisioned compute up all day to deliver freshness only needed once nightly; pure cost waste. C — full recreation discards the incremental machinery, is slow, and risks a window with no queryable index. D — querying the table isn't vector search; it abandons the index rather than updating it.
**Decision rule:** Update cadence drives sync mode: batch pipeline refresh ⇒ triggered sync as a pipeline step; real-time freshness requirement ⇒ continuous.
</details>

### Q51 [difficulty: medium] [objective: Apply CI/CD best practices for GenAI applications]
Version 9 of an agent, deployed with `agents.deploy()`, is misbehaving in production. Version 8 is still registered in Unity Catalog. What is the fastest safe rollback?

A. Delete the serving endpoint and recreate it from version 8
B. Call `agents.deploy()` for version 8 — the endpoint shifts traffic to the restored version with zero downtime once it is ready
C. Patch version 9's logged code in place in the registry
D. Enable scale-to-zero so the bad version stops receiving traffic

<details><summary>Answer</summary>

**Correct:** B
**Why:** `agents.deploy()` supports zero-downtime version rollout: deploying the previous UC model version stands it up alongside and shifts traffic when ready. Immutable versions in UC are what make rollback this cheap.
**Distractors:** A — delete/recreate takes a hard outage and loses endpoint configuration. C — registered versions are immutable; "patching in place" isn't possible and would destroy auditability if it were. D — scale-to-zero stops serving *entirely* when idle; it is a cost feature, not a rollback.
**Decision rule:** Rollback = redeploy the previous immutable version (or repoint the alias it serves) — never mutate, never delete-and-recreate.
</details>

### Q52 [difficulty: hard] [objective: Apply CI/CD best practices for GenAI applications]
A platform team is designing automated promotion of RAG chain releases from staging to production. **Choose TWO practices that make promotion safe.**

A. Gate promotion on `mlflow.genai.evaluate()` results against a curated evaluation dataset meeting defined thresholds
B. Keep every release as an immutable registered model version and promote by repointing an alias, so rollback is an alias repoint
C. Overwrite the production model version in place to avoid version sprawl
D. Promote automatically when unit tests pass, since component tests cover quality
E. Have an engineer paste the new prompt and config into the production endpoint settings after review

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** Two independent safety levers: a quality gate (evaluation against curated data with thresholds, before anything moves) and an immutable-version + alias mechanism (instant, auditable promotion and rollback).
**Distractors:** C — overwriting destroys history and rollback; the always-wrong word is "overwrite". D — unit tests validate wiring, not answer quality; promotion needs the evaluation gate. E — manual console edits are unversioned, unauditable, and bypass the pipeline.
**Decision rule:** Safe promotion = eval gate + immutable versions with alias indirection. Overwrites and manual edits disqualify an option instantly.
</details>

### Q53 [difficulty: medium] [objective: Integrate managed, external, and custom MCP servers]
An agent needs three tools: query a Genie space for sales metrics, retrieve from a Vector Search index, and call an existing UC function — with **the least integration code and maintenance**. What should the team use?

A. The Databricks-managed MCP servers for Genie, Vector Search, and UC functions, connecting via their workspace URLs (e.g., `/api/2.0/mcp/functions/{catalog}/{schema}`)
B. A custom MCP server on Databricks Apps wrapping all three capabilities behind one interface
C. External MCP servers for each capability, registered through UC HTTP connections
D. Direct REST calls to each service from the agent code, skipping MCP entirely

<details><summary>Answer</summary>

**Correct:** A
**Why:** All three capabilities are exactly the Databricks-managed MCP server set (Genie, Vector Search, UC functions) — hosted by Databricks, zero setup, UC-enforced permissions, automatic tool discovery. "Least maintenance" + managed server exists ⇒ managed server.
**Distractors:** B — rebuilding managed capability as a custom server is the maintenance burden the constraint forbids. C — external MCP is for third-party/remote servers; these are native Databricks resources. D — bespoke REST wiring per tool re-implements discovery and auth that MCP standardizes.
**Decision rule:** Databricks-native tool need ⇒ managed MCP server first; custom/external only when no managed server covers it.
</details>

### Q54 [difficulty: medium] [objective: Integrate managed, external, and custom MCP servers]
An agent must use a third-party SaaS vendor's hosted MCP server, which requires an API key. Where should the credential live, per Databricks guidance for external MCP servers?

A. In a Unity Catalog HTTP connection — Databricks stores the credential and handles auth/token refresh, so the agent code never sees the key
B. As an environment variable baked into the agent's serving container
C. Hardcoded in the agent's tool configuration, since MCP traffic is encrypted in transit
D. In the browser session of each end user, entered at first use

<details><summary>Answer</summary>

**Correct:** A
**Why:** External MCP integration runs through UC HTTP connections (fronted by managed MCP proxies): the credential is stored governed in the connection, Databricks manages OAuth flows/refresh, and the agent never handles the secret. (Older phrasing: key in Databricks Secrets referenced from MCP config — the invariant is a governed secret store, never code.)
**Distractors:** B — container env vars are long-lived secrets in an artifact, invisible to rotation/governance. C — transport encryption doesn't excuse a credential committed into configuration/code. D — pushes secret handling to end users' browsers; worst of all options.
**Decision rule:** External MCP credentials ⇒ governed storage (UC HTTP connection / Databricks Secrets); never in code, images, or clients.
</details>

### Q55 [difficulty: medium] [objective: Integrate managed, external, and custom MCP servers]
An agent must call a legacy internal inventory service (SOAP, on the corporate network) for which no managed or third-party MCP server exists. The team writes a Python MCP server wrapping it. How should it be hosted for use by Databricks agents?

A. As a Databricks App, implementing an HTTP-compatible transport (streamable HTTP) — stdio-only servers will not work
B. As a stdio MCP server launched as a subprocess inside the model serving container
C. As a managed MCP server, by registering the SOAP WSDL in the workspace MCP catalog
D. It cannot be integrated; the agent must call the SOAP API directly without MCP

<details><summary>Answer</summary>

**Correct:** A
**Why:** Custom MCP servers are hosted as Databricks Apps and must implement an HTTP-compatible transport such as streamable HTTP; stdio-only servers are explicitly unsupported. The server becomes reachable at the app URL (`.../mcp`) with Apps permissions + OAuth in front.
**Distractors:** B — subprocesses in serving containers aren't a supported MCP hosting path, and stdio transport is called out as not working. C — managed servers are a fixed Databricks-provided set; you can't register arbitrary services into it. D — false; the custom-server path exists precisely for this case.
**Decision rule:** No existing server ⇒ custom MCP on Databricks Apps with streamable HTTP transport.
</details>

### Q56 [difficulty: easy] [objective: Integrate managed, external, and custom MCP servers]
Which statement best captures the decision rule for MCP integration on Databricks?

A. Use managed MCP servers for Databricks-native capabilities (Vector Search, UC functions, Genie); use external MCP servers (credentials in UC HTTP connections) for third-party-hosted servers; build a custom MCP server on Databricks Apps only when neither exists for the capability
B. Always build custom MCP servers for full control, falling back to managed servers for prototypes
C. Managed servers are for production, external for staging, custom for development
D. External MCP servers are required whenever an agent needs more than one tool

<details><summary>Answer</summary>

**Correct:** A
**Why:** That is the documented hierarchy, mirroring official sample Q9: managed first (zero maintenance, UC-governed), external for third-party servers with governed credentials, custom as the last resort for uncovered capabilities.
**Distractors:** B — inverts the maintenance economics; custom-by-default is the anti-pattern. C — the categories describe *who hosts the server*, not environment stages. D — tool count is irrelevant to server category.
**Decision rule:** Managed → external → custom, in that order; never rebuild what a managed server provides.
</details>

### Q57 [difficulty: medium] [objective: Integrate managed, external, and custom MCP servers]
A custom MCP server on Databricks Apps calls a third-party enrichment API that needs an API key. A reviewer rejects the draft `app.yaml`, which contains `ENRICH_API_KEY: "sk-live-…"` in plaintext. What is the correct handling?

A. Store the key in Databricks Secrets and bind it to the app as a secret resource, so the server reads it at runtime without the key appearing in code or config files
B. Base64-encode the key in `app.yaml` so it is not stored in plaintext
C. Move the key into the Git repository's `.env` file, which deployment ignores
D. Have the calling agent pass the key as an argument on each MCP tool call

<details><summary>Answer</summary>

**Correct:** A
**Why:** Databricks Secrets is the governed store for credentials used by app code: rotatable, access-controlled, absent from source and config. Apps consume secrets as declared resources; the key never lands in the repo or the YAML.
**Distractors:** B — encoding is not encryption; the secret is still committed. C — `.env` in Git is a leaked credential with extra steps. D — spreads the secret to every caller and into request logs/traces.
**Decision rule:** Credentials in app/agent code paths ⇒ Databricks Secrets (bound as a resource); never in YAML, Git, encodings, or request payloads.
</details>

### Q58 [difficulty: hard] [objective: Integrate managed, external, and custom MCP servers]
An agent that uses the managed Vector Search and UC-functions MCP servers is being logged for deployment to Mosaic AI Model Serving. **Choose TWO steps that make the deployed agent's MCP tool calls authenticate correctly.**

A. Call `DatabricksMCPClient(server_url).get_databricks_resources()` for each managed server to obtain the underlying resource objects the agent depends on
B. Pass those resource objects to the `resources` parameter of `mlflow.pyfunc.log_model()` so deployment provisions short-lived credentials for them
C. Store a workspace PAT in the serving environment for the MCP client to use
D. Grant the endpoint's identity workspace-admin so all MCP calls succeed
E. No action is needed — same-workspace MCP calls are automatically authenticated for any endpoint

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** This is the documented two-step: the `databricks-mcp` client's `get_databricks_resources()` enumerates the Databricks resources behind each managed MCP server, and declaring them in `resources=` at log time activates automatic auth passthrough (scoped short-lived credentials) for the deployed agent.
**Distractors:** C — long-lived PATs are the anti-pattern the passthrough mechanism exists to eliminate. D — maximal privilege violates least-privilege and isn't how endpoint identities are scoped. E — deployed agents have no ambient credentials; undeclared resources yield permission errors.
**Decision rule:** MCP-using agents on Model Serving: enumerate resources via the MCP client, declare them at `log_model()` — same `resources=` rule as any other dependency.
</details>

### Q59 [difficulty: medium] [objective: Apply prompt version control and lifecycle management]
Yesterday an engineer promoted prompt version 12 to the `production` alias in the MLflow Prompt Registry; today, support-ticket deflection has regressed sharply. The serving app loads the prompt by alias. What is the fastest safe recovery?

A. Repoint the `production` alias back to version 11 — the app picks it up with no code change or redeploy
B. Hotfix the version 12 prompt text in place in the registry
C. Roll back the application container to the previous image
D. Delete version 12 so the alias reverts automatically

<details><summary>Answer</summary>

**Correct:** A
**Why:** Immutable versions + mutable aliases exist for exactly this: rollback is repointing `production` to the last good version, effective on the next prompt load, with the full history intact for the postmortem.
**Distractors:** B — registry versions are immutable; edits would create a new version anyway and mutate history if they didn't. C — the container never changed; prompts are decoupled from app releases by design. D — deleting destroys the evidence, and aliases don't auto-revert.
**Decision rule:** Prompt regression with alias-based loading ⇒ repoint the alias. Never edit or delete versions.
</details>

### Q60 [difficulty: medium] [objective: Apply prompt version control and lifecycle management]
A marketing team tweaks the assistant's tone-of-voice prompt weekly, but every change currently requires an engineering deployment because the prompt is a string constant in the app image. Which architecture removes the deployment coupling while keeping history and controlled promotion?

A. Store the prompt in the MLflow Prompt Registry; the app loads `prompts:/catalog.schema.tone_prompt@production` at runtime, and marketing changes ship by registering a new version and repointing the alias after review
B. Move the prompt into a config file in the image so only a rebuild — not a code change — is needed
C. Let the app fetch the prompt from a shared Google Doc at startup
D. Store the prompt in a Delta table that a job overwrites with the latest text each Monday

<details><summary>Answer</summary>

**Correct:** A
**Why:** Loading by registry alias decouples the prompt lifecycle from the app lifecycle: new versions are registered and reviewed, promotion is an alias repoint, history is immutable, rollback instantaneous — no engineering deploy in the loop.
**Distractors:** B — a rebuild *is* a deployment; the coupling stands. C — no versioning, no gating, no governance, and a runtime dependency on an external doc. D — "overwrites" forfeits version history and gated promotion; time travel is not a promotion workflow.
**Decision rule:** Prompts change on business cadence, apps on engineering cadence — decouple them with registry versions + runtime alias loading. "Overwrite" is always the losing word.
</details>

### Q61 [difficulty: medium] [objective: Apply prompt version control and lifecycle management]
During an incident review, a team is asked which exact prompt text served customer traffic on July 3. Their CI pipeline stores prompts in a `prompts.json` that each release overwrites in object storage. They cannot answer. Which change prevents this failure?

A. Manage prompts as MLflow Prompt Registry versions with environment aliases, so every served version is immutable, timestamped, and auditable
B. Enable object-storage versioning on the bucket holding `prompts.json`
C. Log the full prompt text at startup to application logs for later grep
D. Keep the JSON but add a `last_modified` field updated on every release

<details><summary>Answer</summary>

**Correct:** A
**Why:** The registry makes each prompt version an immutable, queryable record and the alias history shows which version was live when — the audit trail the incident review needed, plus rollback and gated promotion for free.
**Distractors:** B — bucket versioning keeps blobs but no linkage from version → deployment window → alias, and no promotion workflow. C — log-grepping is forensic archaeology, subject to retention limits, and proves nothing about the full window. D — a timestamp on an overwritten file still loses every previous text.
**Decision rule:** "Which prompt was live when?" must be answerable from the registry — overwrite-based storage can never answer it.
</details>

### Q62 [difficulty: medium] [objective: Develop an appropriate interactive user-facing interface (Apps, Slack, Teams)]
A company is building an internal HR-policy assistant. Requirements: employees sign in with corporate SSO; answers must be filtered by **each employee's own Unity Catalog permissions** (managers see manager-only policies); no long-lived credentials may reach the browser. Which interface architecture is correct?

A. A Databricks App using user authorization (on-behalf-of-user), whose backend calls the agent endpoint so per-user UC permissions govern every answer
B. A single-page app hosted on a CDN that calls the serving endpoint directly with a workspace PAT in its JavaScript config
C. A Slack bot backed by a service principal with access to all HR documents
D. Publishing the agent endpoint publicly with an embedded API key per department

<details><summary>Answer</summary>

**Correct:** A
**Why:** Every constraint points at Databricks Apps with OBO: SSO login at the front, backend-held short-lived OAuth credentials (nothing in the browser), and the forwarded, downscoped user token making UC enforce each viewer's own permissions.
**Distractors:** B — a PAT shipped to every browser is the canonical credential-in-client trap. C — a Slack bot runs as one shared identity; "managers see manager-only policies" is unenforceable per user. D — public endpoint + shared keys abandons both identity requirements.
**Decision rule:** "Per-user permissions" ⇒ user identity (OBO), which today means Databricks Apps; any browser-held long-lived credential eliminates an option instantly.
</details>

### Q63 [difficulty: hard] [objective: Develop an appropriate interactive user-facing interface (Apps, Slack, Teams)]
A deployed Databricks App shows a company-wide KPI dashboard (visible to all employees) alongside a "query my documents" chat. During UAT, an intern's chat surfaced finance documents they cannot access in Unity Catalog. The app currently makes **all** downstream calls with its own service principal. What is the correct fix?

A. Add a system-prompt instruction telling the model not to reveal documents the user shouldn't see
B. Keep the app service principal for the shared KPI queries, but switch the chat path to user authorization — using the forwarded `x-forwarded-access-token` with appropriate scopes — so retrieval runs with the intern's own UC permissions
C. Revoke the service principal's access to finance data, breaking the KPI dashboard for everyone
D. Issue every employee a PAT and have the app collect and use it for chat queries

<details><summary>Answer</summary>

**Correct:** B
**Why:** This is the app-identity vs user-identity split: shared, uniformly visible data may run under the app's SP; per-user data access must run on behalf of the user, via the downscoped forwarded token, so UC enforcement happens per viewer. The leak is the predictable result of using app identity for user-scoped queries.
**Distractors:** A — prompts are not access control; the model can leak anything its identity can read. C — fixes the leak by breaking the legitimate shared feature; identities, not grants, are the problem. D — collecting user PATs is the credential anti-pattern OBO exists to eliminate.
**Decision rule:** App SP identity for shared/uniform data; on-behalf-of-user for anything permission-scoped to the viewer. Never both through one over-privileged identity.
</details>

### Q64 [difficulty: medium] [objective: Develop an appropriate interactive user-facing interface (Apps, Slack, Teams)]
How does a Databricks App obtain and use the identity of the end user when user authorization (on-behalf-of-user) is configured?

A. Databricks forwards the signed-in user's access token to the app in the `x-forwarded-access-token` header, downscoped to the OAuth scopes the app declares; users consent on first access
B. The app reads `DATABRICKS_CLIENT_SECRET` from its environment, which contains the current user's token
C. The app prompts the user to paste a personal access token, then caches it in the session
D. The app inherits the deploying engineer's identity for all user requests

<details><summary>Answer</summary>

**Correct:** A
**Why:** That is the documented mechanism: the platform authenticates the user, forwards a downscoped OAuth token per request in `x-forwarded-access-token`, limited to declared scopes, with an explicit first-use consent prompt.
**Distractors:** B — `DATABRICKS_CLIENT_ID`/`SECRET` are the *app service principal's* OAuth credentials — app identity, not user identity. C — user-supplied PATs are exactly what the design eliminates. D — the deployer's identity plays no role at runtime.
**Decision rule:** App identity = injected SP OAuth env vars; user identity = per-request forwarded, downscoped token + consent. Keep the two credential channels straight.
</details>

### Q65 [difficulty: medium] [objective: Develop an appropriate interactive user-facing interface (Apps, Slack, Teams)]
A frontend developer proposes shipping a React chat UI as a static site that calls the agent's serving endpoint directly from the browser, using a PAT stored in the site's JavaScript config — "just for the six-week pilot." What is the correct assessment?

A. Acceptable for a pilot if the PAT is scoped to CAN QUERY only
B. Unacceptable: any browser-delivered credential is exposed to every visitor regardless of scope or duration; host the UI as a Databricks App (or behind an authenticated backend) that holds short-lived OAuth credentials server-side
C. Acceptable if the PAT is rotated weekly during the pilot
D. Unacceptable only because PATs cannot call serving endpoints

<details><summary>Answer</summary>

**Correct:** B
**Why:** A credential in client-delivered JavaScript is public — every visitor (and cached copy) can extract it; scoping and short pilots don't change that. The pattern is UI → authenticated backend → endpoint, which Databricks Apps provide natively with injected short-lived SP OAuth (or OBO for per-user needs).
**Distractors:** A — a scoped leaked token is still a leaked token with full query access to the agent. C — rotation shortens the exposure window of a credential that should never be exposed. D — factually wrong reason: PATs can call endpoints, which is precisely why shipping one is dangerous.
**Decision rule:** No long-lived credential ever reaches the browser — no scope, TTL, rotation schedule, or "pilot" framing makes it acceptable.
</details>

### Q66 [difficulty: medium] [objective: Develop an appropriate interactive user-facing interface (Apps, Slack, Teams)]
A team is exposing their support agent in Slack via a bot backed by a small service that relays Slack messages to the agent's serving endpoint. **Choose TWO correct practices for this integration.**

A. The relay service authenticates to the serving endpoint as a service principal via OAuth (M2M), granted CAN QUERY on that endpoint only
B. The Slack bot token and signing secret are stored in Databricks Secrets (or the platform's secret manager), never in the repository or app config files
C. A workspace PAT is embedded in the Slack app's configuration so Slack can call the endpoint directly
D. The serving endpoint is opened to unauthenticated traffic from Slack's IP ranges
E. Each Slack user's DM history is used as the OAuth token for their requests

<details><summary>Answer</summary>

**Correct:** A, B
**Why:** The two levers are the machine identity (SP OAuth with least-privilege CAN QUERY — a Slack surface is a shared bot identity, appropriate for uniformly accessible content) and secret hygiene (Slack credentials in a governed secret store). Note the design consequence: because the bot is one identity, per-user UC enforcement is NOT available — that requirement would push toward a Databricks App with OBO instead.
**Distractors:** C — a long-lived PAT parked in third-party SaaS config is an uncontrolled credential. D — IP-allowlisting is not authentication; anyone routing through those ranges is "trusted". E — nonsensical: chat history is not a credential.
**Decision rule:** Chat-platform surfaces = shared SP identity + secrets in a governed store; if per-user permissions are required, the Slack/Teams bot pattern is the wrong surface — use Apps with OBO.
</details>

### Q67 [difficulty: medium] [objective: Mosaic AI Vector Search concepts]
A team already computes embeddings in an external (non-Databricks) pipeline. There is no Delta source table: application code pushes new and updated vectors plus metadata directly through an API whenever records change. Which Vector Search index type fits?

A. Delta Sync index with managed embeddings
B. Delta Sync index with self-managed embeddings
C. Direct Vector Access index
D. A storage-optimized endpoint, which does not require an index

<details><summary>Answer</summary>

**Correct:** C

**Why:** A Direct Vector Access index is exactly the read/write-via-API shape: the application writes vectors and metadata directly and owns all updates; there is no source Delta table and no automatic sync.

**Distractors:**
A — Managed embeddings require a Delta source table *and* have Databricks compute the embeddings; here embeddings are external and there is no table.
B — Self-managed embeddings still sync *from a Delta table* (an `array<float>` column); the scenario has no Delta source at all.
D — Endpoint type (standard vs storage-optimized) is orthogonal to index type; every endpoint serves indexes.

**Decision rule:** Delta table as source ⇒ Delta Sync (managed = Databricks embeds; self-managed = you precompute the column). No Delta source, app pushes vectors via API ⇒ Direct Vector Access — and you own every update.
</details>

### Q68 [difficulty: medium] [objective: Mosaic AI Vector Search concepts]
**Choose TWO true statements** about the core components of Mosaic AI Vector Search.

A. An endpoint serves indexes and handles queries; a single endpoint can host many indexes (up to 50), so small indexes should be consolidated rather than given one endpoint each
B. A Delta Sync index on a standard endpoint requires Change Data Feed enabled on the source Delta table
C. Each index requires its own dedicated endpoint
D. Similarity search is exact by default; approximate nearest neighbor must be explicitly enabled
E. Delta Sync indexes require the application to push each vector update through the REST API

<details><summary>Answer</summary>

**Correct:** A, B

**Why:** These are the two structural facts: the endpoint/index relationship (endpoint = serving resource, up to 50 indexes, consolidate for cost) and the Delta Sync prerequisite (Change Data Feed on the source table for standard endpoints, so the index can ingest incremental changes).

**Distractors:**
C — Inverted: one endpoint hosts many indexes; per-index endpoints multiply cost for nothing.
D — Inverted: queries use approximate nearest neighbor (HNSW) by default — that is what makes them fast at scale.
E — That describes a Direct Vector Access index; Delta Sync's entire point is automatic synchronization from the Delta table.

**Decision rule:** Endpoint = the serving resource (consolidate indexes onto it); index = the searchable data. Delta Sync syncs itself from a CDF-enabled Delta table; Direct Vector Access makes *you* the sync.
</details>

---

*End of bank — 68 questions.*
