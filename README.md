# NexusAI

**Agentic Business Intelligence & Autonomous Decision Intelligence Platform**

NexusAI helps small and medium e-commerce/retail businesses turn raw sales, inventory, and policy documents into actionable forecasts, grounded answers, and approval-gated operational workflows.

> **Current Status:** Phase 0 (Project Foundation & Shared Memory Setup). Application code has not been implemented yet.

---

## Single Source of Truth

All project knowledge is maintained in concise, non-duplicated files:

| Document | Purpose |
| :--- | :--- |
| [NexusAI_Final_Scope_of_Work.docx](NexusAI_Final_Scope_of_Work.docx) | Original approved Scope of Work (SOW) |
| [AGENTS.md](AGENTS.md) | Rules and context-loading instructions for AI coding agents |
| [docs/PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md) | Business problem, full MVP + Advanced AI scope, and data strategy |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | 6-layer system architecture, data flow, and component dependencies |
| [docs/TASKS.md](docs/TASKS.md) | 6-phase roadmap, rotational team plan, and active task slices |
| [docs/PROGRESS.md](docs/PROGRESS.md) | Milestone status, evaluation metrics log, and blockers |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Architecture Decision Records (ADRs) |
| [docs/HANDOVER.md](docs/HANDOVER.md) | Current state and session-to-session handover notes |

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, TypeScript, Tailwind CSS, Recharts |
| **Backend** | Python, FastAPI, Pydantic, SQLAlchemy, Alembic |
| **Database & Vector Store** | PostgreSQL with `pgvector` |
| **Data & ML** | Pandas, NumPy, Scikit-learn, XGBoost, Prophet, MLflow, SHAP |
| **RAG** | PyMuPDF, Sentence Transformers, `pgvector` |
| **Agents & Protocols** | LangGraph, LangChain, MCP Python SDK, A2A SDK |
| **Jobs & Cache** | Redis, APScheduler / Celery *(Phase 5+)* |
| **LLMOps & Testing** | Langfuse, DeepEval, RAGAS, Pytest, Playwright |
| **Reports & Deployment** | ReportLab, Matplotlib, Docker Compose, GitHub Actions |

---

## Planned Project Structure

```text
NexusAI/
├── .github/workflows/       # CI checks (lint, tests)
├── backend/
│   ├── app/
│   │   ├── api/             # FastAPI endpoints
│   │   ├── core/            # Config, JWT/RBAC security, DB session
│   │   ├── models/          # SQLAlchemy + pgvector models & Alembic migrations
│   │   ├── schemas/         # Pydantic contracts
│   │   ├── services/        # Business logic (ingestion, inventory, reports, email, alerts)
│   │   ├── rag/             # PDF extraction, chunking, embeddings, pgvector retriever
│   │   ├── agents/          # LangGraph state, supervisor, specialists, routing, context
│   │   ├── tools/           # Typed tools & MCP server
│   │   └── a2a/             # Independent A2A agent endpoints (Phase 5)
│   └── tests/               # Pytest unit, API, security, and eval tests
├── ml/
│   ├── notebooks/           # Shared EDA notebooks
│   ├── pipelines/           # Training & evaluation scripts
│   └── artifacts/           # Saved model binaries (gitignored)
├── frontend/
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   ├── pages/           # Dashboard, Upload, Chat, Approvals, Simulator
│   │   └── services/        # Typed API client
│   └── tests/               # Playwright E2E tests
├── data/
│   ├── raw/                 # Primary & synthetic datasets (gitignored)
│   └── sample/              # Small sample CSVs/PDFs for local testing
├── docs/                    # Shared project memory
├── .env.example             # Environment variable template
├── AGENTS.md                # AI agent instructions
└── README.md
```

---

## Team Collaboration Model

We work as a **3-member cross-functional team** with **rotational ownership**:
- **No permanent silos:** Every member writes code across ML, RAG, LangGraph, MCP, A2A, Context Engineering, Backend, Frontend, Databases, Testing, and Deployment.
- **Vertical slicing:** Tasks are split within each component rather than assigning whole domains to one person.
- **Branching:** Protected `main` branch; short-lived feature branches (`feat/p1-m1-auth`); every PR requires local verification and review from **both** other teammates.
- **Checkpoints:** Pre-phase learning sessions and weekly "explain-back" demos ensure everyone can run, debug, and explain the full app.

---

## Local Setup (Gradual & Zero-Cost)

NexusAI is built with **100% zero-cost, open-source, locally runnable** tools, introducing dependencies only in the phase that needs them:
1. **Phase 1A (Next):** Dataset Understanding & Exploratory Data Analysis (UCI Online Retail + synthetic stock/supplier/policy design).
2. **Phase 1B+:** Copy `.env.example` to `.env`, start PostgreSQL via Docker Compose, run Alembic migrations, and launch FastAPI + React.
3. **Phase 3+:** Enable `pgvector` in PostgreSQL for RAG; select free/local LLM in Phase 3/4 (`ADR-005`).

See [docs/HANDOVER.md](docs/HANDOVER.md) for the exact next steps.
