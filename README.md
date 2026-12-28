# cricket-drs-reaserch
## Cricket DRS Decision-Risk Intelligence System

A full-stack cricket intelligence platform that combines **historical DRS prior statistics** with the finalized **LR-E5I Logistic Regression decision-risk model** to estimate the probability of on-field umpire decisions being overturned in Test match cricket.
(Note: The source code and datasets have not been included in this repository because this research project has not yet been published. They are currently withheld to protect the research work prior to publication.)
---

## Architecture Overview

```mermaid
graph TD
    A[Next.js + React Dashboard] -->|REST API HTTP| B[FastAPI Backend Engine]
    B -->|Threaded Connection Pool| C[(Supabase PostgreSQL)]
    B -->|Coefficient-based Inference| D[Finalized LR-E5I Logistic Regression]
    C -->|Priors & Master Data| B
    D -->|Overturn Probabilities| B
    B -->|Unified Decision Dossier| A
```

---

## Technology Stack

- **Backend**:
  - Python 3.10+
  - FastAPI (REST API & OpenAPI documentation)
  - Uvicorn (ASGI server)
  - psycopg2-binary (PostgreSQL connection pooling)
  - Python coefficient inference, Pandas, Scikit-Learn (data and model support)
  - Pydantic v2 (Request/Response schemas)
- **Frontend**:
  - Next.js 14 (App Router)
  - React 18 & TypeScript
  - Tailwind CSS (Responsive design & utility styling)
  - Recharts (Interactive bar charts and visual breakdowns)
  - Lucide React (Cricket & analytics iconography)
- **Database**:
  - Supabase PostgreSQL (Test match DRS reviews from 2008 to present)

---

## Repository Structure

```text
├── backend/
│   ├── database/             # PostgreSQL connection pooling and health checks
│   ├── schemas/              # Pydantic data schemas (priors, prediction, dropdowns)
│   ├── services/             # Core business logic (umpires, grounds, teams, ML model)
│   ├── main.py               # FastAPI application setup and API routes
│   ├── requirements.txt      # Python dependencies
│   ├── test_api.py           # Automated test suite (16 test cases)
│   └── README.md             # Backend-specific documentation
├── frontend/
│   ├── app/                  # Next.js App Router pages (/, /dashboard, /about)
│   ├── components/           # UI components (RiskMeter, ScenarioRiskForm, Prior Cards)
│   ├── lib/                  # API client service functions
│   ├── types/                # TypeScript interfaces and data types
│   ├── dev.cmd               # Windows batch runner to bypass execution policy
│   ├── package.json          # Node dependencies and scripts
│   └── README.md             # Frontend-specific documentation
├── docs/
│   ├── database_schema_summary.md # Database schema and table documentation
│   └── testing_checklist.md       # Comprehensive QA testing checklist
├── final-models/             # Finalized CatBoost and Logistic Regression artifacts
├── .env.example              # Template for backend environment variables
├── .gitignore                # Protects secrets, node_modules, and cache files
├── main.py                   # Root shim forwarding to backend.main:app
└── README.md                 # Project-level overview and setup guide
```

---

## Local Setup & Installation

### 1. Prerequisites
- Python 3.10 or higher
- Node.js 18 or higher (Node 20+ recommended)
- Supabase PostgreSQL database credentials

### 2. Backend Setup
1. Navigate to the backend directory:
   ```powershell
   cd "c:\MyDrive\Research\Cricket 3\Web Application\backend"
   ```
2. Install Python dependencies:
   ```powershell
   pip install -r requirements.txt
   ```
3. Verify your `.env` configuration in the project root:
   ```ini
   SUPABASE_HOST=your-db-host.supabase.co
   SUPABASE_PORT=5432
   SUPABASE_DBNAME=postgres
   SUPABASE_USER=postgres.your-project-id
   SUPABASE_PASSWORD=your-secure-password
   SUPABASE_SSLMODE=require
   ```

### 3. Frontend Setup
1. Navigate to the frontend directory:
   ```powershell
   cd "c:\MyDrive\Research\Cricket 3\Web Application\frontend"
   ```
2. Install npm dependencies:
   ```powershell
   npm install
   ```
3. Verify `frontend/.env.local`:
   ```ini
   NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:8766
   ```

---

## Running the Application Locally

### Start Backend (Terminal 1)
```powershell
cd "c:\MyDrive\Research\Cricket 3\Web Application\backend"
\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8766
```

### Start Frontend (Terminal 2)
```powershell
cd "c:\MyDrive\Research\Cricket 3\Web Application\frontend"
npm.cmd run dev
```
*(On Windows PowerShell with script restriction, run `frontend\dev.cmd` or `npm.cmd run dev`)*

