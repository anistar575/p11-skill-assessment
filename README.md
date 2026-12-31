# P11: Online Skill Assessment & Certification Platform

An Agile full-stack platform for administering timed MCQ skill assessments, automatically grading submissions, issuing QR-verified PDF certificates, and verifying credentials publicly.

## Tech Stack
- **Frontend**: React, TypeScript, Vite, Tailwind CSS
- **Backend**: FastAPI (Python)
- **Database**: PostgreSQL (Supabase-compatible)
- **PDF & QR Generation**: ReportLab + `qrcode`
- **Authentication**: JWT with Role-Based Access Control (`admin`, `candidate`)

## Architecture Summary
- **Client (`frontend/`)**: Single-page React application with role-protected routes (`Admin` console, `Candidate` dashboard & timed exam runner, and public `/verify/:certId` credential verification).
- **API (`backend/`)**: Modular FastAPI service organized into `routers/`, `models/`, `schemas/`, and `services/`. Enforces JWT/RBAC, server-authoritative exam timers, transactional grading, and ReportLab + QR PDF streaming.
- **Database (`database/schema.sql`)**: Normalized PostgreSQL schema covering `users`, `skills`, `assessments`, `questions`, `options`, `attempts`, `attempt_answers`, and `certificates`.

## Project Documentation
- [Requirements Specification](docs/01-requirements.md)
- [Product Backlog & User Stories](docs/02-backlog-and-user-stories.md)
- [System Architecture, ER Diagram & API Contract](docs/03-architecture-and-er.md)
- [Team Roles & Sprint Ownership](docs/04-team-roles.md)

## Repository Structure
```text
p11-skill-assessment/
├── backend/
│   ├── models/
│   ├── routers/
│   ├── schemas/
│   ├── services/
│   ├── main.py
│   └── requirements.txt
├── database/
│   └── schema.sql
├── docs/
│   ├── 01-requirements.md
│   ├── 02-backlog-and-user-stories.md
│   ├── 03-architecture-and-er.md
│   └── 04-team-roles.md
├── frontend/
│   ├── src/
│   ├── index.html
│   ├── package.json
│   ├── postcss.config.js
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   └── vite.config.ts
├── .env.example
├── .gitignore
└── README.md
```

## Local Setup (Windows PowerShell)

### 1. Environment Variables
```powershell
Copy-Item .env.example .env
```
Update `.env` with your PostgreSQL/Supabase `DATABASE_URL` and a secure `JWT_SECRET_KEY`.

### 2. Database Setup
Apply `database/schema.sql` to your PostgreSQL database (or run it in the Supabase SQL Editor):
```powershell
psql $env:DATABASE_URL -f database/schema.sql
```

### 3. Backend Setup (FastAPI)
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```
Verify the backend health check at `http://localhost:8000/health`.

### 4. Frontend Setup (React + Vite + Tailwind CSS)
In a new PowerShell terminal:
```powershell
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173` in your browser.
