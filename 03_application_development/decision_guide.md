# Domain 3 — Decision Guide

The tables that turn Domain 3 questions into lookups. Each row: USE WHEN / AVOID WHEN /
KEY TRADE-OFF / EXAM CLUE.

---

## 1. Framework vs plain SDK vs managed (the build-tier ladder)

| Tier | USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|---|
| Plain SDK call (openai client / WorkspaceClient) | Single prompt → single completion; no tools, retrieval, or swapping | Any composition, retrieval, or dynamic tool use | Zero abstraction tax vs hand-rolled everything | "simple", "one call", "no additional dependencies" |
| LangChain chain (LCEL) | Fixed, enumerable step sequence (prompt → retrieve → LLM → parse) | Steps vary per request | Deterministic + debuggable vs can't branch on model decisions | "same steps every time", "pipeline" |
| Tool-calling agent (LangChain/LangGraph) | Model must *decide* which tool(s)/steps per request; cycles, state | A fixed chain would do — agent adds latency + nondeterminism | Flexibility vs predictability/cost | "depending on the question", "may need to look up" |
| Agent Bricks (declarative) | Task matches a named Brick (doc Q&A, doc→table extraction, orchestration, text specialization) | Custom logic/tools/orchestration needed | No code + auto-optimized vs bounded flexibility | "least code / least maintenance / no ML engineers" |

**Component picker:** parameterize text → PromptTemplate · fetch chunks → Retriever ·
model-chooses-function → Tool · machine-readable output → structured output/parser ·
compose fixed steps → LCEL `|`.

## 2. Model selection — attribute → keyword map

Constraints filter first (license, context, modality, deployment boundary, latency SLO);
then pick the **smallest/cheapest survivor** that clears the quality bar.

| Scenario says | Decisive attribute | Answer direction |
|---|---|---|
| "interactive / customer-facing / real-time" | Latency | Smaller model; priority/provisioned serving |
| "millions of rows / nightly batch / high QPS" | Throughput + cost | Small model, `ai_query` batch, provisioned throughput |
| "entire contract in one prompt" | Context window | Long-context model (only then) |
| "multi-step reasoning / plans tool calls" | Reasoning | Larger/reasoning-class model |
| "must return JSON / drives an agent" | Tool-calling & structured-output support | Model documented to support them (check model card) |
| "commercial use / modify / self-host" | Licensing | Read the license on the model card |
| "data cannot leave / VPC-only / fine-tune it" | Deployment constraint | Open weights on provisioned throughput; not external APIs |
| "screenshots / images in input" | Multimodality | Multimodal model — eliminates text-only options |
| "cost-sensitive at scale" | Size/cost | **Smallest sufficient** — never the flagship |
| "which candidate won?" + metrics table | Experiment metrics | Satisfy stated constraints first, then max the stated priority metric |

Model card gives: intended task, context length, params, **license**, benchmarks,
limitations. Experiment metrics beat benchmarks: *your* eval set > public leaderboard.

## 3. Embedding model — the four-step check (official Q4)

1. **Max chunk tokens?** (from the chunking strategy)
2. **Eliminate** every model with context length < chunk size (silent truncation).
3. **Stated priority?** cost/latency (default) → **smallest surviving model, fewest
   dims**. Quality explicitly prioritized → bigger model/dims justified.
4. **Never** confuse the axes: dims/model size = storage + latency per query; chunk
   count = chunking (size ↑ / overlap ↓ ⇒ count ↓). Changing the embedding model never
   changes record count.

| USE | AVOID | TRADE-OFF | CLUE |
|---|---|---|---|
| Smallest model, ctx ≥ chunk | Big ctx "for headroom" | Every unused dim/GB is paid on every query forever | "cost and latency are more important than quality" |
| Longer-ctx encoder | When chunks are short | Model size grows with ctx | chunk tokens > model ctx (truncation) |
| Fine-tuned custom embeddings | Off-the-shelf good enough | Upfront training cost, **zero query-time latency cost** | "accuracy without harming latency; upfront cost acceptable" (Q6) |

## 4. Guardrail layer picker

| Threat / requirement | Layer (answer) | NOT the answer |
|---|---|---|
| PII must not appear in responses; service must continue | AI Gateway PII **Mask** (output) | System-prompt plea; regex post-processor |
| PII must never be processed at all | AI Gateway PII **Block** (input) | Mask (it still processes) |
| Harmful/toxic content | Gateway **Safety** filter (+ Safety scorer in monitoring) | Prompt-only rules |
| Prompt injection / jailbreaks | Contain: input validation + tool restriction + output validation + secrets out of prompts | "Strengthen the system prompt" alone |
| Agent must not do X | **Don't give it the tool**; UC EXECUTE grants; least-privilege resources/scopes | Instructing it not to |
| Output must be machine-safe | **Structured output** (schema-constrained) | Free text + regex parse |
| Abuse / cost blowout | AI Gateway rate limits (QPM/TPM per user/group/endpoint) | Bigger budget |

