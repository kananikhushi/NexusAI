# System Architecture (`ARCHITECTURE.md`)

## 1. High-Level Design
NexusAI follows a **6-layer modular architecture** built **gradually** on a **zero-cost, local-first stack**. We start with Dataset EDA, then build a clean modular monolith (Phases 1B–4), introducing `pgvector`, MLflow, MCP, Langfuse, Redis, and two independent **A2A** agent services only in the phases that need them.

| Layer | Components & Technologies (With Phase Introduced) |
| :--- | :--- |
| **1. Presentation** | React, TypeScript, Tailwind CSS, Recharts *(Phase 1B+)* |
| **2. Application** | FastAPI, Pydantic, JWT/RBAC, CSV/PDF ingestion, deterministic inventory math, ReportLab PDFs, sandboxed approval-gated email *(Phase 1B+)* |
| **3. Orchestration** | LangGraph Supervisor + Specialist Agents (Analytics, Forecast, Inventory, Knowledge), free/local LLM *(Phase 4)*; Context Engineering, Model Routing, Self-Correction *(Phases 5–6)* |
| **4. Tools & Interop** | Typed Python tools *(Phase 4)*, MCP Python SDK *(Phase 4)*, A2A SDK *(Phase 5)* |
| **5. Data & Artifacts** | **PostgreSQL** *(Phase 1B)* + **`pgvector`** *(Phase 3 RAG)*; local model artifacts + MLflow *(Phase 2)*; Redis *(Phase 5+ cache & job broker)* |
| **6. Cross-Cutting** | `business_id` tenant isolation, human approval gate, Pytest *(Phase 1B+)*; RAGAS *(Phase 3)*; Langfuse & DeepEval *(Phase 4+)*; Playwright *(Phase 4+)* |

---

## 2. End-to-End Data Flow

### A. Onboarding & Ingestion
1. User registers and creates a business profile (`business_id`).
2. User uploads CSV/Excel transactions → FastAPI validates schemas, detects duplicates, reports invalid rows, and stores clean records in **PostgreSQL**.
3. User uploads policy/supplier PDFs → PyMuPDF extracts text → chunked and embedded via Sentence Transformers → stored in **PostgreSQL (`pgvector`)** with `business_id` and `document_id` metadata.

### B. Offline ML Pipeline
1. Training script reads clean historical data from PostgreSQL.
2. Engineers lag/seasonal features (forecasting) and RFM features (segmentation).
3. Trains & evaluates models against baselines using time-based splits; logs metrics in MLflow and saves versioned artifacts + SHAP explainers.
4. Exposes inference as typed backend functions (never retrained per user query).

### C. Interactive Multi-Agent & Approval Workflow
1. User submits a request (e.g., *"Predict next month's demand, find restock needs, draft a PO, and email the supplier after approval"*).
2. FastAPI authenticates JWT, attaches `business_id`, and invokes the **LangGraph Supervisor**.
3. Context Engineering assembles relevant history/state within token budgets; Model Routing selects the right execution path (rules / ML / RAG / LLM).
4. Specialist agents call typed tools (or MCP / A2A services):
   - **Forecast Agent** → runs ML demand model.
   - **Inventory Agent** → checks PostgreSQL stock + runs deterministic restock math.
   - **Knowledge Agent** → queries `pgvector` for supplier terms & lead times with citations.
5. **Self-Correction** validates schemas, quantities, permissions, and citations.
6. Backend generates a PDF PO draft and pauses at **`PENDING_APPROVAL`**.
7. User reviews exact recipient, items, and quantities in the UI and clicks Approve or Reject.
8. Only on approval does FastAPI execute `send_email()` (sandboxed) and write the result to `audit_logs`.

---

## 3. Component Communication & Dependencies

- **Frontend ↔ Backend:** JSON over REST/HTTP with JWT Bearer authentication.
- **Backend ↔ PostgreSQL + `pgvector`:** SQLAlchemy ORM + `pgvector` SQLAlchemy extension. Every query filters by `business_id`.
- **LangGraph ↔ Tools:** Direct typed Python calls; selected tools exposed via **MCP Server** (`mcp` Python SDK).
- **A2A Services (Phase 5):** Inventory service discovers and calls Forecast service via **A2A HTTP + Pydantic** contracts with failure handling.
- **Proactive Jobs (Phase 5):** APScheduler / Celery Beat + Redis periodically check sales/stock thresholds and write deduplicated alerts to PostgreSQL.

### Dependency Chain
`PostgreSQL (pgvector) & Auth` → `Data Ingestion` → `ML Pipelines & RAG Retriever` → `Typed Tools & LangGraph Agents` → `Approval Gate & Reporting` → `Proactive Jobs, A2A, Context, Routing, Self-Correction, Simulator`

---

## 4. Core Data Model Overview (PostgreSQL + `pgvector`)
- **Identity & Tenancy:** `businesses`, `users` (role, `business_id`)
- **Operations:** `products`, `sales`, `inventory`, `suppliers`
- **RAG (`pgvector`):** `documents`, `document_chunks` (`id`, `business_id`, `document_id`, `page_number`, `content`, `embedding vector(...)`)
- **Workflow & Governance:** `workflow_runs`, `approvals`, `alerts`, `audit_logs`
