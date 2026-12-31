# P11: Product Backlog & User Stories

## Sprint Roadmap Overview
- **Sprint 1 (40–50% Cumulative Completion)**: Foundation, PostgreSQL schema, JWT Auth & RBAC, Skill Categories, Question Bank CRUD, and Assessment Listing.
- **Sprint 2 (80–90% Cumulative Completion)**: Timed MCQ Assessment Engine (server-authoritative timer, answer persistence), Auto-Evaluation & Scoring, Automated PDF + QR Certificate Generation, and Candidate Dashboard.
- **Sprint 3 (100% Cumulative Completion)**: Public Certificate Verification (`/verify/{cert_id}`), Admin Analytics Dashboard, Certificate Revocation, End-to-End QA, UI Polish, and Deployment Readiness.

---

## Epic 1: Authentication & RBAC

### US-1.1: Candidate & User Registration
- **Story**: As a prospective candidate, I want to register an account with my name, email, and password, so that I can log in and take skill assessments.
- **Priority**: High
- **Story Points**: 3
- **Target Sprint**: Sprint 1
- **Acceptance Criteria**:
  - `POST /api/auth/register` validates email format, non-empty name, and minimum 8-character password.
  - Duplicate email returns `409 Conflict`.
  - Password is stored as a `bcrypt` hash; default role is `candidate`.
  - Frontend `/register` page shows inline validation and redirects to login or dashboard upon success.

### US-1.2: JWT Login & Role-Based Session
- **Story**: As a registered user (Admin or Candidate), I want to log in with my credentials and receive a JWT token, so that I can securely access features authorized for my role.
- **Priority**: High
- **Story Points**: 3
- **Target Sprint**: Sprint 1
- **Acceptance Criteria**:
  - `POST /api/auth/login` verifies credentials and returns `access_token`, `token_type: "bearer"`, and user summary (`id`, `full_name`, `email`, `role`).
  - Invalid credentials return `401 Unauthorized`.
  - `GET /api/auth/me` returns the authenticated user profile using the Bearer token.
  - Frontend stores auth state cleanly and protects Admin vs. Candidate routes via route guards.

### US-1.3: Role-Based Access Enforcement
- **Story**: As a system administrator, I want all Admin endpoints to reject non-admin tokens, so that candidates cannot tamper with questions, assessments, or analytics.
- **Priority**: High
- **Story Points**: 2
- **Target Sprint**: Sprint 1
- **Acceptance Criteria**:
  - FastAPI dependency `require_admin` returns `403 Forbidden` for authenticated `candidate` users.
  - Unauthenticated requests to protected endpoints return `401 Unauthorized`.

---

## Epic 2: Assessment Engine (Skills, Questions & Timed Attempts)

### US-2.1: Skill Category Management
- **Story**: As an Admin, I want to create, edit, and archive skill categories, so that assessments are organized by technical domain.
- **Priority**: High
- **Story Points**: 3
- **Target Sprint**: Sprint 1
- **Acceptance Criteria**:
  - Admin can `POST`, `PUT`, and `DELETE` skill categories via `/api/skills`.
  - Public/authenticated users can list active skill categories via `GET /api/skills`.
  - Duplicate skill names are rejected with `409 Conflict`.

### US-2.2: Assessment & Question Bank Management
- **Story**: As an Admin, I want to create assessments and manage MCQ questions with options and correct answers, so that candidates have structured tests to take.
- **Priority**: High
- **Story Points**: 5
- **Target Sprint**: Sprint 1
- **Acceptance Criteria**:
  - Admin can create/update/publish assessments (`title`, `skill_id`, `duration_minutes`, `pass_percentage`, `is_published`).
  - Admin can add, edit, and delete MCQ questions and their options (enforcing at least 2 options and exactly 1 `is_correct = true` option).
  - Admin UI allows building and previewing an assessment's question bank cleanly.