Rule: hard requirements ("guarantee", "must never") need **platform-enforced** layers
(gateway, permissions, schema); prompts are soft steering only.

## 5. Agent authoring & deployment path

| Decision | Current answer | Stale-stack trap |
|---|---|---|
| Authoring interface | **ResponsesAgent** (`predict`/`predict_stream`) | ChatModel (deprecated), ChatAgent (previous gen) |
| Logging | `mlflow.pyfunc.log_model(python_model="agent.py", resources=[...])` — models-from-code | Pickling the agent object; no resources declared |
| Endpoint auth to index/LLM/Genie | Declare `resources` at log time → automatic short-lived creds | PAT in env/code — always wrong |
| Per-user data enforcement | `AuthPolicy` (system+user) + `ModelServingUserCredentials` inside `predict` | App/SP identity for everything; creds in `__init__` |
| Deploy | UC register → `databricks.agents.deploy(name, version)` → endpoint + Review App + inference tables + tracing | Manual endpoint w/o agent extras; Apps/AgentServer (post-exam) |
| Evaluate | `mlflow.genai.evaluate(data, predict_fn, scorers)` | `mlflow.evaluate(model_type="databricks-agent")`, `@metric` |
| Trace | `mlflow.langchain.autolog()` / `@mlflow.trace` | print-debugging; custom logging tables |

## 6. Evaluation vs monitoring litmus

| Signal in question | Phase | Tooling |
|---|---|---|
| Curated test set, ground truth, "before deploying", compare candidates, CI gate | **Evaluation** | `mlflow.genai.evaluate` + scorers (incl. Correctness/RetrievalSufficiency — they need expectations) |
| Live traffic, sampled, drift, alerts, "already deployed" | **Monitoring** | Registered scorers `.register().start(ScorerSamplingConfig(sample_rate=...))`; inference tables for payloads |
| Prod failures should improve tests | The loop | `mlflow.search_traces` → `dataset.merge_records` |

Ground-truth judges never run on live traffic (no expectations). Same scorer classes span
both phases — that reuse is a correct-answer feature, not a trick.

## 7. Single agent vs multi-agent vs Genie

| USE WHEN | AVOID WHEN | KEY TRADE-OFF | EXAM CLUE |
|---|---|---|---|
| **Single agent, multiple tools**: one domain, handful of tools, no routing between skill-sets | Distinct domains/permissions/teams | Simple, cheap, one failure surface vs limited specialization | "also needs to call one lookup function" — that's a tool, not an agent |
| **Multi-agent supervisor**: genuinely distinct domains (docs vs tables vs actions), existing agent endpoints to compose, per-domain permissions | One domain would do — supervisor adds hops, cost, misrouting bugs | Isolation + ownership vs latency + complexity | "structured AND unstructured", "compose existing agents" |
| **Managed (Agent Bricks Supervisor)** | Custom routing logic required | No-code, ≤50 subagents, users need permission on each subagent | "least maintenance" |
| **Custom (LangGraph + GenieAgent)** | Managed covers it | Full control vs your code to own | "custom orchestration logic" |

**Genie rule:** questions answered by *numbers in governed tables* → Genie space
(Conversation API: start-conversation → **poll** message status → fetch query-result;
async, context-keeping, OAuth U2M/M2M). Vector-searching exported table data is always
wrong. Docs/knowledge → RAG/Knowledge Assistant. Both → supervisor with both specialists.

## 8. Prompt-fix ladder (baseline → desired)

Cheapest fix first: 1) sharpen instruction (explicit format/length/voice) → 2) add
few-shot examples (format/edge-case gaps) → 3) augment context (missing facts: inject
fields/lookups/RAG) → 4) structured output (machine-readable contract) → 5) decoding
params (variance) → 6) bigger model (capability ceiling) → 7) fine-tune (durable
style/domain at volume — never for volatile facts).
Exam clue: "wrong format" → 1–2 · "doesn't know X" → 3 · "invalid JSON" → 4 ·
"inconsistent" → 5 · "can't follow multi-step logic" → 6 · "10M calls/day, long few-shot
prompt" → 7.