---

## Key URLs

| Service | URL | Description |
| :--- | :--- | :--- |
| **Frontend Web App** | [http://localhost:3002](http://localhost:3002) | Landing page |
| **Overall Variable Summary** | [http://localhost:3002/overview](http://localhost:3002/overview) | Historical DRS global variable baseline & donut charts |
| **DRS Profiling** | [http://localhost:3002/profiling](http://localhost:3002/profiling) | Searchable umpire, country, and ground profiles |
| **Match Setup Input** | [http://localhost:3002/dashboard](http://localhost:3002/dashboard) | Select teams, venue, and umpires |
| **Results Dossier** | [http://localhost:3002/results](http://localhost:3002/results) | Tabbed priors & scenario risk predictor |
| **Methodology Explainer** | [http://localhost:3002/about](http://localhost:3002/about) | Mathematical foundations & research |
| **Interactive API Docs** | [http://127.0.0.1:8766/docs](http://127.0.0.1:8766/docs) | Swagger UI for FastAPI backend |
| **Overall Summary Endpoint** | [http://127.0.0.1:8766/overall-variable-summary](http://127.0.0.1:8766/overall-variable-summary) | Dynamic dataset-wide DRS aggregates |
| **Canonical Outcomes Endpoint** | [http://127.0.0.1:8766/overall-drs-outcomes](http://127.0.0.1:8766/overall-drs-outcomes) | Dynamic match_reviews outcome analytics and category breakdowns |
| **Entity Profile Endpoint** | `http://127.0.0.1:8766/profiles/{entity_type}/{entity_id}` | Umpire, country, or ground profile with Wilson intervals |
| **Backend Health Check** | [http://127.0.0.1:8766/health](http://127.0.0.1:8766/health) | Service operational status |
| **Model Health Check** | [http://127.0.0.1:8766/model-health](http://127.0.0.1:8766/model-health) | Final LR-E5I model status |

---

## Security & Environment Variable Rules

- **Strict Secret Isolation**: Never hardcode, commit, or print `.env` or `.env.local` files.
- **Frontend Protection**: The Next.js frontend interacts exclusively with the FastAPI backend. Database passwords and connection strings are never exposed to the client.
- **Read-Only Database Queries**: All application queries are read-only `SELECT` queries. The application never alters database records.

---

## Operational Features

### Section A: Historical Prior Intelligence
- **Empirical Bayes Umpire Priors**: Regularizes umpire non-overturn rates with prior weight \(k=20\) against a benchmark calculated from the canonical review table.
- **Evidence Strength Indicators**: Transparent sample-size badges (<30 Weak, 30–99 Moderate, ≥100 Strong).
- **Venue DRS Tendencies**: Overturn rates split by match Day (1–5), Innings (1–4), and Over Phase.
- **Team Review Success Profiles**: Quantifies the historic challenge asymmetry between batting (~35–40%) and bowling (~16–22%) reviews.

### Section B: Model-Based Decision Risk Prediction
- **Finalized Supervised Learning**: LR-E5I Logistic Regression with status-by-over-phase interaction, dismissal type, bowling arm, and innings context.
- **Decision Risk Metric**: Evaluates the probability that the on-field decision is overturned:
  $$P(\text{Incorrect}) = 1.0 - P(\text{Correct})$$
- **4-Tier Risk Framework**:
  - **Low** (\(< 17\%\)): Umpire call has high statistical likelihood of standing.
  - **Moderate** (\(17\% \le r < 29\%\)): Near global baseline.
  - **High** (\(29\% \le r < 37\%\)): Elevated overturn likelihood.
  - **Strong** (\(\ge 37\%\)): Statistical evidence strongly supports challenging.
- **Scenario Context**: Automatically infers `Venue` (Home/Away/Neutral) and `Umpire_Experience_Level` from Supabase without manual data entry; the model also accepts dismissal type and bowling arm.

---

## Non-Replacement & Decision-Support Notice

> **Important Boundary**:
> The model provides statistical risk context based on historical conditions. It does not observe live ball trajectories, Hawk-Eye ball tracking, or Ultra-Edge audio spikes. It serves as a tactical decision-support tool for captains and analysts and does not replace match officials.

---

## Deployment

The application is ready for a public demo deployment using Render (FastAPI backend) and Vercel (Next.js frontend). Follow the complete, credential-safe instructions in [DEPLOYMENT.md](DEPLOYMENT.md).

## Future Development

- [ ] **Match Dossier Export**: Generate downloadable PDF/JSON match dossiers for team analysts.
- [ ] **Live Ball-by-Ball DRS Tracker**: Integrate live score feeds for automated in-match scenario updates.
