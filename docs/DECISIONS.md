# Architecture Decision Records (`DECISIONS.md`)

Log every major technical or architectural decision here so all developers and AI agents know *what* was decided and *why*.

---

### ADR-001: Use PostgreSQL with `pgvector` instead of Qdrant (Gradual Rollout)
- **Date:** 2026-12-21
- **Status:** Accepted
- **Decision:** Use PostgreSQL with the `pgvector` extension as our unified relational and vector database instead of running Qdrant separately. Start with standard PostgreSQL in Phase 1B and enable `pgvector` during Phase 3 (RAG).
- **Why:** Reduces local/Docker infrastructure complexity for a 3-person team, keeps transactional data and document embeddings in one ACID database, and simplifies `business_id` tenant filtering in SQL queries.
- **Trade-offs:** Slightly less specialized vector indexing tuning than Qdrant at massive scale, which is acceptable for SMB retail datasets.

---

### ADR-002: Rotational, Vertically Sliced Team Model
- **Date:** 2026-12-21
- **Status:** Accepted
- **Decision:** Replace fixed domain ownership (e.g., "one ML dev, one Backend dev") with rotational roles and vertical task slices across all 6 phases.
- **Why:** Ensures all three team members gain practical coding experience in ML, RAG, LangGraph, MCP, A2A, Context Engineering, Backend, Frontend, Databases, Testing, and Deployment.
- **Trade-offs:** Requires a 2–3 hour common learning session before each phase and strict PR reviews by both teammates.

---

### ADR-003: Modular Monolith First, MCP in MVP, A2A in Phase 5
- **Date:** 2026-12-21
- **Status:** Accepted
- **Decision:** Build the core MVP (Phases 1–4) as a modular FastAPI + LangGraph monolith with a small MCP server for selected tools, then split out Forecast and Inventory as independent A2A services in Phase 5.
- **Why:** Avoids premature distributed-systems overhead during MVP while still delivering full MCP and A2A interoperability in the final project.
- **Trade-offs:** Requires clean internal service interfaces in Phases 1–4 so Phase 5 extraction is straightforward.

---

### ADR-004: Mandatory Human-in-the-Loop Approval for External Actions
- **Date:** 2026-12-21
- **Status:** Accepted
- **Decision:** All external side effects (e.g., `send_email` for purchase orders) must pause at a `PENDING_APPROVAL` state and require explicit user confirmation in the UI.
- **Why:** Prevents unsafe or duplicate AI actions and satisfies SOW security/reliability requirements.
- **Trade-offs:** Adds an explicit approval state and audit-log step to the LangGraph workflow.

---

### ADR-005: Defer LLM Selection & Evaluate Free/Local Options
- **Date:** 2026-12-21
- **Status:** Deferred (Until Phase 3/4)
- **Decision:** Do not finalize an LLM provider during Phase 0. Defer selection until the RAG/Agent implementation phase.
- **Why:** Keeps early phases (EDA, DB, Auth, classical ML) completely independent of LLM APIs and avoids premature commitments.
- **Evaluation Criteria (at Phase 3/4):** Evaluate free, open-source, locally runnable models (e.g., Ollama / Hugging Face) vs. strictly zero-cost free-tier APIs, considering team hardware limits and rate/token constraints.

---

### ADR-006: Mandatory Zero-Cost & Gradual Infrastructure Policy
- **Date:** 2026-12-21
- **Status:** Accepted
- **Decision:** All development must remain 100% zero-cost (no paid APIs, no OpenAI keys, no paid subscriptions or paid hosting). Dependencies (`pgvector`, MLflow, Langfuse, MCP, Redis, A2A) are introduced only in the phase that requires them.
- **Why:** Eliminates financial barriers, avoids overengineering, and keeps the local setup lightweight for all three developers.
- **Trade-offs:** Local models may require careful prompt/context sizing (addressed by Context Engineering and Model Routing in Phases 5–6).

---

### ADR-007: Dunnhumby — The Complete Journey as Primary Dataset Candidate
- **Date:** 2026-12-21
- **Status:** Accepted (Subject to Phase 1A EDA Validation)
- **Decision:** Use **Dunnhumby — The Complete Journey** (8 CSV files in `data/raw/`, excluded from Git) as our primary transaction, product, household, and promotional dataset candidate instead of UCI Online Retail.
- **Source, Scale & Attribution:** Dunnhumby (*The Complete Journey*, household-level grocery retail dataset; license/terms verification pending before public/demo release):
  - `transaction_data.csv` (141,742,346 B | 2,595,732 rows)
  - `causal_data.csv` (695,858,427 B | 36,786,524 rows)
  - `product.csv` (6,429,896 B | 92,353 rows)
  - `coupon.csv` (2,822,804 B | 124,548 rows)
  - `campaign_table.csv` (95,874 B | 7,208 rows)
  - `coupon_redempt.csv` (54,108 B | 2,318 rows)
  - `hh_demographic.csv` (44,349 B | 801 rows)
  - `campaign_desc.csv` (540 B | 30 rows)
- **Data Engineering Rules:**
  - Preserve original `DAY` and `WEEK_NO` fields; never assign arbitrary calendar dates as real historical dates (label any future simulated dates as synthetic).
  - Do not blindly drop negative discounts, zero quantities, duplicate-looking rows, or households without demographics—investigate business meaning first.
  - Validate join keys and cardinality before merging to prevent row multiplication and inflated revenue.
  - Process `causal_data.csv` memory-efficiently via chunking, selective columns, and optimized dtypes.
