# Research: Agent Bricks, Agent Framework, MCP, Genie, Databricks Apps, UC for GenAI

Researched 2026-08-07 against live docs.databricks.com (plus learn.microsoft.com mirrors and Databricks blog).
Target: Databricks Certified Generative AI Engineer Associate — March 2026 exam version.

Legend: **[VERIFIED-DOC]** = fact read directly from an official Databricks/Microsoft docs page fetch. **[SECONDARY]** = from search snippets, blogs, or official blog posts (not a primary docs page fetch).

> **IMPORTANT CONTEXT — docs restructure after the exam snapshot.** The live docs (Aug 2026) reflect renames/re-architecture that happened AFTER the March 2026 exam was written (Vector Search → "AI Search", Genie → "Genie One / Genie Agents / Genie Code", new agents-on-Databricks-Apps deployment path, "Unity AI Gateway"). For the exam, the March-2026-era terminology (Vector Search, Genie space, Mosaic AI Model Serving deployment via `agents.deploy`) is what the questions were authored against. Both are captured below; see the "Changed since older tutorials" section.

---

## 1. Agent Bricks

### Product state
- Agent Bricks is "Databricks' enterprise agent platform for building, deploying, and governing agents that operate on your business data." **[VERIFIED-DOC]** https://developers.databricks.com/docs/agents/overview
- **Knowledge Assistant — GA.** **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/agent-bricks/ (agents overview lists it Generally Available); GA announced in blog "Agent Bricks: The governed enterprise agent platform" **[SECONDARY]** https://www.databricks.com/blog/agent-bricks-governed-enterprise-agent-platform
- **Supervisor Agent (Multi-Agent Supervisor) — GA.** **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/agents/agent-bricks/multi-agent-supervisor ; GA blog **[SECONDARY]** https://www.databricks.com/blog/agent-bricks-supervisor-agent-now-ga-orchestrate-enterprise-agents
- **Information Extraction** — available; current doc URL https://docs.databricks.com/aws/en/agents/agent-bricks/info-extraction (older URL `generative-ai/agent-bricks/key-info-extraction` also resolves) **[SECONDARY** — located via search; page content summarized from search results**]**. At exam time (March 2026) all Agent Bricks capabilities except later GA'd ones were **Beta**; exam materials generally treat Agent Bricks as Beta.
- **Custom LLM — exists, currently Beta** ("workspace admins control access through the Previews page"). **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/agent-bricks/custom-llm

### The four exam-named capabilities
| Capability | What it does | Inputs |
|---|---|---|
| **Information Extraction** | Transforms large volumes of unlabeled text documents into a **structured table** (one row of extracted fields per document), per a defined schema. Built on the `ai_extract` AI Function with a visual UI to customize/optimize. Use cases: contracts → parties/terms, invoices → line items, medical notes → key details. Schema supports string, int, float, boolean, enum (classification), objects, arrays. **[SECONDARY]** https://docs.databricks.com/aws/en/agents/agent-bricks/info-extraction | Source UC table/volume of unstructured text + target JSON schema |
| **Custom LLM** | Specializes a foundation model for domain text tasks: "summarization, classification, text transformation, and content generation". Auto-optimizes prompts / compares strategies (needs ≥100 inputs for optimization), may use Foundation Model Fine-tuning. Deploys as an endpoint usable via `ai_query` SQL, pipelines, or AI Playground. **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/agent-bricks/custom-llm | Task description; labeled UC table (input+output cols), or unlabeled table (input col), or ≥3 manual examples; guidelines |
| **Knowledge Assistant** | Q&A chatbot over your documents using RAG with an "Instructed Retriever"; answers include **citations**. Improved via SME natural-language feedback ("Guidelines") on an Examples tab. Creates an **agent endpoint** queryable from AI Playground / Python / curl. Permissions: **Can Manage** (configure + quality) vs **Can Query** (endpoint only). **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/agent-bricks/knowledge-assistant | Knowledge sources: UC-volume files (txt, pdf, md, ppt/pptx, doc/docx; files >100 MB skipped; office docs >500 pages excluded), UC tables, or Vector/AI Search indexes built with `databricks-gte-large-en`, `databricks-bge-large-en`, or `databricks-qwen3-embedding-0-6b` embeddings |
| **Multi-Agent Supervisor (Supervisor Agent)** | Orchestrates multiple agents/tools into one system: task delegation + result synthesis. Subagents/tools: **Genie spaces/agents, Knowledge Assistants, agent (model serving) endpoints, UC functions, MCP servers, dashboards, UC tables/volumes, vector (AI) search indexes, built-in web search, nested supervisors**. Limits: max **50** subagents; end users need **explicit permission on each subagent**; sandboxed code exec (no internet); web search unavailable in Enhanced Security & Compliance workspaces. Deploys as a queryable endpoint. **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/agents/agent-bricks/multi-agent-supervisor | Endpoints/spaces/functions to orchestrate + a description of each to guide routing |

