# Project Progress (`PROGRESS.md`)

**Current Phase:** Phase 1A — Dataset Understanding & EDA (Day 1)  
**Overall Status:** Phase 0 complete on `origin/main`. Dunnhumby (8 CSVs, ~808 MB) verified in `data/raw/` and ignored by Git; awaiting approval of Phase 1A environment & Day 1 plan.

---

## Milestone Tracker

| Phase | Milestone | Status | Completed Date | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 0** | Foundation & Shared Memory | Completed | 2026-12-21 | All 11 files pushed to `origin/main`; zero-cost & `pgvector` finalized. |
| **Phase 1A** | Dataset Understanding & EDA | In Progress | — | `ADR-007` recorded; 8 Dunnhumby CSVs verified in `data/raw/`. |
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
