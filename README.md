# AgentMesh

**Four AI agents that process an insurance claim together, with a policy "firewall" that decides which personal data each agent is allowed to see.**

Hackathon project (lablab.ai), built by a team of three. It runs either as a plain FastAPI pipeline for local development, or as four long-running agents that talk to each other with @mentions in a [Band](https://band.ai) chatroom.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)
![Chroma](https://img.shields.io/badge/ChromaDB-RAG-FF6F00)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![CI](https://img.shields.io/badge/GitHub_Actions-CI-2088FF?logo=githubactions&logoColor=white)

## Why it is interesting

- **Agent-to-agent workflow.** Intake, Firewall, Assessment and Payout are separate agents with their own prompts and tools. In Band mode they run as independent processes and hand work to each other in a shared chatroom.
- **Field-level data governance.** Before the Assessment agent can read a claim it must ask the Firewall for clearance. The Firewall applies `policy.yaml` rules per field and per agent role (pass, block or transform), so for example an SSN never reaches the Assessment or Payout agent.
- **Grounded decisions.** The Assessment agent retrieves policy clauses and NAIC regulation text from a Chroma vector store and cites them when it approves, denies or escalates a claim.
- **Audit trail.** Every agent decision and every firewall decision is logged and shown in the dashboard.

## Architecture

```mermaid
flowchart LR
    U[User: free-text claim] --> I[Intake agent<br/>extract fields, check policy]
    I --> A[Assessment agent<br/>RAG over policy + NAIC]
    A <-->|clearance request / filtered claim| F[Firewall agent<br/>policy.yaml rules]
    A -->|approved| P[Payout agent<br/>simulated payment]
    A -->|denied / escalated| L[(Decision log)]
    P --> L
    F --> L
    L --> D[Next.js dashboard]
```

| Layer | Tech |
|---|---|
| Agents | Python, LangChain tools, LangGraph, OpenAI-compatible chat model (default `gpt-4o-mini` via AI/ML API) |
| Agent messaging | Band SDK (WebSocket chatroom, @mentions) |
| Retrieval | ChromaDB over mock policy text and NAIC regulation excerpts |
| API | FastAPI, SQLAlchemy (async, SQLite in dev), Pydantic |
| Frontend | Next.js, React, Tailwind (claims chat, dashboard, firewall log, policy pages) |
| Quality | pytest (unit + e2e), Ruff, pre-commit, GitHub Actions CI, Vercel deploy for the frontend |

## Project layout

- `backend/agents/` - one folder per agent (`intake`, `firewall`, `assessment`, `payout`), each with a `band_runner.py`
- `backend/agents/pipeline.py` - the same four steps as one synchronous pipeline for the REST API
- `backend/agents/firewall/policy.yaml` - per-field, per-role data rules
- `backend/data/` - mock policies, policy text and NAIC excerpts used for RAG
- `backend/tests/` - unit tests (firewall, assessment, intake tools, schemas) and an end-to-end pipeline test
- `frontend/` - Next.js dashboard
- `docs/` - architecture and workflow notes

## Team

- Faizan Munsaf: repo and backend setup, wiring the agents into Band (agent runners and configuration), the policy guidelines page, CI/CD and the Vercel deployment
- Zeineb Romdhana: the original claim agents (intake, firewall, assessment, payout), RAG data and the end-to-end Band orchestration fixes
- Asawer Ayesha: the dashboard UI (claims chat, dashboard, firewall logs, policy reference)

## Status

Hackathon demo. Policies, claimants and payments are mock data; Payout only simulates a payment.

## Agents and responsibilities

- Intake — Extracts structured claim fields from free-text reports, validates policy existence and status, and forwards the structured claim to the pipeline or posts to `@assessment` in Band.
- Firewall — Field-level governance: applies `policy.yaml` rules to block, transform, or annotate sensitive fields. Processes clearance requests and returns a filtered claim + decisions.
- Assessment — Performs RAG lookups and coverage analysis, requests clearance from the Firewall before touching sensitive data, and decides to approve/deny/escalate.
- Payout — Simulates payment processing after a claim is approved by Assessment.

## Band mode interaction (step-by-step)

1. Register four agents on the Band dashboard: `intake`, `firewall`, `assessment`, `payout`.
2. Add all four agents to the same Band chatroom.
3. User posts a free-text claim addressed to `@intake`.
4. `intake` extracts fields (claimant, policy number, date, coverage type, amount, description), validates the policy, and posts/forwards a structured claim to `@assessment`.
5. `assessment` asks `@firewall` for clearance by sending a JSON clearance request (role + claim).
6. `firewall` responds with a filtered claim and a `decisions` list describing any blocking/transformations.
7. `assessment` runs RAG lookups, makes a decision, and if approved, `payout` simulates payment.
8. All agent actions are logged in the decision audit and firewall logs.

## Local API mode

- Use the synchronous pipeline for development and tests; the backend handles Intake → Firewall → Assessment → Payout within HTTP request flows.

## Mock policies (available now)

These are the policy IDs you can use in sample claims (file: `backend/data/mock_policies.json`):

- NVC-10001 — holder: Jane Doe — coverages: collision, liability — active
- NVC-10002 — holder: John Smith — coverages: collision, medical, theft — active
- NVC-10003 — holder: Maria Garcia — coverages: collision, liability, medical — active
- NVC-10004 — holder: Bob Wilson — coverages: collision — INACTIVE
- NVC-10005 — holder: Alice Chen — coverages: theft, liability — active

## Files & logs

- Agent config: `backend/agent_config.yaml` — add `agent_id` and `api_key` for each agent.
- Start all agents: `backend/scripts/start_agents.py`.
- RAG ingestion: `backend/scripts/ingest_rag.py`.
- Decision audit: `decision_log/audit_log.json`.
- Firewall decisions: `logs/decisions.jsonl`.

## Quick start (development)

1. Backend (local pipeline):

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python scripts/ingest_rag.py
uvicorn main:app --reload
```

2. Frontend:

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

3. Band agents (demo): copy config and start agents from `backend`:

```bash
cd backend
cp agent_config.yaml.example agent_config.yaml
cp .env.example .env
# edit backend/agent_config.yaml to add agent IDs and keys
python scripts/start_agents.py
```

Start a single agent (example — Intake):
```bash
cd backend
python -m agents.intake.band_runner
```

## Sample claim (post to Band chat addressed to `@intake`)

@intake Hi, I'm Jane Doe, policy NVC-10001. On January 15 2026 I was rear-ended at a red light on Main Street Austin by an uninsured driver. My 2022 Toyota Camry has significant bumper damage. Filing a collision claim for $4,800. Police report APD-2026-0042.

## Vercel (frontend) for monorepo

Add a `vercel.json` at the repo root to map the Next.js frontend. See the included `vercel.json` for a minimal monorepo mapping. Note: Vercel is ideal for the frontend — the FastAPI backend is typically hosted on a platform that supports long-running processes (Render, Railway, Fly, etc.) and proxied via rewrites.

## Common troubleshooting

- `401/403` or `API key not linked to a user or agent`: ensure `agent_id` and `api_key` in `backend/agent_config.yaml` are a matching, active pair copied from the Band dashboard. Runners call `load_dotenv()` so check for environment overrides in `.env`.
- WebSocket blocked: confirm network allows `wss://app.band.ai`.

## Testing

```bash
cd backend
.venv\Scripts\python.exe -m pytest -v
cd frontend
npm test
```