### Agent Bricks vs custom agent (Agent Framework / code)
- Docs position a spectrum: **AI Playground** (no-code prototyping, GA) → **Agent Bricks** declarative capabilities (Knowledge Assistant, Supervisor, Info Extraction, Custom LLM — describe the task, provide data, platform auto-generates/optimizes and handles evaluation & tuning) → **Custom agents in Python** ("full control and flexibility": LangGraph, LangChain, OpenAI SDK, LlamaIndex, integrated with MLflow Tracing) for complex requirements. **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/agent-bricks/ and https://developers.databricks.com/docs/agents/overview
- Rule of thumb for the exam: task fits a named Agent Bricks pattern (doc Q&A, doc→table extraction, text specialization, orchestrating existing endpoints) → **Agent Bricks** (fast, auto-optimized, no code). Custom logic, custom tools, custom orchestration, external frameworks → **Agent Framework code** with ResponsesAgent. **[SECONDARY** — synthesis of the above docs**]**
- Agent Bricks auto-generates evaluation (LLM judges, synthetic evals) and optimizes cost/quality tradeoff automatically. **[SECONDARY]** https://www.databricks.com/blog/agent-bricks-governed-enterprise-agent-platform

---

## 2. Mosaic AI Agent Framework

### Authoring interface — ResponsesAgent is current
- **`ResponsesAgent` (MLflow) is the current recommended interface** for authoring agents. It is "compatible with the OpenAI `Responses` schema" and lets you "build agents with any third-party framework, then integrate with Databricks AI features for logging, tracing, evaluation, deployment, monitoring." **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/agent-framework/author-agent
- ResponsesAgent capabilities: multi-agent support, **streaming** (delta events then a completed event), returning **multiple messages incl. intermediate tool-calling messages**, tool-calling confirmation, long-running tools, `custom_inputs` / `custom_outputs` fields. You wrap any existing agent (any framework) in the interface — implement `predict()` and `predict_stream()`. **[VERIFIED-DOC]** same URL
- Lineage of interfaces: **`ChatModel`, `SplitChatMessageRequest`, `StringResponse` are deprecated** → migrate to **`ChatAgent`** → and "Databricks recommends MLflow **`ResponsesAgent`** to build agents" (ChatAgent is the previous generation; legacy schemas doc). **[VERIFIED-DOC]** https://docs.databricks.com/gcp/en/generative-ai/agent-framework/agent-legacy-schema
- ResponsesAgent requires MLflow ≥ 3.x for full features (docs pair it with `mlflow 3.1.3+` + `databricks-agents 1.1.0+`; legacy path `mlflow 2.13.1+` + `databricks-agents 0.12.0+`). **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/agent-framework/deploy-agent

### Logging & deployment
- Log with MLflow (`mlflow.pyfunc.log_model(python_model="agent.py", ...)` — models-from-code), **register to Unity Catalog**, then deploy with **`databricks.agents.deploy(uc_model_name, version)`**. **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/agent-framework/deploy-agent
- `agents.deploy()` creates: (1) a **Model Serving endpoint** (REST API, scalable), (2) **short-lived credentials** for declared Databricks resources, (3) the **Review App** for stakeholder feedback, (4) **real-time MLflow tracing** to an experiment, (5) **inference tables** (request/response logging), (6) production monitoring (beta). Supports `scale_to_zero_enabled=True` and zero-downtime version rollout (calling deploy again with a new version shifts traffic when ready). **[VERIFIED-DOC]** same URL

