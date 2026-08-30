# AI-Powered Workforce Analytics & Talent Intelligence Dashboard

This repository combines a working full-stack workforce management application with the project vision for an AI-powered workforce analytics and talent intelligence platform. The codebase contains the implementation, while the repository history also preserves the original GitHub project statement from the upstream remote.

## Project Overview

The application is an enterprise workforce management system with employee operations, attendance, leave, scheduling, payroll, analytics, and AI-assisted HR features.

### Included functionality
- Employee management and RBAC
- Attendance tracking and verification
- Leave and shift management
- Timesheet and payroll flows
- Performance and analytics dashboards
- Notifications and audit logs
- AI-powered workforce insights and chatbot hooks

## Tech Stack

- Frontend: React + Vite
- Backend: FastAPI
- Database: MongoDB (Motor / PyMongo)
- Auth: JWT + bcrypt
- Scheduling: APScheduler
- AI: Gemini integration hooks

## Repository Structure

```text
backend/
  app/
    main.py
    config.py
    database.py
    routers/
    automation/
    services/
frontend/
  src/
  package.json
.env.example
README.md
```

## Local Project Setup

### Prerequisites
- Git
- Python 3.11+
- Node.js 18+
- MongoDB (local or Atlas)

### Backend
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install -r backend/requirements.txt
Copy-Item .env.example .env
python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

### Frontend
```powershell
cd frontend
npm install
npm run dev
```

## Upstream Project Statement

This project focuses on developing an AI-Powered Workforce Analytics & Talent Intelligence Dashboard that enables organizations to gain actionable insights into workforce performance, employee engagement, talent development, diversity, attrition, recruitment effectiveness, and organizational health.

### Outcomes
- Comprehensive visibility into workforce performance, demographics, and organizational trends
- Predictive analytics for attrition risk and proactive retention strategies
- Actionable insights into employee skills, learning progress, and career development
- Monitoring of diversity, equity, and inclusion metrics
- Intelligent recommendations for workforce planning and engagement
- Natural language interaction for rapid workforce intelligence

### Solution Flow
1. Data Ingestion
   - Collect workforce data from Snowflake, Oracle HCM, and external APIs
   - Store raw data in Google Cloud Storage
2. Workflow Orchestration
   - Automate ETL and pipeline orchestration with Cloud Composer / Airflow
3. Data Storage & Transformation
   - Use BigQuery and Dataform for warehousing and transformation
4. AI & Analytics Processing
   - Use Vertex AI, BigQuery ML, embeddings, and Gemini/RAG for insights
5. Frontend Integration
   - Present KPIs through a dashboard and AI chat interface
6. Security & Governance
   - Use IAM, Secret Manager, Data Catalog, encryption, and audit controls
7. End User Interaction
   - HR managers and executives consume dashboards and AI recommendations

## Notes

- Keep `.env` local and do not commit secrets.
- The project includes both a working local app and the broader AI workforce analytics product vision.
- Use separate branches for feature work and open pull requests for review.

## Git Commands

```bash
git checkout main
git pull origin main
git checkout -b feature/your-feature
git add .
git commit -m "Add feature"
git push origin feature/your-feature
```
