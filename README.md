# RevenuePilot AI

RevenuePilot AI is a modular AI-powered analytics assistant designed to provide insights, forecasts, and conversational workflows for revenue teams. It combines an API-driven backend, a React + Next.js frontend, and multiple AI agent workflows to support chat, forecasting, approval flows, and integrations with Slack/Discord.

---

## 🚀 Key Features

- **Conversational AI**: Chat interface backed by agent-driven pipelines.
- **Forecasting & Insights**: Data-driven forecast generation with visualizations.
- **Approval Workflows**: Built-in approval process with Slack/Discord notifications.
- **RAG (Retrieval-Augmented Generation)**: Leverages semantic embeddings (vector DB) for context-aware responses.
- **Extensible Agent Architecture**: Multiple specialized agents (forecast, insights, validation, action, supervisor).

---

## 🧱 Repository Structure

- **backend/**: FastAPI service, agent implementations, task scheduling, and data layer.
- **frontend/**: Next.js + React UI for chat, dashboards, approvals, and insights.
- **docs/**: Design docs, integration guides, roadmap notes, and RAG tradeoffs.

---

## 🛠️ Local Setup (Development)

### Prerequisites

- Python 3.11+ (backend)
- Node.js 18+ (frontend)
- Docker & Docker Compose (optional, for full stack)

### Backend (API)

1. Create a virtual environment and install dependencies:

```bash
python -m venv .venv
.venv\Scripts\activate   # Windows
pip install -r backend/requirements.txt
```

2. Configure environment variables (copy and adjust):

```bash
copy backend\.env.example backend\.env
```

3. Run the API server:

```bash
cd backend
uvicorn api.main:app --reload
```

### Frontend (UI)

1. Install dependencies:

```bash
cd frontend
npm install
```

2. Run the dev server:

```bash
npm run dev
```

3. Open the app: http://localhost:3000

---

## 🧩 Core Concepts

### Agents
Agents encapsulate domain logic for different workflows, found in `backend/agents/`:

- `forecast_agent.py`: Forecast generation and analysis.
- `insights_agent.py`: KPI / metric insights.
- `query_agent.py`: General query handling.
- `action_agent.py`: Action execution / task automation.
- `validator_agent.py`: Input validation and guardrails.
- `supervisor.py`: Orchestrates agent coordination.

### Storage & Data

- **SQL**: `backend/data/database.py` handles persistence (likely SQLite/Postgres).
- **Embeddings**: `backend/data/schema_embeddings.py` + `vector_tools.py` manage semantic embeddings and retrieval.

### Tasks

- **Celery** (or task scheduler): `backend/tasks/` contains scheduled jobs and background workers.

---

## 🔌 Integrations

- **Slack**: `backend/api/routes/slack.py` + `backend/tasks/tools/slack_tools.py`
- **Discord**: `backend/api/routes/discord.py` + `backend/tasks/tools/discord_tools.py`
- **Email**: `backend/tasks/tools/email_tools.py`

---

## 🧪 Testing & Quality

- No explicit test suite included; add unit/integration tests under `backend/` and `frontend/` as needed.

---

## 📌 Notes

- The project includes helpers for Stripe syncing and seed data generation (see `backend/data/stripe_sync.py`, `backend/data/seed.py`).
- Review `docs/` for architecture decisions, RAG tradeoffs, and integration guides.

---

## 📖 Useful Commands

- Start backend API: `uvicorn api.main:app --reload`
- Start frontend: `npm run dev`
- Run DB migrations / seed: (custom scripts in `backend/data/`)

---

## 🎯 Next Steps

- Add tests and CI validation.
- Add environment config / secrets management.
- Expand agent workflows and improve RAG retrieval quality.