### Automatic authentication passthrough (system authorization)
- Declare dependent Databricks resources at **logging time** via the `resources` parameter of `mlflow.pyfunc.log_model()`; Databricks then "automatically manages short-lived credentials" (auto-rotated) for those resources at serving time. **[VERIFIED-DOC]** https://docs.databricks.com/gcp/en/generative-ai/agent-framework/agent-authentication-model-serving
- Resource classes (import from `mlflow.models.resources`): `DatabricksVectorSearchIndex`, `DatabricksServingEndpoint`, `DatabricksSQLWarehouse`, `DatabricksFunction`, `DatabricksGenieSpace`, `DatabricksTable`, `DatabricksUCConnection`, `DatabricksApp`, `DatabricksLakebase`. **[VERIFIED-DOC]** same URL
- Example: `resources=[DatabricksVectorSearchIndex(index_name="prod.agents.index"), DatabricksServingEndpoint(endpoint_name="my-endpoint"), DatabricksSQLWarehouse(warehouse_id="..."), DatabricksFunction(function_name="ml.tools.python_exec")]`. **[VERIFIED-DOC]** same URL
- Classic exam framing: a RAG agent must declare BOTH its vector search index AND the foundation-model serving endpoint it calls. **[SECONDARY]** https://docs.databricks.com/aws/en/generative-ai/agent-framework/log-agent

### On-behalf-of-user (OBO) authorization — Model Serving agents
- Lets a deployed agent access resources **as the querying end user**, enforcing UC fine-grained access per user. Requires **MLflow ≥ 2.22.1**; disabled by default (workspace admin enables). **[VERIFIED-DOC]** https://docs.databricks.com/gcp/en/generative-ai/agent-framework/agent-authentication-model-serving
- Declare at logging time with `auth_policy` instead of / alongside `resources`:
  ```python
  from mlflow.models.auth_policy import AuthPolicy, SystemAuthPolicy, UserAuthPolicy
  system_policy = SystemAuthPolicy(resources=[DatabricksServingEndpoint(endpoint_name="my_endpoint")])
  user_policy   = UserAuthPolicy(api_scopes=["model-serving", "ai-search"])  # older scope names: serving.serving-endpoints, vectorsearch.vector-search-indexes, dashboards.genie
  mlflow.pyfunc.log_model(..., auth_policy=AuthPolicy(system_auth_policy=system_policy, user_auth_policy=user_policy))
  ```
  **[VERIFIED-DOC]** same URL (scope-name variants: **[SECONDARY]**)
