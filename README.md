# CloudGuard AI

**AI-assisted cloud security auditing platform for simulated AWS infrastructure.**

[Frontend demo](https://cloudguard-ai-three.vercel.app/) · [Source code](https://github.com/Ishta-P-Jain/CloudGuard-AI)

> Deployment status: the frontend is hosted on Vercel. Full functionality requires a reachable FastAPI backend, PostgreSQL and LocalStack. Local operation is the reproducible demonstration path below.

## Overview

CloudGuard AI is an educational cloud security posture management (CSPM) application that identifies configuration risks in simulated AWS resources, calculates a security score, explains findings and generates audit reports. It uses LocalStack rather than a real AWS account, allowing repeatable security experiments without provisioning real cloud resources.

## Features

- S3, IAM and EC2 configuration collection using Boto3.
- Rule-based detection, severity classification and evidence for findings.
- Dynamic security score and severity distribution dashboard.
- Three resource profiles: safe, mixed and risky.
- On-demand Groq-assisted explanations, real-world impact, remediation checklist and estimated effort.
- Rule-based fallback when the AI API is unavailable or unconfigured.
- PostgreSQL-backed scan history and per-finding explanation cache.
- PDF audit reports with severity summaries and available remediation guidance.
- FastAPI interactive API documentation and automated backend tests.

## Architecture

```mermaid
flowchart TD
    UI[React / Vite dashboard] --> API[FastAPI REST API]
    API --> Scanner[Scanner service]
    Scanner --> LS[LocalStack: S3, IAM, EC2]
    Scanner --> Rules[Rule engine]
    Rules --> Score[Risk scoring]
    Score --> DB[(PostgreSQL)]
    API --> DB
    API --> AI[Explanation service]
    AI --> Groq[Groq API]
    AI --> Fallback[Rule-based fallback]
    API --> PDF[PDF report service]
```

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, React Router, Recharts |
| Backend | Python, FastAPI, Pydantic, SQLAlchemy |
| Database | PostgreSQL |
| Cloud simulation | Docker, LocalStack 3.8, Boto3 |
| AI | Groq API, rule-based fallback |
| Reporting | ReportLab |
| Testing | pytest |

## Repository structure

```text
CloudGuard-AI/
├── backend/
│   ├── app/
│   │   ├── api/          # Scan, finding, health and report routes
│   │   ├── cloud/        # LocalStack collectors
│   │   ├── models/       # Database models
│   │   ├── schemas/      # API schemas
│   │   ├── seed/         # Safe, mixed and risky profiles
│   │   ├── services/     # Scanning, scoring, AI and PDF generation
│   │   ├── database.py
│   │   └── main.py
│   ├── rules/            # Security rules by AWS service
│   ├── tests/            # Automated tests
│   └── requirements.txt
├── frontend/
│   ├── src/
│   ├── package.json
│   └── vercel.json
└── docker-compose.yml
```

## Local installation (Windows PowerShell)

### 1. Prerequisites

Install Git, Python (compatible with the pinned dependencies), Node.js/npm, PostgreSQL and Docker Desktop. A Groq API key is optional for live AI explanations. Start Docker Desktop and PostgreSQL before proceeding.

### 2. Clone and start LocalStack

```powershell
git clone https://github.com/Ishta-P-Jain/CloudGuard-AI.git
cd CloudGuard-AI
docker compose up -d
docker ps
```

Check `http://localhost:4566/_localstack/health`. If a container named `localstack` already exists, inspect it with `docker ps -a` and reuse it with `docker start localstack` if it is the intended simulator. Do not delete unrelated containers.

### 3. Configure PostgreSQL

Create a database named `cloudguard` in pgAdmin (or use an existing project database). In Query Tool, connected to another database, you can run:

```sql
CREATE DATABASE cloudguard;
```

To list existing databases:

```sql
SELECT datname FROM pg_database WHERE datistemplate = false;
```

### 4. Configure and run the backend

From the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
cd backend
python -m pip install -r requirements.txt
```

Create `backend/.env`:

```dotenv
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/cloudguard
GROQ_API_KEY=
AWS_ACCESS_KEY_ID=test
AWS_SECRET_ACCESS_KEY=test
AWS_DEFAULT_REGION=us-east-1
```

Replace the database credentials and name as needed. URL-encode reserved characters in the password (for example `@` becomes `%40`). Keep dummy AWS credentials for LocalStack. Never commit `.env` or real credentials. The current LocalStack client uses a fixed local endpoint and dummy credentials in code.

```powershell
python -m uvicorn app.main:app --reload --port 8000
```

- Health: http://localhost:8000/api/health (expected `{"status":"ok"}`)
- Swagger: http://localhost:8000/docs

Keep this terminal open. Database tables are initialized by the application at startup.

### 5. Configure and run the frontend

In a new terminal, from the repository root:

```powershell
cd frontend
npm install
```

Create `frontend/.env`:

```dotenv
VITE_API_BASE_URL=http://localhost:8000
```

```powershell
npm run dev
```

Open http://localhost:5173. The dashboard should show Backend: online.

## Demonstration: three security scenarios

In a third terminal, from the repository root:

```powershell
.\.venv\Scripts\Activate.ps1
cd backend
```

Run the following profiles in order, clicking **Run New Cloud Scan** after each one.

| Profile | Command | Expected behavior |
| --- | --- | --- |
| Safe | `python -m app.seed.create_vulnerable_localstack_resources --profile safe` | Secure bucket, MFA-enabled user, limited policy and secure security group; ideally no findings |
| Mixed | `python -m app.seed.create_vulnerable_localstack_resources --profile mixed` | Public-write bucket, user without MFA, broad policy and open SSH; findings and lower score |
| Risky | `python -m app.seed.create_vulnerable_localstack_resources --profile risky` | Additional unencrypted bucket, wildcard admin policy and open RDP; more severe findings |

**Important:** profiles add or update resources; they do not remove previous resources. Safe → mixed → risky is a cumulative demonstration. For independent comparisons, use a fresh dedicated LocalStack environment for each profile, preserving PostgreSQL if you want scan history. Do not reset a container containing unrelated data. Seed operations can fail individually; inspect terminal output. Actual findings depend on simulator behavior and collected fields. A score of 100 with an empty environment is not proof of secure infrastructure.

## Security cases

The repository contains rule tests for the following ten cases. The three seed profiles do not necessarily exercise all ten, and rule-level tests are distinct from end-to-end collector coverage.

| Service | Case | Security concern |
| --- | --- | --- |
| S3 | Public bucket access | Unauthorized access to stored data |
| S3 | Public write access | Unauthorized object modification |
| S3 | Missing default encryption | Insufficient encryption configuration |
| IAM | Missing MFA | Weaker account authentication |
| IAM | Overly permissive policy | Excessive permissions |
| IAM | Administrator access | Unrestricted wildcard privileges |
| EC2 | Open SSH | Public inbound TCP 22 |
| EC2 | Open RDP | Public inbound TCP 3389 |
| EC2 | Public instance | Public exposure of compute resources |
| EC2 | Weak security group | Overly broad network access |

## Security scoring

The score starts at 100 and subtracts points for each finding, with a minimum of zero.

| Severity | Deduction per finding |
| --- | ---: |
| Critical | 25 |
| High | 15 |
| Medium | 8 |
| Low | 3 |

`score = max(0, 100 - total_risk_points)`

Example: one high and two medium findings yield `100 - 15 - 16 = 69`. Higher scores indicate fewer detected risks. This is a project-specific heuristic, not a compliance certification or CVSS score.

## Application walkthrough

1. **Dashboard:** review the score, severity counts, findings and risk distribution.
2. **Scan:** trigger a new audit; the backend collects resources, evaluates rules, calculates the score and persists the results.
3. **AI Explain & Fix:** select a finding to view its explanation, danger, real-world impact, remediation steps and estimated effort. Guidance is advisory; fixes are not automatically applied.
4. **Reports:** download a PDF audit report for a scan. Generate explanations first if you want cached guidance included.
5. **History:** review previously saved scans, including scores and severity counts.

The explanation endpoint caches results by finding ID and enforces a daily limit of 50 new explanations. Cached responses are returned before checking the limit. The configured Groq model in the current source is `llama3-8b-8192`; verify provider availability before relying on live AI. Missing keys, API errors or invalid responses trigger fallback guidance.

## REST API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Backend health |
| POST | `/api/scans` | Run and save a scan |
| GET | `/api/scans/latest` | Latest scan summary |
| GET | `/api/scans` | Scan history |
| GET | `/api/scans/{scan_id}/findings` | Findings for a scan |
| POST | `/api/findings/{finding_id}/explain` | Generate or retrieve explanation |
| GET | `/api/reports/{scan_id}/pdf` | Download PDF |

Use Swagger at `/docs` to inspect request and response schemas. Missing latest scan or report can return 404; daily explanation limit returns 429; backend failures may return 500.

## Automated and manual testing

From `backend/` with the virtual environment active:

```powershell
python -m pip install pytest
python -m pytest tests -v
```

Tests cover individual security rules, rule engine, risk scoring, scan summary shape, AI service, report and PDF services. The suite has not been rerun for this README; use the actual pytest output when reporting results.

Manual checks: backend health; safe/mixed/risky scans; severity distribution; finding details; explanation and repeated cached request; PDF download; history after refresh; AI fallback without a key (use a new finding); frontend behavior when backend is stopped.

## Deployment

### Frontend on Vercel

Import the repository or open the existing Vercel project. Set Root Directory to `frontend`, framework to Vite, build command to `npm run build`, output directory to `dist`. Preserve the existing SPA rewrite configuration.

Set the Production environment variable `VITE_API_BASE_URL` to the HTTPS origin of the deployed backend (without `/api` or a trailing slash). Redeploy from the Deployments tab or push to the connected production branch. Vite embeds this value during the build.

### Backend and simulator (required for a full online demo)

The current backend and seed script hardcode `http://localhost:4566`. A practical deployment is a Docker-capable Linux host running LocalStack and FastAPI, with PostgreSQL on the same private network or a managed database. If running FastAPI directly on the host, its localhost endpoint can remain unchanged; if running it in a separate container, change both endpoint definitions to read an environment variable such as `LOCALSTACK_ENDPOINT=http://localstack:4566` on the shared Docker network. This is a proposed deployment change, not an existing feature.

Configure backend-only `DATABASE_URL` and `GROQ_API_KEY`, run `python -m uvicorn app.main:app --host 127.0.0.1 --port 8000` on the host under a process supervisor, and use an HTTPS reverse proxy for the API. For a container deployment, bind to `0.0.0.0` inside the private container network instead. Allow the exact Vercel frontend origin in FastAPI CORS. Seed the private simulator and verify `/api/health` and a scan before setting the Vercel variable.

Keep PostgreSQL and LocalStack private; do not expose their ports publicly. Before allowing public access, implement authentication, authorization, request throttling and sanitized error handling, or restrict the demo to authorized reviewers. CORS alone is not authentication. The current source is a learning/demo application, not a hardened multi-tenant service. Hosting costs depend on provider and plan.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Docker engine unavailable | Start Docker Desktop |
| Container name conflict | Inspect and reuse the intended existing LocalStack container |
| Virtual environment missing | Create `.venv` at the repository root and activate it |
| PostgreSQL hostname resolution error | URL-encode special characters in the password |
| Database connection refused | Check PostgreSQL service, port, credentials and database name |
| Backend offline | Check health URL, frontend API base URL and CORS |
| 100/100 with no findings | Seed resources, inspect seed errors and run a fresh scan |
| Safe profile still has findings | Previous profile resources remain; use an isolated simulator |
| AI response unavailable | Check backend key, configured model, API limits and fallback |
| Vercel works but scan fails | Verify hosted backend can reach its database and simulator |

## Scope and limitations

- Designed for simulated AWS configuration auditing, not real-account penetration testing.
- Findings are limited to implemented rules and data collected by the scanner.
- The LocalStack Ready UI label is not an independent health check.
- Public-instance rule coverage should be verified separately: the current aggregate collector exposes EC2 security groups, not a separate instance collection.
- AI recommendations require human review; they do not apply fixes automatically.
- Public deployment and independent scenario outputs must be validated in the target environment.