### US-2.3: Browse Published Assessments
- **Story**: As a Candidate, I want to browse published assessments filtered by skill category, so that I can choose a certification test to take.
- **Priority**: High
- **Story Points**: 2
- **Target Sprint**: Sprint 1
- **Acceptance Criteria**:
  - `GET /api/assessments` returns only `is_published = true` assessments for candidates (all assessments for admins).
  - Each card shows title, skill badge, duration, question count, and passing score.

### US-2.4: Start & Resume Timed Assessment Attempt
- **Story**: As a Candidate, I want to start a timed assessment with a server-tracked countdown and resume if I refresh, so that my progress is never lost and timing remains fair.
- **Priority**: High
- **Story Points**: 8
- **Target Sprint**: Sprint 2
- **Acceptance Criteria**:
  - `POST /api/assessments/{id}/start` creates an attempt with `started_at` and `expires_at = started_at + duration_minutes`, or returns the existing `in_progress` attempt if unexpired.
  - Returned questions and options exclude `is_correct`.
  - Countdown timer syncs from server `expires_at` / `remaining_seconds` and warns at < 5 minutes and < 1 minute.
  - Candidate can navigate between questions, flag questions for review, and see answered vs. unanswered status.

### US-2.5: Persist Answers During Attempt
- **Story**: As a Candidate, I want each selected MCQ answer to save immediately to the server, so that browser refreshes or brief network drops do not lose my answers.
- **Priority**: High
- **Story Points**: 5
- **Target Sprint**: Sprint 2
- **Acceptance Criteria**:
  - `PUT /api/attempts/{attempt_id}/answers` upserts `(attempt_id, question_id, selected_option_id)`.
  - Requests for another user's attempt return `403 Forbidden`.
  - Requests after `expires_at` or on non-`in_progress` attempts are rejected with `409 Conflict`.

---

## Epic 3: Evaluation & Scoring

### US-3.1: Automatic Submission & Grading
- **Story**: As a Candidate, I want my assessment to be automatically graded when I submit or when the timer expires, so that I immediately know my score and pass/fail status.
- **Priority**: High
- **Story Points**: 5
- **Target Sprint**: Sprint 2
- **Acceptance Criteria**:
  - `POST /api/attempts/{attempt_id}/submit` computes `score`, `total_points`, `percentage`, and `passed` inside a DB transaction.
  - Sets attempt `status` to `'submitted'` (or `'expired'` if past `expires_at`) and records `submitted_at`.
  - Idempotent on repeated submit calls.
  - Frontend auto-submits on timer expiration and navigates to the result summary view.

### US-3.2: Candidate Result Breakdown & History
- **Story**: As a Candidate, I want to view my score breakdown and past assessment attempts on my dashboard, so that I can track my skill progress.
- **Priority**: Medium
- **Story Points**: 3
- **Target Sprint**: Sprint 2
- **Acceptance Criteria**:
  - `GET /api/attempts/me` lists all attempts for the logged-in candidate with assessment title, skill, percentage, status, and timestamps.
  - `GET /api/attempts/{attempt_id}/result` returns detailed score summary and question-by-question outcome after submission.

---

## Epic 4: Certification & Public Verification

### US-4.1: Automated PDF Certificate Generation with QR Code
- **Story**: As a passing Candidate, I want a PDF certificate with a unique Certificate ID and scannable QR code generated automatically, so that I can download and share my credential.
- **Priority**: High
- **Story Points**: 8
- **Target Sprint**: Sprint 2
- **Acceptance Criteria**:
  - Passing an assessment (`passed = true`) automatically creates a `certificates` record with a unique `cert_code`.
  - `GET /api/certificates/{cert_code}/pdf` generates and streams a styled ReportLab PDF containing candidate name, skill, assessment title, score, issue date, `cert_code`, and embedded `qrcode` image encoding `{FRONTEND_URL}/verify/{cert_code}`.
  - Failing attempts never generate certificates.

