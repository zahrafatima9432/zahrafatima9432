## Hi, I'm Zahra 👋

AI/ML Engineer based in Islamabad, focused on **GenAI, LLMs, and agentic systems**.

I build multi-agent workflows, retrieval pipelines, and the tooling around them and I care about writing code that's readable, tested, and documented well enough that someone else can pick it up.

**Currently:** AI/ML Engineer at Darkthorn Labs, working on NLP systems, scalable ML workflows, and intelligent AI pipelines.

---

### Projects

- **[secure-rag-llmops](https://github.com/zahrafatima9432/secure-rag-llmops)**: secure-rag run as a production service. Docker Compose stack, GitHub Actions CI/CD (lint → tests against real Postgres → image to GHCR → deploy over SSH), Langfuse tracing with a span per pipeline stage and per-query token cost, Prometheus/Grafana dashboards and alerts, per-user rate limits, a daily LLM budget, and Locust load tests. The README documents what broke while deploying it and how each problem was fixed.
- **[secure-rag](https://github.com/zahrafatima9432/secure-rag)**: permission-aware, multi-tenant RAG. Postgres row-level security decides which chunks a user can see *before* the LLM gets anything, and every retrieval goes into a hash-chained audit log. An adversarial sweep found 0 leaks in 856 queries, and an experiment shows how HNSW post-filtering silently drops results for restricted users.
- **[coderag](https://github.com/zahrafatima9432/coderag)**: a production style RAG system over a real codebase + docs. Structure-aware chunking (AST for Python, headers for Markdown), hybrid retrieval in pgvector (dense embeddings + Postgres full-text) fused with reciprocal rank fusion, then cross encoder reranking. Includes an evaluation that shows when hybrid retrieval beats dense-only, the gain concentrates on identifier queries (nDCG 0.62 → 0.73).
- **[semcache-router](https://github.com/zahrafatima9432/semcache-router)**: the cost-control layer in front of an LLM app: a two-tier semantic cache (exact + embedding similarity) and a router that sends easy questions to a small model and hard ones to a large one, with a live cost/latency dashboard. The benchmark shows a similarity threshold alone can't stop wrong cached answers ("Python 3.11" vs "3.12" score 0.97), so an entity guard rejects them: zero false hits at 75% savings. On held-out questions, a kNN router caught all the hard ones a keyword router missed (0% → 100% recall).
- **[code-review-crew](https://github.com/zahrafatima9432/code-review-crew)**: a multi-agent code-review system in LangGraph. A planner, three specialist agents, and a lead reviewer coordinate through shared state, with a conditional feedback loop that sends work back for another pass.
- **[mcp-toolbox](https://github.com/zahrafatima9432/mcp-toolbox)**: a from scratch Model Context Protocol server + client: a document store, web search, and calculator, plus a dual-mode client agent.
- **CoFound AI** *(final-year project, team of 3, grade A)*: a startup-development platform that takes founders from idea to business proposal, matches them with investors, and generates pitch decks, logos and outreach emails. One FastAPI backend serves a Random Forest model, RAG with embedding search, Mistral-7B and SDXL, with JWT auth, role-based access and audit logging.

---

### Tools I work with

Python · PyTorch · LangGraph · LangChain · MCP · RAG · pgvector · PostgreSQL · FastAPI · Hugging Face · Docker · GitHub Actions · Langfuse · Prometheus · Grafana

---

### Reach me

- Email: zahra.fatima9432@gmail.com
<!-- Add your LinkedIn once you're ready:
- LinkedIn: https://www.linkedin.com/in/your-handle
-->