- In agent code, obtain the user identity with `WorkspaceClient(credentials_strategy=ModelServingUserCredentials())` — **inside `predict`/`predict_stream`, not `__init__`** ("the user's identity is only known at runtime"). Import: `from databricks.sdk.credentials_provider import ModelServingUserCredentials` **[SECONDARY** — the doc fetch rendered the import as `databricks_ai_bridge`; the SDK path is the documented one per https://learn.microsoft.com/en-us/azure/databricks/generative-ai/agent-framework/authenticate-on-behalf-of-user — verify before quoting verbatim**]**
- The user token is **downscoped** to only the API scopes the agent author declared, "preventing unauthorized actions and reducing the risk of token misuse." **[SECONDARY]** same Microsoft Learn URL

### NEW (post-exam) deployment path — agents on Databricks Apps
- Live docs now say: "For new use cases, Databricks recommends deploying agents on **Databricks Apps** for full control over agent code, server configuration, and deployment workflow." **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/agent-framework/multi-agent-genie
- Migration doc: Model Serving used class-based `ResponsesAgent` with `predict()`/`predict_stream()`; on Apps, the **MLflow `AgentServer`** serves module-level functions decorated with `@invoke()` and `@stream()` (async recommended). **[SECONDARY]** https://docs.databricks.com/aws/en/agents/agent-framework/migrate-agent-to-apps — *newer than the March 2026 exam; exam answers should assume `agents.deploy` → Model Serving.*

---

## 3. MCP on Databricks

Overview page: MCP is "an open-source standard that connects AI agents to tools, resources, and prompts." Three options; all governed/monitored through **Unity AI Gateway** (new name), with UC enforcing permissions. **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/mcp/

### Managed MCP servers (Databricks-hosted, no setup)
Current table (Aug 2026) — all listed as Preview/Beta, on-behalf-of-user auth with per-server OAuth scopes, UC-enforced permissions: **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/mcp/managed-mcp

| Server | URL pattern | OAuth scope |
|---|---|---|
| Genie One | `https://<workspace>/api/2.0/mcp/genie` | `genie` |
| Genie Agent (space) | `https://<workspace>/api/2.0/mcp/genie/{genie_space_id}` | `genie` |
| AI Search (ex Vector Search) | `https://<workspace>/api/2.0/mcp/ai-search/{catalog}/{schema}/{index_name}` | `ai-search` |
| Databricks SQL | `https://<workspace>/api/2.0/mcp/sql` | `sql` |
| UC functions | `https://<workspace>/api/2.0/mcp/functions/{catalog}/{schema}/{function_name}` | `unity-catalog` |

- **Rename note:** the older exam-era pattern was `/api/2.0/mcp/vector-search/{catalog}/{schema}` — "the previous `/api/2.0/mcp/vector-search/` URL prefix and `vector-search` scope still work." **[SECONDARY]** search summary of the same managed-mcp page. Exam-era set = **Vector Search, UC functions, Genie** (Databricks SQL server and "Genie One" are newer).
- The Genie MCP server "invokes Genie as a tool, so it doesn't pass conversation history to the Genie API." **[SECONDARY]** same page via search
- Client library: `pip install -U databricks-mcp` → `databricks_mcp.DatabricksMCPClient` (handles Databricks auth; `list_tools()`, and `get_databricks_resources(<server_url>)` returns the resource objects to declare for automatic auth passthrough when deploying to Model Serving). **[SECONDARY]** https://api-docs.databricks.com/python/databricks-ai-bridge/latest/databricks_mcp.html and https://learn.microsoft.com/en-us/azure/databricks/agents/mcp/use-mcp-in-agents

### External MCP servers
- Connect to third-party/remote MCP servers (Slack, Google Drive, any API) via **managed MCP proxies + Unity Catalog HTTP connections**: "Databricks stores the credentials and handles OAuth flows and token refresh, so the agent never sees them." **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/mcp/external-mcp
- Auth options on the connection: **Bearer token, OAuth M2M, OAuth U2M shared** (shared principal), or **OAuth U2M per-user**. **[VERIFIED-DOC]** same URL
- Newest model: external servers register as **"MCP Service"** UC securables (`catalog.schema.mcp_service`), access via `EXECUTE` grant, created via UI/REST (no `CREATE MCP SERVICE` SQL DDL yet); invoked through a Unity AI Gateway URL. **[VERIFIED-DOC]** same URL — *exam-era phrasing was simply "UC HTTP connection stores the credential"; the credential/API key goes in the UC connection, NOT in agent code and NOT plain Databricks secrets.*

### Custom MCP servers
- Host your own MCP server as a **Databricks App** — from a template, or bring an existing Python MCP server; it "must implement an HTTP-compatible transport, such as the **streamable HTTP transport**" (stdio-only servers won't work). **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/mcp/custom-mcp
- Deploy via Databricks CLI (`requirements.txt` incl. `uv`, `pyproject.toml` entry point, `app.yaml` command); server reachable at `https://<app-url>/mcp`; access via **Databricks Apps permissions** + OAuth; app name must start with `mcp-` to be recognized in AI Playground. **[VERIFIED-DOC]** same URL

---

## 4. Genie / Genie Spaces

- **Exam-era definition:** AI/BI Genie lets business users ask **natural-language questions over structured data**; a **Genie space** is configured by a data team with curated tables, text instructions, example SQL queries, and trusted assets (parameterized SQL/UC functions); Genie generates SQL against a SQL warehouse and returns results. **[SECONDARY** — exam-era framing; the live overview page has been rebranded, see below**]**
- **Live docs (Aug 2026) rebrand:** "Genie" is now the umbrella AI experience: **Genie One** (single entry point for business users), **Genie Agents** (formerly Genie spaces: "domain-specific environments where data teams establish trusted data, metrics, and business rules"), **Genie Code** (developer assistant). "Every answer is grounded in your organization's data and governed through Unity Catalog." **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/genie/
- **Conversation API** (GA; enables embedding Genie in agents/apps): **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/genie/conversation-api
  - `POST /api/2.0/genie/spaces/{space_id}/start-conversation` — new conversation with initial question
  - `POST /api/2.0/genie/spaces/{space_id}/conversations/{conversation_id}/messages` — follow-up (keeps context)
  - `GET .../messages/{message_id}` — poll status + generated SQL
  - `GET .../messages/{message_id}/query-result/{attachment_id}` — fetch query results
  - **Polling model**: poll every 1–5 s w/ backoff; statuses `IN_PROGRESS`, `PENDING_WAREHOUSE`, `EXECUTING_QUERY`, `COMPLETED`, `FAILED`, `CANCELLED`
  - Auth: OAuth U2M (end users) or OAuth M2M (service principals; SP needs CAN USE on the SQL warehouse)
- **Genie as a sub-agent**: docs show supervisor multi-agent patterns with Genie + LangGraph and Genie + DSPy example notebooks (a supervisor "directs and manages context for specialized worker agents"); OBO "allows an agent system to access a Genie Agent and its underlying resources with the agent end user's permissions." **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/agent-framework/multi-agent-genie — the `GenieAgent` helper class ships in `databricks-langchain` (`from databricks_langchain.genie import GenieAgent`) **[SECONDARY]**. Declare `DatabricksGenieSpace(genie_space_id=...)` for auth passthrough. **[VERIFIED-DOC]** resource-class list, agent-authentication-model-serving page.
- **Permissions**: Genie space/agent access is a permission on the space (Can Run/Can Manage exam-era); queries run against the warehouse + UC tables, so the effective identity (user via OBO, or the agent's SP) needs SELECT on the underlying tables — UC enforcement is per-identity. **[SECONDARY** — synthesized; verify exact space ACL names on https://docs.databricks.com/aws/en/genie/ subpages**]**

---

## 5. Databricks Apps

- **What/hosting**: serverless app hosting in the workspace — "eliminates the need for separate infrastructure"; develop locally, deploy to a workspace; billed per hour of provisioned compute while running. **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/dev-tools/databricks-apps/
- **Frameworks**: Python — **Streamlit, Dash, Gradio** (exam-era lists also Flask/Shiny); Node.js — React, Angular, Svelte, Express. **[VERIFIED-DOC]** same URL (Flask/FastAPI/Shiny: **[SECONDARY]** — supported per exam-era docs, not named on the current overview page)
- **App identity (app authorization)**: "Each Databricks app has a **dedicated service principal** that acts as its identity… unique to the app instance and can't be reused across apps." Databricks auto-injects OAuth client credentials as env vars **`DATABRICKS_CLIENT_ID` / `DATABRICKS_CLIENT_SECRET`**; the SDK picks them up automatically (unified auth). The SP needs **explicit permissions** on every resource (e.g., CAN USE on the SQL warehouse AND SELECT on the UC table; CAN QUERY on a serving endpoint). **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/dev-tools/databricks-apps/auth
- **User authorization (on-behalf-of-user)**: app "acts with the identity of the app user" — Databricks forwards the user's access token to the app in the **`x-forwarded-access-token` HTTP header**; the app must declare **OAuth scopes** limiting what it can do (defaults `iam.access-control:read`, `iam.current-user:read`; add e.g. `sql`, `genie`, `model-serving`). Users get an explicit **consent prompt** on first access; admins can restrict allowed scopes (Settings > Development > Apps). **[VERIFIED-DOC]** same URL
- **Calling a serving/agent endpoint securely**: grant the app's service principal CAN QUERY on the endpoint (or use user authorization + `model-serving` scope), and call via the SDK/`WorkspaceClient` using the injected OAuth credentials — never embed tokens. Best practice: "Ensure that tokens are not printed, logged, or written to files." **[VERIFIED-DOC]** same URL
- **Why no PATs**: apps get short-lived OAuth credentials automatically (SP) or per-user downscoped OAuth tokens (OBO); a PAT would be a long-lived, non-downscoped secret embedded in app code/browser, bypassing per-user UC enforcement and the scope/consent model. **[SECONDARY** — synthesis of the auth page's OAuth-only design**]**
- **Resources**: apps declare needed resources (SQL warehouse, serving endpoint, secret, volume, Genie space…) in app config; declaring grants the app SP access at deploy time. **[SECONDARY]** https://docs.databricks.com/aws/en/dev-tools/databricks-apps/ (resources subpage referenced from overview)

---

## 6. Unity Catalog for GenAI

### Models in UC (registry)
All from **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/machine-learning/manage-model-lifecycle/
- Point MLflow at UC: `mlflow.set_registry_uri("databricks-uc")`.
- Register: `mlflow.register_model(model_uri, "prod.ml_team.iris_model")` OR `registered_model_name="catalog.schema.model"` in `log_model()`. Three-level naming `<catalog>.<schema>.<model>` replaces workspace-registry stages (no more Staging/Production stages).
- **Versions**: each registration creates a new numbered model version.
- **Aliases** — mutable named references to a version:
  - set: `client.set_registered_model_alias("prod.ml_team.iris_model", "Champion", 1)`
  - load: `mlflow.pyfunc.load_model("models:/prod.ml_team.iris_model@Champion")` — the `models:/name@alias` URI is the exam-favorite syntax; deployment jobs re-point the alias instead of changing code.
- **Privileges**: to register — `USE CATALOG` + `USE SCHEMA` + `CREATE MODEL`; to load/use — `EXECUTE` on the model + `USE CATALOG`/`USE SCHEMA`.
- **Lineage**: `mlflow.log_input(dataset, "training")` links training data; surfaces in the model version's **Lineage tab** (UC lineage covers tables → models → endpoints).

### UC functions as tools
All from **[VERIFIED-DOC]** https://docs.databricks.com/aws/en/generative-ai/agent-framework/create-custom-tool
- Create via SQL `CREATE FUNCTION` or Python `DatabricksFunctionClient.create_python_function()` (from `unitycatalog-ai`; requires type hints + Google-style docstring; no `*args/**kwargs`).
- Execute via `execute_function()` — serverless (Spark Connect serverless) for production, or restricted local subprocess for dev.
- Expose to agents: **recommended = managed MCP UC-functions server** (`/api/2.0/mcp/functions/{catalog}/{schema}`, "automatic tool discovery and built-in authentication") or the **`UCFunctionToolkit`** wrapper (databricks-langchain / unitycatalog-ai) for LangChain-style frameworks.
- Permissions: agent identity needs **`EXECUTE`** on the function (+ USE on catalog/schema). Built-in tool: `system.ai.python_exec` (sandboxed Python code interpreter).
- Tradeoff per docs: UC-function tools are best for predetermined, governed, reusable/audited operations; agent-code tools are faster (no roundtrip) and allow per-user auth flexibility.

### Endpoints
- Serving-endpoint permissions: CAN VIEW / CAN QUERY / CAN MANAGE; endpoints + inference tables integrate with UC for governance and payload audit. **[SECONDARY** — exam-era model-serving docs; not re-fetched here**]**

---

## Changed since older tutorials (exam-era → Aug 2026 live docs)

1. **Authoring interface migrations**: `ChatModel` (+ `SplitChatMessageRequest`/`StringResponse`) → **deprecated** → `ChatAgent` → current recommendation **`ResponsesAgent`** (OpenAI Responses schema). **[VERIFIED-DOC]** agent-legacy-schema + author-agent pages. March 2026 exam expects **ResponsesAgent** as "current" with ChatAgent as its predecessor.
2. **Vector Search → "AI Search"** rename across docs; managed MCP URL prefix `vector-search` → `ai-search` (old prefix/scope still works). **[VERIFIED-DOC]** managed-mcp page.
3. **Genie rebrand**: Genie space → **Genie Agent**; new **Genie One** entry point and **Genie Code**; new Genie One MCP server (`/api/2.0/mcp/genie`). **[VERIFIED-DOC]** genie overview + managed-mcp pages.
4. **New managed MCP servers**: exam-era trio (Vector Search, UC functions, Genie) has grown a **Databricks SQL** server (`/api/2.0/mcp/sql`); Supervisor Agent gained built-in **web search** (via `databricks-gpt-5`). **[VERIFIED-DOC]** managed-mcp + multi-agent-supervisor pages.
5. **Agent deployment shift**: exam-era canonical path = log → register in UC → `databricks.agents.deploy()` → **Model Serving endpoint** (+ Review App, inference tables, tracing). New docs add/recommend **agents on Databricks Apps** with MLflow `AgentServer` (`@invoke`/`@stream` decorated functions) for new use cases; OBO there uses Apps-style `user_api_scopes` + `x-forwarded-access-token` instead of `UserAuthPolicy`. **[VERIFIED-DOC]** deploy-agent, multi-agent-genie; **[SECONDARY]** migrate-agent-to-apps.
6. **Agent Bricks maturation**: Knowledge Assistant and Supervisor Agent went **GA** (2026); Custom LLM still **Beta**; older tutorials call everything Beta. **[VERIFIED-DOC]** + **[SECONDARY]** blog posts.
7. **External MCP governance**: from "UC HTTP connection" wiring to first-class **MCP Service** UC securables governed by `EXECUTE` grants and fronted by **Unity AI Gateway** (which now also fronts managed/custom MCP monitoring). **[VERIFIED-DOC]** external-mcp page.
8. **"Mosaic AI" branding is fading** from live pages (now "Agents", "Unity AI Gateway", "Agent Bricks" as the platform umbrella); the exam still uses Mosaic AI Agent Framework / Mosaic AI Model Serving names. **[SECONDARY]** observed across fetched pages.

## Source URL index
- https://docs.databricks.com/aws/en/generative-ai/agent-bricks/
- https://developers.databricks.com/docs/agents/overview
- https://docs.databricks.com/aws/en/generative-ai/agent-bricks/knowledge-assistant
- https://docs.databricks.com/aws/en/agents/agent-bricks/multi-agent-supervisor
- https://docs.databricks.com/aws/en/agents/agent-bricks/info-extraction
- https://docs.databricks.com/aws/en/generative-ai/agent-bricks/custom-llm
- https://docs.databricks.com/aws/en/generative-ai/agent-framework/author-agent
- https://docs.databricks.com/aws/en/generative-ai/agent-framework/deploy-agent
- https://docs.databricks.com/gcp/en/generative-ai/agent-framework/agent-authentication-model-serving
- https://docs.databricks.com/gcp/en/generative-ai/agent-framework/agent-legacy-schema
- https://docs.databricks.com/aws/en/generative-ai/agent-framework/multi-agent-genie
- https://docs.databricks.com/aws/en/generative-ai/agent-framework/create-custom-tool
- https://docs.databricks.com/aws/en/generative-ai/agent-framework/log-agent
- https://docs.databricks.com/aws/en/generative-ai/mcp/
- https://docs.databricks.com/aws/en/generative-ai/mcp/managed-mcp
- https://docs.databricks.com/aws/en/generative-ai/mcp/external-mcp
- https://docs.databricks.com/aws/en/generative-ai/mcp/custom-mcp
- https://docs.databricks.com/aws/en/genie/
- https://docs.databricks.com/aws/en/genie/conversation-api
- https://docs.databricks.com/aws/en/dev-tools/databricks-apps/
- https://docs.databricks.com/aws/en/dev-tools/databricks-apps/auth
- https://docs.databricks.com/aws/en/machine-learning/manage-model-lifecycle/
- https://learn.microsoft.com/en-us/azure/databricks/generative-ai/agent-framework/authenticate-on-behalf-of-user
- https://learn.microsoft.com/en-us/azure/databricks/agents/mcp/use-mcp-in-agents
- https://api-docs.databricks.com/python/databricks-ai-bridge/latest/databricks_mcp.html
- https://www.databricks.com/blog/agent-bricks-governed-enterprise-agent-platform
- https://www.databricks.com/blog/agent-bricks-supervisor-agent-now-ga-orchestrate-enterprise-agents
- https://docs.databricks.com/aws/en/agents/agent-framework/migrate-agent-to-apps
