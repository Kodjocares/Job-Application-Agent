# 🤖 Job Application Agent

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-0.2-FF6B35?style=flat)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

An autonomous, **human-in-the-loop** job application agent powered by LangGraph. It scrapes LinkedIn, Indeed Finland, and TE-palvelut, matches listings to your CV using Claude, auto-fills applications with Playwright, tracks submissions in a PostgreSQL dashboard, and sends follow-up emails via Gmail MCP — all with a mandatory approval step before anything is submitted.

---

## ✨ Features

| Feature | Details |
|---|---|
| **Multi-board scraping** | LinkedIn, Indeed FI, TE-palvelut via Playwright |
| **CV-to-job matching** | Claude semantic scoring (0–100) with skill gap analysis |
| **Cover letter generation** | Tailored per-job, Nordic-culture-aware tone |
| **Human-in-the-loop** | LangGraph `interrupt_before` hard-stops before submission |
| **Playwright auto-fill** | Form detection + fill for common application fields |
| **Follow-up emails** | Gmail MCP integration, auto-drafted after N days |
| **PostgreSQL persistence** | Full state via LangGraph checkpointer + SQLAlchemy models |
| **React dashboard** | Live pipeline view, approval UI, agent log stream |

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    React Dashboard                       │
│         (Pipeline · Approvals · Logs · CV Upload)        │
└────────────────────────┬────────────────────────────────┘
                         │ REST
┌────────────────────────▼────────────────────────────────┐
│                   FastAPI Server                         │
│            /agent/start  /agent/approve                  │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│              LangGraph Agent Pipeline                    │
│                                                          │
│  scrape_jobs → match_jobs_to_cv → fill_application       │
│       │                                                  │
│  ⏸ human_approval (interrupt)                            │
│       │                                                  │
│  submit_application → send_follow_up                     │
└──────────┬──────────────────────────┬───────────────────┘
           │                          │
    ┌──────▼──────┐          ┌────────▼────────┐
    │ PostgreSQL  │          │  Gmail MCP      │
    │ Checkpointer│          │  (follow-ups)   │
    └─────────────┘          └─────────────────┘
```

---

## 📁 Project Structure

```
jobagent/
├── backend/
│   ├── agents/
│   │   └── agent.py          # LangGraph graph + state + tools
│   ├── scrapers/
│   │   ├── __init__.py
│   │   ├── linkedin.py       # Playwright LinkedIn scraper
│   │   ├── indeed.py         # Playwright Indeed FI scraper
│   │   └── te_palvelut.py    # TE-palvelut public API
│   ├── db/
│   │   ├── models.py         # SQLAlchemy models
│   │   └── crud.py           # DB helpers
│   ├── services/
│   │   ├── cv_parser.py      # PDF → structured JSON via Claude
│   │   └── gmail_service.py  # Gmail MCP wrapper
│   ├── api/
│   │   └── routes.py         # FastAPI route handlers
│   └── main.py               # App entry point
├── frontend/
│   ├── src/
│   │   ├── App.jsx           # Root component
│   │   ├── components/       # Dashboard, Pipeline, Scan, Logs
│   │   └── hooks/            # useAgent, useJobs
│   ├── package.json
│   └── vite.config.js
├── docs/
│   └── architecture.md
├── .env.example
├── .gitignore
├── docker-compose.yml
├── Dockerfile
└── requirements.txt
```

---

## 🚀 Quick Start

### 1. Clone & configure

```bash
git clone https://github.com/Kodjocares/job-application-agent.git
cd job-application-agent
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY
```

### 2. Start with Docker Compose

```bash
docker-compose up -d
```

This starts PostgreSQL and the FastAPI backend on `:8000`.

### 3. Run the frontend

```bash
cd frontend
npm install
npm run dev        # → http://localhost:5173
```

### 4. Install Playwright browsers (first run)

```bash
playwright install chromium
```

---

## ⚙️ Environment Variables

See `.env.example` for all variables. The only required one is:

```
ANTHROPIC_API_KEY=sk-ant-...
```

---

## 🔄 Agent Pipeline

1. **Scrape** — Playwright hits LinkedIn, Indeed, TE-palvelut with polite delays and anti-detection headers
2. **Match** — Claude scores each listing 0–100 against your CV with skill gap analysis
3. **Fill** — Claude generates a tailored cover letter + pre-fills common form fields
4. **⏸ Pause** — LangGraph interrupts at `human_approval` node, saves full state to PostgreSQL
5. **Review** — You approve/reject in the dashboard (or via `POST /agent/approve`)
6. **Submit** — Playwright navigates to each approved job URL and submits
7. **Follow-up** — After N days, Gmail MCP sends a polite follow-up to the recruiter

---

## 📡 API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/agent/start` | Start a new scrape + match run |
| `POST` | `/agent/approve` | Resume after human approval |
| `GET`  | `/agent/state/{thread_id}` | Poll current pipeline state |
| `GET`  | `/dashboard/stats` | Aggregated application stats |
| `GET`  | `/dashboard/pending` | Jobs awaiting approval |
| `POST` | `/cv/parse` | Upload PDF CV → structured JSON |
| `POST` | `/agent/follow-up/{thread_id}` | Trigger follow-up emails |

---

## 🔐 Security Notes

- **Never commit your `.env` file** — it's in `.gitignore`
- The agent hard-stops before any form submission — nothing is sent without your approval
- Playwright runs headless; screenshots are saved per submission for audit trails
- Rate limiting and polite crawl delays are built into all scrapers

---

## 🛠 Tech Stack

- **LangGraph** — stateful multi-step agent with PostgreSQL checkpointing
- **Playwright** — headless browser automation for scraping + form submission
- **Claude (claude-sonnet-4-20250514)** — CV matching, cover letter generation, CV parsing
- **Gmail MCP** — follow-up email sending via `https://gmail.mcp.claude.com/mcp`
- **FastAPI** — async REST API with background task runner
- **SQLAlchemy + PostgreSQL** — ORM models + LangGraph state persistence
- **React + Vite** — dashboard UI

---

## 📄 License

MIT — see [LICENSE](LICENSE)
