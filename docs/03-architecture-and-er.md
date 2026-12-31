# P11: System Architecture, ER Diagram & REST API Contract

## 1. High-Level System Architecture

```mermaid
flowchart LR
    subgraph Client["Client Browser (Windows / Desktop / Mobile)"]
        UI["React + TypeScript + Vite + Tailwind CSS"]
    end

    subgraph Backend["FastAPI Backend (Python)"]
        API["REST API Routers (Auth, Skills, Assessments, Attempts, Certificates, Admin)"]
        RBAC["JWT Auth & RBAC Middleware"]
        Eval["Auto-Evaluation & Timer Service"]
        CertGen["PDF & QR Generator (ReportLab + qrcode)"]
    end

    subgraph Data["Database Layer"]
        PG["PostgreSQL / Supabase"]
    end

    UI -->|"HTTPS / JSON + Bearer JWT"| API
    API --> RBAC
    API --> Eval
    API --> CertGen
    RBAC --> PG
    Eval --> PG
    CertGen --> PG
    CertGen -.->|"QR encodes /verify/{cert_id}"| UI
```

### Architectural Highlights
- **Stateless Auth**: JWT tokens carry user identity and role (`admin` / `candidate`), verified on every protected FastAPI route.
- **Server-Authoritative Timer**: Attempt deadlines (`expires_at`) are calculated and enforced in PostgreSQL/FastAPI UTC timestamps.
- **On-Demand / Transactional Certification**: Passing attempts trigger transactional `certificates` row creation; PDF bytes are rendered cleanly via ReportLab with an embedded `qrcode` PNG pointing to the public React verification route `/verify/{cert_id}`.

---

