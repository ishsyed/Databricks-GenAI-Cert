# Domain 4 — Assembling & Deploying Applications (22% of the exam, ~10 of 45 questions)

The "ship it" domain, and the one with the most product surface that did not exist on the
2024 exam: storage-optimized Vector Search, MCP, Databricks Apps, the MLflow Prompt Registry,
Lakebase, and the `resources=`/`AuthPolicy` authentication model. Domain 3 asked *what to
build*; Domain 4 asks *how to package it, where to serve it, how it authenticates, and how it
gets promoted and rolled back*. Three of the ten official sample questions (Q7 prompt CI/CD,
Q8 Apps auth, Q9 MCP) plus the hardest one (Q6 Vector Search configuration) live here —
almost half the published samples sit in this 22% domain. Treat it as the second-highest-ROI
folder after Domain 3.

## Objectives covered (Section 4 of the March 2026 exam guide — 14 objectives)

| # | Objective | Where taught |
|---|---|---|
| 4.1 | Create a pyfunc model chain with pre- and post-processing | `concepts.md` §1 |
| 4.2 | Control access to resources from model serving endpoints | `concepts.md` §5 |
| 4.3 | Code a simple chain (recognition level) | `concepts.md` §1–2 |
| 4.4 | Identify the elements needed to package a RAG app (flavor, embedding model, retriever, dependencies, input example, signature) | `concepts.md` §2 |
| 4.5 | Register a model to Unity Catalog via MLflow | `concepts.md` §3 |
| 4.6 | Create and query a Vector Search index | `concepts.md` §6 |
| 4.7 | Serve applications on Foundation Model APIs | `concepts.md` §4 |
| 4.8 | Mosaic AI Vector Search concepts (endpoints, indexes, sync, embeddings) | `concepts.md` §6 |
| 4.9 | Batch inference with `ai_query()` | `concepts.md` §7 |
| 4.10 | Configure vector search by embedding count, update frequency, latency, cost | `concepts.md` §6.5 + `decision_guide.md` |
| 4.11 | Choose a persistent datastore for memory / structured state | `concepts.md` §8 |
| 4.12 | CI/CD best practices (index updates, prompt promotion, component testing) | `concepts.md` §9–10 |
| 4.13 | Integrate managed, external, and custom MCP servers | `concepts.md` §11 |
| 4.14 | Prompt version control + lifecycle; interactive UI selection (Apps, Slack, Teams) | `concepts.md` §10, §12 |

The two ideas that organize everything in this folder:

1. **Every accuracy/scale lever has a place where its cost lands** — upfront (fine-tuned
   embeddings), query time (hybrid, reranking, storage-optimized latency), or freshness
   (triggered sync). Official Q6 is entirely this idea. It lives in `decision_guide.md` §1.
2. **Credentials never live in code, config files, or browsers.** Every correct answer in
   this domain routes auth through a managed mechanism: `resources=` at log time,
   `AuthPolicy` for on-behalf-of-user, app service principals, UC HTTP connections for
   external MCP, Databricks Secrets. Every question with a security flavor includes one
   "credential in the client / hardcoded key" trap — it is always wrong.

## Files in this folder

| File | What it is | When to use it |
|---|---|---|
| `concepts.md` | Full teaching material, CONCEPT → INTUITION → REAL SYSTEM → DATABRICKS IMPLEMENTATION → TRADE-OFF → EXAM SCENARIO → WHY OTHERS ARE WRONG for all 12 topic clusters | First pass + any weak area |
| `decision_guide.md` | The decision matrices: standard vs storage-optimized, sync modes, FMAPI tiers, memory stores, MCP tiers, UI layers, auth mechanisms, prompt lifecycle | Second pass; re-read the night before |
| `exam_scenarios.md` | Worked multi-constraint scenarios in exam voice, including a full re-derivation of official Q6 | After concepts, before questions |
| `practice_questions.md` | Active-recall block: 10 rapid-fire + 5 scenario + 3 A-vs-B + 3 why-is-this-wrong + 1 architecture (answers below the separator) | Self-test; redo any miss 48h later |
| `cheatsheet.md` | One page. Numbers + decision rules only | Final 24 hours |

## How Domain 4 questions are written (from the official samples)

- The decisive constraint is a *resource-cost location*: "latency is their most critical
  metric" (Q6), "without exposing long-lived tokens" (Q8), "minimize maintenance
  overhead" (Q9), "version history and rollback" (Q7). Find that phrase; it kills 2–3
  options immediately.
- Distractors are real Databricks features whose cost lands in the forbidden place —
  reranking under a latency budget, storage-optimized under a QPS requirement, Git files
  where runtime rollback is required, a custom MCP server where a managed one exists.
- "Least maintenance / no code / managed available" ⇒ the managed capability wins.
  "Overwrite" in any lifecycle option ⇒ that option loses (no rollback).
- Any option that puts a PAT, API key, or password in browser JS, agent code, notebook
  text, or a config file is wrong. Always.

## Depth budget for this domain

- [MUST KNOW] — the standard vs storage-optimized matrix with current numbers; Delta Sync
  vs Direct Vector Access; managed vs self-managed embeddings; continuous vs triggered;
  `resources=` at log time + `AuthPolicy` OBO; UC registry aliases and `models:/name@alias`;
  pay-per-token vs provisioned throughput vs external models; `ai_query()` for batch; Prompt
  Registry versions+aliases; managed/external/custom MCP tiering; Apps identity model
  (app SP vs on-behalf-of user, `x-forwarded-access-token`); Lakebase for conversational state.
- [SHOULD KNOW] — pyfunc `PythonModel` shape (`load_context`/`predict`), signatures and
  input examples, RAG packaging element list; filter-syntax split (dict vs SQL string);
  built-in reranker behavior/limits; hybrid search mechanics (BM25 + RRF); CI/CD stage
  gating with `mlflow.genai.evaluate` as the gate; inference-table/Review-App side effects
  of `agents.deploy()`.
- [NICE TO KNOW] — VSU billing mechanics, 50-indexes-per-endpoint consolidation, route
  optimization, exact hybrid/ANN result caps, managed agent memory beta privileges.
- [OUT OF SCOPE] — post-exam renames ("AI Search", Genie One, agents-on-Apps AgentServer)
  beyond recognizing them as the same products; Kubernetes/infra internals; OSS MLflow
  server administration.

Target 8+/10 here. Combined with Domain 3, these two folders decide the exam.
