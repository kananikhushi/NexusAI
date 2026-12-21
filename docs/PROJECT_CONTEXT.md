# Project Context (`PROJECT_CONTEXT.md`)

## 1. Business Problem & Solution
Small and medium e-commerce/retail businesses often track sales, inventory, customers, and supplier agreements across disconnected spreadsheets and PDFs. Traditional dashboards only report historical numbers—they cannot forecast demand or execute operational tasks. Generic chatbots lack access to verified business data and cannot safely perform actions.

**NexusAI** unifies **SQL analytics**, **trained Machine Learning models**, **RAG (Retrieval-Augmented Generation)**, and **stateful multi-agent workflows** in a single web application. Business owners upload operational data and policy documents, inspect dashboards, ask natural-language questions, receive ML-backed predictions and restock recommendations, and approve actions (such as emailing a purchase order to a supplier) with full audit logging.

- **Target Domain:** Small and medium e-commerce / retail businesses.
- **Target Users:** Business owners and administrators initially (other roles later).

---

## 2. Complete Project Scope

### Core Functional Modules (SOW Section 2)
1. **Authentication & Onboarding:** Register, log in, create business profile, and enforce business-level isolation (`business_id`).
2. **Data Management:** Upload CSV/Excel/PDF; validate schemas, detect duplicates, report invalid rows, and store clean records.
3. **Analytics Dashboard:** Revenue, orders, customers, category performance, stock levels, and actual-vs-forecast trends.
4. **Forecasting (MVP):** Sales and product-level demand forecasting with error metrics (MAE, RMSE, WAPE) and uncertainty.
5. **Customer Intelligence:** RFM + K-Means customer segmentation *(MVP)*; churn prediction and product recommendations *(later)*.
6. **Inventory Intelligence:** Detect shortages/overstock; calculate restock quantities using predicted demand, lead time, and safety stock.
7. **Feedback Intelligence *(Later)*:** Sentiment classification, complaint detection, and issue summarization.
8. **Knowledge Base (RAG):** Upload policies/agreements, extract and embed text in `pgvector`, retrieve relevant passages, and answer with citations (abstain when evidence is missing).
9. **Multi-Agent Assistant:** LangGraph Supervisor + specialist agents (Analytics, Forecast, Inventory, Knowledge) + Report/Action services.
10. **Reports:** Downloadable PDF business reports and purchase order (PO) drafts.
11. **Action Automation:** Approval-gated supplier email execution with outcome logging. *(No real payments or ERP purchases.)*
12. **Monitoring & Evaluation:** Track tool calls, failures, latency, token usage, costs, and ML/RAG/agent metrics.

### Advanced AI Upgrades (SOW Section 8 — Included in Final Scope)
1. **8.1 Proactive AI Agents:** Scheduled monitoring of sales and inventory to detect anomalies or upcoming stockouts and raise deduplicated, traceable alerts with recommended actions.
2. **8.2 Agent-to-Agent (A2A) Protocol:** Expose forecasting and inventory as independent, discoverable agent services over HTTP/A2A.
3. **8.3 Context Engineering:** Assemble business identity, permissions, conversation summaries, retrieved passages, and tool outputs within token budgets and strict tenant isolation.
4. **8.4 Intelligent Model Routing:** Route simple intents to rules/lightweight classifiers, math to Python, predictions to ML models, retrieval to embeddings, and complex planning to LLMs.
5. **8.5 Agent Evaluation & Self-Correction:** Validate schemas, calculations, permissions, and evidence before returning results; retry with targeted feedback (bounded retries) or escalate to human review without duplicating external actions.
6. **8.6 Business Decision Simulation:** Interactive what-if interface for price, marketing budget, and stock changes, showing baseline comparisons and explicit assumptions (read-only; never modifies live records).

---

## 3. Data Strategy (SOW Section 4 & `ADR-007`)
- **Primary Candidate Dataset:** **Dunnhumby — The Complete Journey** (8 CSVs in `data/raw/`, subject to Phase 1A EDA validation; license verification pending).
- **Available Signals:** Transactions (`transaction_data.csv`), products (`product.csv`), household demographics (`hh_demographic.csv`), store promos (`causal_data.csv`), campaigns (`campaign_desc.csv`, `campaign_table.csv`), and coupons (`coupon.csv`, `coupon_redempt.csv`).
- **Synthetic Data (Designed After EDA):** Clearly labelled synthetic stock levels, suppliers, lead times, safety stock, and policy/agreement PDFs using matching `PRODUCT_ID` / `MANUFACTURER` keys.
- **Privacy & Integrity:** Avoid unauthorized personal data; preserve `DAY` and `WEEK_NO` without inventing fake historical dates; validate join cardinality before merging.

---

## 4. Non-Negotiable Guardrails
- **Zero-Cost Budget:** Build strictly with free, open-source, and locally runnable technologies. No paid APIs, paid subscriptions, or paid cloud infrastructure.
- **Gradual Development:** Introduce technologies only in the phase that needs them (`pgvector` in Phase 3 RAG; Redis, MLflow, Langfuse, MCP, A2A in their respective phases).
- No actual financial payments or live ERP purchases.
- External actions (sending emails) require explicit human approval and are idempotent.
- Strict multi-tenant isolation (`business_id` checked on every DB and `pgvector` query).
- Core MVP is built and verified first (Phases 1–4), then all 6 Advanced AI Upgrades are integrated and validated (Phases 5–6).