## 2. PostgreSQL Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    users ||--o{ attempts : "takes"
    users ||--o{ certificates : "earns"
    skills ||--o{ assessments : "categorizes"
    assessments ||--o{ questions : "contains"
    assessments ||--o{ attempts : "has"
    assessments ||--o{ certificates : "grants"
    questions ||--o{ options : "offers"
    questions ||--o{ attempt_answers : "answered_in"
    options ||--o{ attempt_answers : "selected_in"
    attempts ||--o{ attempt_answers : "records"
    attempts ||--o| certificates : "issues"

    users {
        uuid id PK
        varchar full_name
        varchar email UK
        varchar password_hash
        varchar role
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    skills {
        uuid id PK
        varchar name UK
        varchar slug UK
        text description
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    assessments {
        uuid id PK
        uuid skill_id FK
        varchar title
        text description
        integer duration_minutes
        numeric pass_percentage
        boolean is_published
        timestamptz created_at
        timestamptz updated_at
    }

    questions {
        uuid id PK
        uuid assessment_id FK
        text prompt
        varchar difficulty
        integer points
        integer order_index
        timestamptz created_at
        timestamptz updated_at
    }

    options {
        uuid id PK
        uuid question_id FK
        text option_text
        boolean is_correct
        integer order_index
        timestamptz created_at
    }

    attempts {
        uuid id PK
        uuid user_id FK
        uuid assessment_id FK
        varchar status
        timestamptz started_at
        timestamptz expires_at
        timestamptz submitted_at
        integer score
        integer total_points
        numeric percentage
        boolean passed
        timestamptz created_at
    }

    attempt_answers {
        uuid id PK
        uuid attempt_id FK
        uuid question_id FK
        uuid selected_option_id FK
        boolean is_correct
        timestamptz answered_at
    }

    certificates {
        uuid id PK
        varchar cert_code UK
        uuid attempt_id FK
        uuid user_id FK
        uuid assessment_id FK
        numeric score_percentage
        boolean is_revoked
        text revocation_reason
        timestamptz issued_at
        timestamptz revoked_at
    }
```

---

## 3. REST API Contract

All endpoints are prefixed under `/api` except `/health`. Protected endpoints require `Authorization: Bearer <token>`.

### 3.1 System & Health
| Method | Endpoint | Auth Role | Request Summary | Response Summary |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/health` | Public | None | `200 OK` `{ "status": "ok" }` |

### 3.2 Authentication
| Method | Endpoint | Auth Role | Request Summary | Response Summary |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | `{ full_name, email, password }` | `201 Created` `{ user: { id, full_name, email, role } }` |
| `POST` | `/api/auth/login` | Public | `{ email, password }` | `200 OK` `{ access_token, token_type, user }` |
| `GET` | `/api/auth/me` | Candidate / Admin | Bearer JWT | `200 OK` `{ id, full_name, email, role, created_at }` |

### 3.3 Skill Categories
| Method | Endpoint | Auth Role | Request Summary | Response Summary |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/skills` | Public | Optional `?active_only=true` | `200 OK` `[{ id, name, slug, description, is_active }]` |
| `POST` | `/api/skills` | Admin | `{ name, slug?, description? }` | `201 Created` Skill object |
| `PUT` | `/api/skills/{skill_id}` | Admin | `{ name?, description?, is_active? }` | `200 OK` Updated skill object |
| `DELETE` | `/api/skills/{skill_id}` | Admin | Path `skill_id` | `204 No Content` |

### 3.4 Assessments & Question Bank
| Method | Endpoint | Auth Role | Request Summary | Response Summary |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/assessments` | Candidate / Admin | Optional `?skill_id=` (Candidates see published only) | `200 OK` `[{ id, title, skill, duration_minutes, pass_percentage, question_count, is_published }]` |
| `GET` | `/api/assessments/{assessment_id}` | Candidate / Admin | Path `assessment_id` | `200 OK` Assessment metadata (questions omitted for candidates until start) |
| `POST` | `/api/assessments` | Admin | `{ skill_id, title, description, duration_minutes, pass_percentage, is_published }` | `201 Created` Assessment object |
| `PUT` | `/api/assessments/{assessment_id}` | Admin | Partial/full assessment fields | `200 OK` Updated assessment object |
| `DELETE` | `/api/assessments/{assessment_id}` | Admin | Path `assessment_id` | `204 No Content` |
| `GET` | `/api/assessments/{assessment_id}/questions` | Admin | Path `assessment_id` | `200 OK` List of questions with options including `is_correct` |
| `POST` | `/api/assessments/{assessment_id}/questions` | Admin | `{ prompt, difficulty, points, order_index?, options: [{ option_text, is_correct }] }` | `201 Created` Question with options |
| `PUT` | `/api/questions/{question_id}` | Admin | `{ prompt?, difficulty?, points?, options? }` | `200 OK` Updated question with options |
| `DELETE` | `/api/questions/{question_id}` | Admin | Path `question_id` | `204 No Content` |

### 3.5 Assessment Attempts & Auto-Evaluation
| Method | Endpoint | Auth Role | Request Summary | Response Summary |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/assessments/{assessment_id}/start` | Candidate | Path `assessment_id` | `201 Created` / `200 OK` `{ attempt_id, started_at, expires_at, remaining_seconds, questions: [{ id, prompt, points, options: [{ id, option_text }] }], saved_answers }` |
| `PUT` | `/api/attempts/{attempt_id}/answers` | Candidate | `{ question_id, selected_option_id }` | `200 OK` `{ question_id, selected_option_id, answered_at }` |
| `POST` | `/api/attempts/{attempt_id}/submit` | Candidate | Path `attempt_id` | `200 OK` `{ attempt_id, status, score, total_points, percentage, passed, certificate_code? }` |
| `GET` | `/api/attempts/me` | Candidate | Optional `?status=` | `200 OK` Candidate's attempt history list |
| `GET` | `/api/attempts/{attempt_id}/result` | Candidate / Admin | Path `attempt_id` | `200 OK` Detailed score summary, answers review, and certificate info |

### 3.6 Certificates & Public Verification
| Method | Endpoint | Auth Role | Request Summary | Response Summary |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/certificates/me` | Candidate | Bearer JWT | `200 OK` List of earned certificates (`cert_code`, assessment, score, `issued_at`, `is_revoked`) |
| `GET` | `/api/certificates/{cert_code}/pdf` | Candidate / Admin | Path `cert_code` | `200 OK` `application/pdf` binary stream |
| `GET` | `/api/certificates/verify/{cert_code}` | Public | Path `cert_code` | `200 OK` `{ valid, status, cert_code, candidate_name, skill_name, assessment_title, score_percentage, issued_at, revoked_at? }` |
| `PATCH` | `/api/admin/certificates/{cert_code}/revoke` | Admin | `{ reason? }` | `200 OK` `{ cert_code, is_revoked: true, revoked_at }` |

### 3.7 Admin Analytics & Oversight
| Method | Endpoint | Auth Role | Request Summary | Response Summary |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/admin/analytics` | Admin | Optional date/skill filters | `200 OK` `{ total_candidates, total_assessments, total_attempts, overall_pass_rate, certificates_issued, assessment_stats: [...] }` |
| `GET` | `/api/admin/attempts` | Admin | Optional `?assessment_id=&status=&search=` | `200 OK` Paginated attempts with candidate and score details |
