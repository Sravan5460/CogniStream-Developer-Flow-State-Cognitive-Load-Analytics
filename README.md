Here is a clean, portfolio-ready **`README.md`** for **CogniStream** that you can copy directly or generate with PowerShell.

### Option 1: Save directly via PowerShell

Run this inside `C:\Users\bhuky\cognistream`:

```powershell
@'
# CogniStream — Developer Flow-State & Context-Switching Tax Analytics

CogniStream is a full-stack data engineering and analytics project that measures developer deep-work sessions, identifies interruption triggers (CI/CD alerts, Slack DMs, PR reviews), and visualizes the hidden **context-switching tax** across engineering teams.

## Architecture Overview

```text
Mock Events (JSON)
   │
   ▼
Polars Processing Engine (flow_engine.py)
   │  • Cleans & loads raw events
   │  • Detects 90+ min Deep Flow blocks
   │  • Attributes interruptions & computes context-switching tax
   ▼
ClickHouse OLAP Database (Docker)
   │  • cognistream.raw_dev_events
   │  • cognistream.flow_sessions
   ▼
FastAPI Backend (api/main.py)
   │  • /api/overview
   │  • /api/interruptions
   │  • /api/hourly
   ▼
React + Vite + Recharts Dashboard (frontend/)

```

## Key Features

* **Deep Flow-State Detection**: Identifies uninterrupted coding blocks lasting **90+ minutes**.
* **Context-Switching Tax Attribution**: Measures time lost to `#ci-cd-alerts`, `slack_dm`, and `pr_review` interruptions.
* **Team Comparison**: Live filtering between **Team A** (high morning CI/CD alert noise) and **Team B** (batched alerts).
* **Interactive Analytics**: KPI summary cards, lost-hours bar chart, and hourly coding vs. CI/CD alert volume area chart.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Data Processing** | Python, Polars |
| **OLAP Database** | ClickHouse (Docker) |
| **Backend API** | FastAPI, Uvicorn |
| **Frontend Dashboard** | React, Vite, Recharts |
| **Orchestration (Designed)** | Apache Airflow |
| **Infrastructure** | Docker, Docker Compose |

## Project Structure

```text
cognistream/
├── .gitignore
├── README.md
├── requirements.txt
├── docker-compose.yml
├── clickhouse/
│   └── init.sql
├── data_generators/
│   └── generate_mock_data.py
├── processing/
│   └── flow_engine.py
├── api/
│   └── main.py
└── frontend/
    ├── index.html
    ├── package.json
    ├── package-lock.json
    ├── vite.config.js
    └── src/
        ├── App.jsx
        ├── index.css
        └── main.jsx

```

## Local Setup & Usage

### Prerequisites

* Docker Desktop
* Python 3.11+
* Node.js (v18+) & npm

### 1. Start ClickHouse

```bash
docker compose up -d

```

Verify ClickHouse is healthy:

```bash
curl [http://127.0.0.1:8123/ping](http://127.0.0.1:8123/ping)
# Expected output: Ok.

```

### 2. Install Python Dependencies & Run the Data Pipeline

```bash
pip install -r requirements.txt
python data_generators/generate_mock_data.py
python processing/flow_engine.py

```

This generates **9,300+ simulated developer events**, computes **1,200+ flow sessions**, and loads both into ClickHouse.

### 3. Start the FastAPI Backend

```bash
python -m uvicorn api.main:app --reload --port 8000

```

* Interactive API docs: `http://127.0.0.1:8000/docs`
* Sample endpoint: `http://127.0.0.1:8000/api/overview?team=Team%20A`

### 4. Start the React Dashboard

Open a second terminal:

```bash
cd frontend
npm install
npm run dev

```

Open the local URL printed by Vite (typically `http://localhost:5173`).

## Sample Insights (Simulated Dataset)

| Metric | Team A (High CI/CD Alerts) | Team B (Batched Alerts) |
| --- | --- | --- |
| **Deep Flow Blocks (90+ min)** | 70 | 138 |
| **Context-Switching Tax (hrs)** | 200.7 hrs | 100.9 hrs |
| **Total Coding Hours** | 463.9 hrs | 585.0 hrs |
| **Total Commits (Output)** | 416 | 628 |

* **Takeaway**: Team A loses substantial peak focus time to unbatched `#ci-cd-alerts` between 10:00 and 12:00 UTC. Batching non-critical notifications into scheduled digests nearly doubles deep-flow blocks and cuts context-switching tax in half.

## License

This project is built for portfolio and educational purposes.
'@ | Set-Content -Path README.md -Encoding UTF8

```

Once created, you can check it in GitHub after running:
```powershell
git add README.md
git commit -m "Add project README"
git push

```






