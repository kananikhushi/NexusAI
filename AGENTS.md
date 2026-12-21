# AI Coding Agent Instructions (`AGENTS.md`)

This file provides shared rules for all AI coding agents assisting the 3-member NexusAI team. Follow these instructions in every session so work stays consistent across developers and tools.

---

## 1. Required Context Loading
Before proposing or writing code, read:
1. [docs/PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md) — Scope, features, and guardrails.
2. [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Layers, `pgvector` data model, and component boundaries.
3. [docs/DECISIONS.md](docs/DECISIONS.md) — Approved technical choices (ADRs).
4. [docs/TASKS.md](docs/TASKS.md) & [docs/HANDOVER.md](docs/HANDOVER.md) — Active phase, assigned slices, and current state.

The original SOW ([NexusAI_Final_Scope_of_Work.docx](NexusAI_Final_Scope_of_Work.docx)) plus `docs/DECISIONS.md` are the single source of truth.

---

## 2. Non-Negotiable Architectural & Scope Rules
- **Zero-Cost Constraint:** NexusAI must be built with a **zero-cost budget**. Never introduce paid APIs, OpenAI API keys, paid subscriptions, or paid cloud infrastructure. Prioritize free, open-source, and locally runnable technologies.
- **Gradual Development:** Introduce technologies only when required by the active phase (`pgvector` in the RAG phase; MLflow in ML; MCP/Langfuse in Agents; Redis and A2A in Phase 5). Avoid premature setup and overengineering.
- **Vector Store:** Use **PostgreSQL with `pgvector`** for both relational data and vector embeddings (enabled in the RAG phase). Do **not** introduce Qdrant or another vector database.
- **Scope Integrity:** Do not drop or silently alter SOW features (core MVP or any of the 6 Section 8 advanced upgrades). If a requirement is ambiguous, ask the team before assuming.
- **Human-in-the-Loop Safety:** External actions (e.g., `send_email`, purchase orders) must **never** execute without explicit user approval recorded in the backend. Never implement real payment processing.
- **Tenant Isolation:** Every database query and `pgvector` similarity search must filter by `business_id`. Never leak data across businesses.
- **Deferred LLM Selection (`ADR-005`):** Do not lock in or wire a paid LLM provider early. LLM selection is deferred to the RAG/Agent implementation phase, where free/local models and hardware limits will be evaluated.

---

## 3. Engineering & Code Quality Standards
- **Keep it simple & beginner-friendly:** Prefer clear, readable Python (FastAPI, Pydantic, type hints) and TypeScript (React, Tailwind). Avoid premature abstractions or overengineering.
- **No blind bulk generation:** Explain key concepts, data flow, and trade-offs *before* generating code. Keep changes small and focused on the active task slice.
- **Consistent conventions:**
  - Backend: FastAPI routers in `backend/app/api/`, business logic in `services/`, Pydantic schemas in `schemas/`, SQLAlchemy models in `models/`.
  - Tests: Every new endpoint, ML pipeline, RAG retriever, or agent tool must include Pytest coverage.
- **Preserve existing comments and unrelated code:** Only edit files relevant to the current task slice.

---

## 4. Team Learning & Collaboration Rules
- **No domain silos:** All three members must learn and code across every layer. When assisting one member, explain *how* the code connects to neighboring components.
- **Small PRs:** Help the developer keep changes within their vertical slice to avoid merge conflicts.

---

## 5. Documentation Hygiene
Keep shared memory accurate without duplicating content:
- Update [docs/TASKS.md](docs/TASKS.md) when starting or completing a task.
- Update [docs/PROGRESS.md](docs/PROGRESS.md) when a milestone or evaluation metric is recorded.
- Add an ADR to [docs/DECISIONS.md](docs/DECISIONS.md) when a technical choice is made.
- Update [docs/HANDOVER.md](docs/HANDOVER.md) at the end of a session with exact next steps.
