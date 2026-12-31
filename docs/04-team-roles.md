# P11: Team Roles & Sprint Ownership Matrix

## Team Structure (4-Member Agile Team)

| Member | Role | Core Technical Focus |
| :--- | :--- | :--- |
| **Member 1** | **Frontend Lead** | React, TypeScript, Vite, Tailwind CSS, routing, state management, UI/UX, responsive layouts |
| **Member 2** | **Backend Lead** | FastAPI architecture, PostgreSQL/Supabase integration, SQLAlchemy/models, JWT Auth, RBAC, Skill & Question APIs |
| **Member 3** | **Assessment & Certification Lead** | Timed MCQ Attempt Engine, server-authoritative timer validation, Auto-Evaluation logic, ReportLab PDF & QR generation, Public Verification |
| **Member 4** | **QA, Integration & DevOps Lead** | Pytest & API test suites, frontend-backend integration testing, seed data, `.env`/deployment setup, Admin Analytics verification & bug triage |

---

## Sprint-by-Sprint Ownership Matrix

### Sprint 1: Foundation, Auth, RBAC & Question Bank (Target: 40–50%)

| Member | Responsibilities & Deliverables |
| :--- | :--- |
| **Member 1 (Frontend Lead)** | Initialize Vite + React + TypeScript + Tailwind CSS app; build Auth pages (`/login`, `/register`), protected route guards (`Admin` vs `Candidate`), shared layout/navbar, Skill & Assessment browsing views, and Admin Question Bank builder UI. |
| **Member 2 (Backend Lead)** | Set up FastAPI project structure, DB connection & migrations from `database/schema.sql`, JWT Auth (`/register`, `/login`, `/me`), RBAC dependencies, and CRUD routers for `skills`, `assessments`, `questions`, and `options`. |
| **Member 3 (Assessment & Certification Lead)** | Design attempt & grading data contracts, assist with `questions`/`options` validation rules (single correct option enforcement), and prototype ReportLab certificate layout + `qrcode` URL encoding. |
| **Member 4 (QA, Integration & DevOps Lead)** | Configure Windows PowerShell local dev workflow, PostgreSQL/Supabase environment, `.env.example`, seed script for sample skills/assessments/admin user, and Sprint 1 API integration tests for Auth, RBAC, and Question CRUD. |

---

### Sprint 2: Timed Assessment Engine, Auto-Grading & PDF Certificates (Target: 80–90%)

| Member | Responsibilities & Deliverables |
| :--- | :--- |
| **Member 1 (Frontend Lead)** | Build the Timed MCQ Assessment Runner (countdown synced with server `expires_at`, question navigator, optimistic answer saving, auto-submit on timeout), Result Breakdown page, and Candidate Dashboard (attempt history + certificate download cards). |
| **Member 2 (Backend Lead)** | Support attempt endpoints security/indexing, implement Candidate Dashboard aggregation queries (`/attempts/me`, `/certificates/me`), and review transaction boundaries for concurrent submissions. |
| **Member 3 (Assessment & Certification Lead)** | Implement `/assessments/{id}/start`, `/attempts/{id}/answers`, `/attempts/{id}/submit`, server-side timer integrity & grace-window checks, auto-evaluation scoring service, unique `cert_code` generator, and ReportLab + `qrcode` PDF streaming endpoint (`/certificates/{cert_code}/pdf`). |
| **Member 4 (QA, Integration & DevOps Lead)** | Write automated pytest tests for timer expiration, late-answer rejection, idempotent submission, accurate scoring edge cases, and PDF/QR generation integrity; conduct cross-browser UI testing of the exam runner. |

---

### Sprint 3: Public Verification, Admin Analytics & Release Readiness (Target: 100%)

| Member | Responsibilities & Deliverables |
| :--- | :--- |
| **Member 1 (Frontend Lead)** | Build Public Certificate Verification page (`/verify/:certId`), Admin Analytics Dashboard (KPI cards, per-assessment pass rates, attempt audit table, certificate revocation action), and final responsive/accessibility polish. |
| **Member 2 (Backend Lead)** | Implement `/api/admin/analytics`, `/api/admin/attempts` filtering/pagination, `/api/admin/certificates/{cert_code}/revoke`, and production CORS/security hardening. |
| **Member 3 (Assessment & Certification Lead)** | Implement public verification endpoint (`GET /api/certificates/verify/{cert_code}`), validate QR scan end-to-end flow against `/verify/{cert_id}`, and verify revocation handling in both API and PDF/verification output. |
| **Member 4 (QA, Integration & DevOps Lead)** | Run full regression & end-to-end acceptance tests across all 17 user stories, validate Windows setup instructions in `README.md`, finalize release checklist, and verify zero PII leakage on public verification endpoints. |
