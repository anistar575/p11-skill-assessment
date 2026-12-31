# P11: Online Skill Assessment and Certification Platform — Requirements Specification

## 1. Project Overview
P11 is a web-based Online Skill Assessment and Certification Platform enabling organizations and instructors to administer timed multiple-choice assessments across technical skill categories, automatically evaluate candidate submissions, issue tamper-evident PDF certificates with unique verification IDs and QR codes, and provide public credential verification.

---

## 2. Functional Requirements

### 2.1 Authentication & Role-Based Access Control (RBAC)
- **FR-AUTH-01**: Users can register with full name, email, and password; passwords must be securely hashed before storage.
- **FR-AUTH-02**: Users can authenticate with email and password to receive a signed JWT access token containing `sub` (user ID) and `role` (`admin` or `candidate`).
- **FR-AUTH-03**: The system enforces strict RBAC across all API endpoints and UI routes:
  - **Admin**: Full access to skill categories, assessments, question bank, analytics, and attempt/certificate oversight.
  - **Candidate**: Access to published assessments, taking timed attempts, viewing personal results, downloading earned certificates, and viewing personal dashboard history.
  - **Public (Unauthenticated)**: Access to registration, login, and public certificate verification (`/verify/{cert_id}`).
- **FR-AUTH-04**: Authenticated users can retrieve their current profile (`/api/auth/me`) and log out on the client by discarding the token.

### 2.2 Skill Categories
- **FR-SKILL-01**: Admins can create, read, update, and delete (or archive) skill categories (e.g., Python, React, SQL, Cloud Fundamentals) with a unique name, slug, and description.
- **FR-SKILL-02**: Candidates can browse active skill categories and filter available assessments by skill category.

### 2.3 Question Bank Management
- **FR-QBANK-01**: Admins can create, edit, and delete MCQ questions belonging to an assessment (or skill), specifying question prompt, difficulty (`easy`, `medium`, `hard`), points/weight, and display order or randomization eligibility.
- **FR-QBANK-02**: Each question supports multiple answer options (minimum 2, typically 4) with exactly one option marked as `is_correct = true`.
- **FR-QBANK-03**: Correct answer flags (`is_correct`) must **never** be exposed in API responses sent to candidates during an active attempt.

### 2.4 Timed MCQ Assessment Engine
- **FR-ASSESS-01**: Admins can create and configure assessments linked to a skill category, setting title, description, duration in minutes, passing percentage (e.g., 70%), question count, and `is_published` status.
- **FR-ASSESS-02**: Candidates can view published assessments along with metadata (skill, duration, passing score, question count).
- **FR-ASSESS-03**: Starting an assessment creates a server-side `attempts` record with `started_at`, server-computed `expires_at` (`started_at + duration_minutes`), and `status = 'in_progress'`.
- **FR-ASSESS-04**: A candidate cannot have multiple simultaneous `in_progress` attempts for the same assessment; resuming an active, unexpired attempt returns the existing attempt and remaining server-calculated time.
- **FR-ASSESS-05**: Candidates can save/update selected answers per question during an active attempt (`upsert` into `attempt_answers`) with immediate persistence so page refreshes do not lose progress.
- **FR-ASSESS-06**: The frontend displays a live countdown timer synchronized with server `expires_at` and automatically triggers submission when time reaches zero.

### 2.5 Auto-Evaluation & Scoring
- **FR-EVAL-01**: Upon manual submission or timer expiration, the backend locks the attempt (`status = 'submitted'` or `'expired'`), evaluates all saved answers against `options.is_correct`, and calculates `score`, `total_points`, `percentage`, and `passed` (`percentage >= pass_percentage`).
- **FR-EVAL-02**: Submissions received after `expires_at + grace_window` (e.g., 5 seconds for network latency) are auto-finalized using only answers saved before expiry; late answer mutations are rejected (`403`/`409`).
- **FR-EVAL-03**: Once evaluated, candidates see a detailed score breakdown (score, percentage, pass/fail status, time taken, and optional per-question review).

### 2.6 Automated PDF Certificate with Unique ID & QR Code
- **FR-CERT-01**: When a candidate passes an assessment (`passed = true`), the system automatically generates (or allows on-demand generation with idempotency) a single certificate record per passing attempt with a globally unique `cert_code` (e.g., `P11-YYYYMMDD-XXXXXXXX` or UUID-based code).
- **FR-CERT-02**: The backend generates a downloadable PDF certificate using **ReportLab** containing:
  - Candidate full name
  - Assessment title and skill category
  - Score / percentage achieved and issue date
  - Unique Certificate ID (`cert_code`)
  - Embedded QR code (generated with Python `qrcode`) pointing to `{FRONTEND_URL}/verify/{cert_code}`.