### US-4.2: Candidate Certificate Wallet
- **Story**: As a Candidate, I want to see all my earned certificates in my dashboard with download and shareable verification links, so that I can easily access them anytime.
- **Priority**: Medium
- **Story Points**: 3
- **Target Sprint**: Sprint 2
- **Acceptance Criteria**:
  - `GET /api/certificates/me` returns all certificates earned by the authenticated candidate.
  - Candidate Dashboard includes one-click PDF download and "Copy Verification Link" buttons.

### US-4.3: Public Certificate Verification Page
- **Story**: As an employer or verifier, I want to visit `/verify/{cert_id}` (or scan the certificate QR code) without logging in, so that I can confirm whether a certificate is authentic and active.
- **Priority**: High
- **Story Points**: 5
- **Target Sprint**: Sprint 3
- **Acceptance Criteria**:
  - `GET /api/certificates/verify/{cert_code}` is publicly accessible without a JWT.
  - Returns `status` (`valid`, `revoked`, `not_found`), candidate name, assessment title, skill name, score percentage, and issued date.
  - Frontend `/verify/:certId` displays a clear verified badge (green), revoked badge (amber/red), or not-found state.

### US-4.4: Certificate Revocation (Admin)
- **Story**: As an Admin, I want to revoke a certificate if misconduct is discovered, so that public verification immediately flags it as invalid.
- **Priority**: Low
- **Story Points**: 2
- **Target Sprint**: Sprint 3
- **Acceptance Criteria**:
  - `PATCH /api/admin/certificates/{cert_code}/revoke` marks `is_revoked = true`, sets `revoked_at`, and records optional reason.
  - Public verification immediately shows the certificate as revoked.

---

## Epic 5: Analytics & Platform Polish

### US-5.1: Admin Analytics Dashboard
- **Story**: As an Admin, I want to view platform-wide metrics and per-assessment pass rates, so that I can monitor assessment difficulty and candidate success.
- **Priority**: Medium
- **Story Points**: 5
- **Target Sprint**: Sprint 3
- **Acceptance Criteria**:
  - `GET /api/admin/analytics` returns total candidates, total assessments, total attempts, overall pass rate, total certificates issued, and per-assessment breakdown (`attempts`, `avg_percentage`, `pass_rate`).
  - Frontend Admin Analytics view renders summary KPI cards and assessment performance table/charts.

### US-5.2: Admin Attempt & Certificate Audit Log
- **Story**: As an Admin, I want to view recent candidate attempts and issued certificates with filtering, so that I can audit platform activity.
- **Priority**: Low
- **Story Points**: 3
- **Target Sprint**: Sprint 3
- **Acceptance Criteria**:
  - `GET /api/admin/attempts` supports pagination and filtering by assessment or status.
  - Admin UI allows searching by candidate name/email or certificate code.

### US-5.3: E2E Verification & Responsive Polish
- **Story**: As a QA Lead, I want end-to-end test coverage on critical flows and responsive UI verification, so that Sprint 3 delivers a production-ready release.
- **Priority**: Medium
- **Story Points**: 5
- **Target Sprint**: Sprint 3
- **Acceptance Criteria**:
  - Automated backend pytest suite covers auth, RBAC, timer expiry, grading accuracy, and certificate verification.
  - Manual/automated smoke test validates mobile and desktop layouts across all core pages.

---

## Story Point & Sprint Allocation Summary

| Sprint | Stories Included | Total Points | Cumulative % |
| :--- | :--- | :---: | :---: |
| **Sprint 1** | US-1.1, US-1.2, US-1.3, US-2.1, US-2.2, US-2.3 | 18 | ~45% |
| **Sprint 2** | US-2.4, US-2.5, US-3.1, US-3.2, US-4.1, US-4.2 | 32 | ~85% |
| **Sprint 3** | US-4.3, US-4.4, US-5.1, US-5.2, US-5.3 | 20 | 100% |
| **Total** | **17 User Stories** | **70** | **100%** |
