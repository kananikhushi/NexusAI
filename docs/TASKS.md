# Development Roadmap & Tasks (`TASKS.md`)

## Team Roster & Collaboration Rules
- **Members (Temporary Identifiers):** `M1`, `M2`, `M3` (keep as temporary identifiers).
- **Rotational Roles (rotate every phase):**
  - **Architecture & Integration Lead:** Owns phase schemas/contracts and final integration PR.
  - **Co-Implementer & Tooling Lead:** Owns a vertical slice + shared phase tooling/config.
  - **Quality, Testing & Docs Lead:** Owns a vertical slice + automated tests + `PROGRESS.md` / `HANDOVER.md`.
- **No Domain Silos:** Every phase divides **subcomponents** across all 3 members—including all 6 Advanced AI Upgrades—so everyone writes code in ML, RAG, LangGraph, MCP, A2A, Context Engineering, Backend, Frontend, Databases, Testing, and Deployment.
- **Learning & Review Rhythm:** Hold a **2–3 hour Common Learning Session** and build a small collaborative prototype before each phase. Every PR requires local verification and review from **both** teammates, followed by a knowledge checkpoint.

---

## Roadmap (14–16 Weeks, Zero-Cost & Gradual)

| Phase | Target | Focus & Key Deliverables | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **Phase 0** *(Done)* | Week 0 | Foundation docs, `.gitignore`, `.env.example`, zero-cost & `pgvector` alignment | All 10 foundation files reviewed and verified. |
| **Phase 1A** *(In Progress)* | Week 1 | **Dataset Understanding & EDA:** Inspect Dunnhumby (8 CSVs), validate join cardinality & quality, design synthetic stock/supplier/policy schema | Shared EDA notebooks + data dictionary + join/quality report verified by all 3 members. |
| **Phase 1B** | Weeks 1–2 | **Core Platform:** Docker (`PostgreSQL`), Auth/RBAC, Alembic migrations, CSV/PDF upload & validation, React shell | Valid CSV imports; invalid/duplicate rows reported; cross-business access blocked by Pytest. |
| **Phase 2** | Weeks 3–4 | **ML & Dashboard:** Sales Forecast, Demand Forecast, RFM Segmentation, MLflow (local), SHAP, Recharts Dashboard | Dashboard totals match SQL; 3 ML models evaluated vs baselines and callable via Python. |
| **Phase 3** | Week 5 | **RAG (`pgvector`):** Enable `pgvector`, PDF extraction, chunking, local Sentence Transformers embeddings, cited Q&A, RAGAS baseline | Answers cite doc/page; abstains when evidence missing; RAGAS baseline logged. |
| **Phase 4** | Weeks 6–9 | **Multi-Agent MVP & Approval:** Evaluate/select free/local LLM (`ADR-005`), typed tools, MCP subset, LangGraph Supervisor & specialists, PDF POs, Approval Gate, sandboxed Email, Langfuse/E2E | Inventory planning completes; email blocked without approval; audit logs & critical tests pass. |
| **Phase 5** | Weeks 10–12 | **Advanced AI Part 1:** **8.1 Proactive AI** (Redis + scheduler), **8.2 A2A Protocol** (Forecast & Inventory endpoints), **8.3 Context Engineering** | Seeded shortage triggers 1 deduplicated alert; A2A forecast + failure handling verified; token budget enforced. |
| **Phase 6** | Weeks 13–16 | **Advanced AI Part 2 & Release:** **8.4 Model Routing**, **8.5 Evaluation & Self-Correction**, **8.6 Decision Simulator**, CI/CD & Final Demo | Routing accuracy/cost vs baseline verified; invalid quantities/claims corrected or escalated; simulator read-only; Docker demo reproducible. |

---

## Active Backlog: Phase 1A (Dataset Understanding & EDA)
- [x] Move all 8 Dunnhumby CSVs to `data/raw/` and verify `.gitignore` exclusion
- [x] Record `ADR-007` (Dunnhumby candidate + data engineering rules)
- [ ] Approve shared `.venv`, minimal EDA dependencies, and Day 1 plan
- [ ] **Common Exercises (All 3 Members):** CSV inspection, Pandas/NumPy basics, profiling/cleaning, missing/duplicates, dtypes/memory optimization, joins/cardinality, KPIs/plots, RFM & time-series basics
- [ ] **M1 Slice:** `transaction_data.csv` deep-dive (quantities, negative discounts, basket/line-item duplicates, `DAY`/`WEEK_NO` coverage)
- [ ] **M2 Slice:** `product.csv` + chunked `causal_data.csv` (`display`/`mailer` impact, placeholder strings, dtype optimization)
- [ ] **M3 Slice:** `hh_demographic.csv` + `campaign_*` + `coupon*` (801 vs 2,500 household coverage, RFM prototype, redemption rates)
- [ ] **Knowledge Checkpoint:** Cross-review all notebooks and verify every member can explain schemas, join cardinality, and quality findings before Phase 1B.

---

## Rotational Subcomponent Plan (Phases 1B–6)
*Every member writes code inside every component and every advanced AI upgrade:*

- **Phase 1B (Core Platform):** M1 = User/Business models + JWT Auth + Login UI | M2 = Docker Postgres + Operational migrations + Dashboard shell | M3 = CSV/PDF upload validation + Upload UI + Tenant-isolation Pytest.
- **Phase 2 (ML + Dashboard):** M1 = Sales Forecast + UI chart | M2 = Demand Forecast + local MLflow | M3 = RFM Segmentation + UI chart.
- **Phase 3 (RAG + `pgvector`):** M1 = PDF extraction + chunking + `pgvector` schema | M2 = `pgvector` retriever + citation formatter | M3 = Knowledge Base UI + RAGAS evaluation.
- **Phase 4 (Agents + MCP + Approval):** M1 = Supervisor + Forecast/Analytics nodes | M2 = Inventory/Knowledge nodes + MCP server | M3 = ReportLab PO + Approval Gate/Email + Chat UI + DeepEval/Playwright.
- **Phase 5 (8.1 Proactive, 8.2 A2A, 8.3 Context):**
  - *8.1 Proactive AI:* M1 = Anomaly/shortage detector | M2 = Redis + scheduler & deduplication | M3 = Alert DB model + Alert UI.
  - *8.2 A2A Protocol:* M1 = Forecast A2A server endpoint | M2 = Inventory A2A client + failure handling | M3 = A2A capability cards, auth & integration tests.
  - *8.3 Context Engineering:* M1 = Token budget & summarizer | M2 = Provenance & tenant-isolated assembler | M3 = Context regression tests.
- **Phase 6 (8.4 Routing, 8.5 Self-Correction, 8.6 Simulator):**
  - *8.4 Model Routing:* M1 = Rule/lightweight intent classifier | M2 = LangGraph conditional router + fallback | M3 = Routing accuracy & latency benchmark.
  - *8.5 Self-Correction:* M1 = Schema/math/permission validator | M2 = Bounded retry & escalation loop | M3 = Idempotency & fault-injection tests.
  - *8.6 Decision Simulator:* M1 = Scenario calculation engine | M2 = FastAPI read-only simulator endpoints | M3 = What-If React/Recharts UI.