- **FR-CERT-03**: Candidates can download their PDF certificate from the results page or Candidate Dashboard.

### 2.7 Public Certificate Verification (`/verify/{cert_id}`)
- **FR-VER-01**: Any unauthenticated visitor or employer can navigate to `/verify/{cert_id}` (or scan the QR code) to verify certificate authenticity.
- **FR-VER-02**: The verification endpoint (`GET /api/certificates/verify/{cert_id}`) returns verification status (`valid` / `revoked` / `not_found`), candidate name, skill category, assessment title, score percentage, and issued timestamp without exposing sensitive PII (such as email or internal IDs).
- **FR-VER-03**: Admins can revoke a certificate (setting `is_revoked = true` and `revoked_at`), which immediately reflects on `/verify/{cert_id}`.

### 2.8 Candidate Dashboard
- **FR-DASH-01**: Candidates see a personalized dashboard displaying available assessments, in-progress attempts (with resume link), completed attempts with scores/status, and all earned certificates with direct PDF download and verification links.

### 2.9 Admin Analytics & Management Console
- **FR-ADMIN-01**: Admins have a dedicated dashboard displaying platform KPIs: total candidates, total assessments, total attempts, overall pass rate, certificates issued, and per-assessment performance breakdowns (attempt count, average score, pass rate).
- **FR-ADMIN-02**: Admins can inspect recent candidate attempts and certificate statuses.

---

## 3. Non-Functional Requirements

### 3.1 Security
- **NFR-SEC-01**: Passwords hashed using `bcrypt` (via `passlib` or `bcrypt`) with per-user salts; plaintext passwords never logged or stored.
- **NFR-SEC-02**: JWT tokens signed with HS256 using an environment-managed secret (`JWT_SECRET_KEY`) and bounded expiration (`ACCESS_TOKEN_EXPIRE_MINUTES`).
- **NFR-SEC-03**: All database queries use parameterized ORM/SQL queries to prevent SQL injection.
- **NFR-SEC-04**: CORS restricted to configured `FRONTEND_URL` origins; sensitive configuration stored strictly in `.env`.
- **NFR-SEC-05**: Answer keys (`is_correct`) stripped from candidate-facing payloads until attempt completion (and only returned if review mode allows).

### 3.2 Timer Integrity & Anti-Tampering
- **NFR-TIME-01**: The backend is the single source of truth for assessment timing (`started_at`, `expires_at`, `NOW()` in PostgreSQL/UTC). Client-side clocks cannot extend an attempt.
- **NFR-TIME-02**: Answer saving endpoints validate `attempt.status == 'in_progress'` and `current_utc_time <= attempt.expires_at`.
- **NFR-TIME-03**: Attempt submission is idempotent: submitting an already-submitted attempt returns the finalized result without re-scoring or issuing duplicate certificates.

### 3.3 Performance
- **NFR-PERF-01**: Standard API read/write endpoints respond in < 300 ms under normal load (up to 100 concurrent candidates).
- **NFR-PERF-02**: PDF + QR generation completes in < 1.5 seconds per request and streams directly or serves via cached/generated bytes.
- **NFR-PERF-03**: Database foreign keys and lookup columns (`email`, `cert_code`, `attempt_id`, `assessment_id`) are indexed.

### 3.4 Reliability & Data Integrity
- **NFR-REL-01**: PostgreSQL transactions guarantee atomic evaluation of attempt scores and certificate issuance.
- **NFR-REL-02**: Database constraints (`CHECK`, `UNIQUE`, `FOREIGN KEY`, `ON DELETE`) prevent orphaned options, duplicate certificates per attempt, or invalid status transitions.
- **NFR-REL-03**: Graceful error handling returns structured JSON error responses (`detail`, HTTP status codes) without leaking stack traces in production.

### 3.5 Responsiveness & Usability
- **NFR-UX-01**: Responsive React + Tailwind CSS UI supporting desktop (1280px+), tablet, and mobile viewports cleanly.
- **NFR-UX-02**: Clear visual timer states (normal, warning < 5 min, critical < 1 min) and accessible form controls for MCQ navigation.
- **NFR-UX-03**: Printable/clean layout on the public `/verify/{cert_id}` verification page.
