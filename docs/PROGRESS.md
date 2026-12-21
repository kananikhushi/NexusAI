# Project Progress (`PROGRESS.md`)

**Current Phase:** Phase 0 — Project Foundation & Shared Memory Setup  
**Overall Status:** Phase 0 complete and pushed to GitHub (`main`). Ready for team cloning and Phase 1A (Dataset Understanding & EDA).

---

## Milestone Tracker

| Phase | Milestone | Status | Completed Date | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 0** | Foundation & Shared Memory | Completed | 2026-12-21 | All 11 files pushed to `origin/main`; zero-cost & `pgvector` finalized. |
| **Phase 1A** | Dataset Understanding & EDA | Not Started | — | Immediate next milestone (before Auth/DB/UI). |
| **Phase 1B** | Core Platform (Postgres, Auth, Ingestion) | Not Started | — | Starts after Phase 1A EDA sign-off. |
| **Phase 2** | ML Models & Analytics Dashboard | Not Started | — | — |
| **Phase 3** | RAG & Knowledge Base (`pgvector`) | Not Started | — | `pgvector` enabled here. |
| **Phase 4** | Multi-Agent MVP, MCP & Approval | Not Started | — | Free/local LLM selected here (`ADR-005`). |
| **Phase 5** | Proactive AI, A2A & Context Eng. | Not Started | — | Redis & A2A introduced here. |
| **Phase 6** | Routing, Self-Correction, Simulator | Not Started | — | — |

---

## Evaluation & Metrics Log

*(Record baseline and updated metrics here as each phase completes.)*

### ML Metrics (Phase 2+)
| Model | Baseline | Current Metric | Target | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Sales Forecast | TBD | — | TBD after baseline | MAE, RMSE, WAPE |
| Demand Forecast | TBD | — | TBD after baseline | MAE, WAPE |
| Customer Segmentation | — | — | TBD | Silhouette score |

### RAG & Agent Metrics (Phase 3+)
| Metric | Baseline | Current | Notes |
| :--- | :--- | :--- | :--- |
| RAGAS Faithfulness / Relevance | — | — | Recorded in Phase 3 |
| Agent Task Completion / Routing | — | — | Recorded in Phase 4–6 |
| Avg Latency & Token Cost | — | — | Tracked via Langfuse |

---

## Known Issues & Blockers
- **None for Phase 1A:** LLM selection (`ADR-005`) is intentionally deferred until Phase 3/4 so Phase 1A (EDA) and Phase 1B (Core Platform) can start immediately at zero cost.
