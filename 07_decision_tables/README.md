# 07_decision_tables

**`DECISION_MATRIX.md`** — 22 compact decision matrices for the Databricks Certified Generative AI Engineer Associate (March 2026). Each matrix is a table of options with four columns: USE WHEN / AVOID WHEN / KEY TRADE-OFF / EXAM CLUE. Grounded in `RESEARCH_REPORT.md` and `13_sources/research_*.md` (docs verified 2026-08-07).

The 22 matrices:

1. RAG vs fine-tuning vs prompting vs tools/structured lookup
2. Vector vs keyword vs hybrid retrieval
3. Retriever vs reranker
4. Chunking strategies (fixed / recursive / section-aware / semantic / parent-child)
5. Small vs large embedding model
6. Small vs large LLM
7. Standard vs storage-optimized Vector Search endpoints (current documented numbers)
8. Managed vs self-managed embeddings (Delta Sync index)
9. Online inference (endpoint) vs batch `ai_query()`
10. FM API pay-per-token vs provisioned throughput vs external models
11. Agent Brick vs custom agent (Agent Framework code)
12. Single-agent vs multi-agent
13. Knowledge Assistant vs Multi-Agent Supervisor vs Information Extraction
14. Agent Framework (ResponsesAgent) vs raw LangChain/LangGraph
15. Managed vs external vs custom MCP
16. Databricks Apps vs Model Serving endpoint
17. User identity (on-behalf-of) vs app/system identity authorization
18. Evaluation vs monitoring
19. Human rater vs LLM judge vs deterministic scorer
20. Ground-truth vs ground-truth-free evaluation
21. Inference tables vs MLflow tracing vs usage tables vs Agent Monitoring
22. Prompts in Git vs MLflow Prompt Registry lifecycle

Exam technique: find the scenario's one buried decisive constraint, then scan the EXAM CLUE column. Companion: `../08_exam_traps/EXAM_TRAPS.md`.
