# Employee Wellbeing Platform — Phased Development Plan

> Project: 417-employee-wellbeing-platform · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and `data-model-suggestion-1..4.md`. The chosen data architecture is **Data Model Suggestion 3 (Hybrid Relational + JSONB on PostgreSQL)** as the operational store, augmented with **FHIR-conformant export** (from Suggestion 4) for the clinical interoperability surface. Suggestion 3 was chosen over pure normalisation (1) because tenant-specific config, AI-generated care recommendations, and device payloads vary too much for rigid schemas; over event-sourcing (2) because the operational complexity is not justified for an MVP; and over full FHIR-native (4) because FHIR is needed only at the export boundary, not as the internal write model. FHIR resources are *projected* on demand.

The core value proposition — unified mental, financial, and physical wellbeing with AI care routing and aggregate burnout analytics, deployable self-hosted for data residency — ships incrementally. The clinically load-bearing capability (screener → care pathway) lands in Phase 4.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---|---|---|
| Primary language | Python 3.12 | The differentiating features (AI care routing, burnout prediction from passive signals, FHIR projection, clinical scoring) are data/ML-heavy; the Python ecosystem has the strongest libraries for LLM orchestration, scoring, and healthcare data (`fhir.resources`). |
| API framework | FastAPI | Native OpenAPI 3.1 generation (required by `standards.md` for the developer portal), Pydantic v2 validation, async support for LLM and webhook I/O, mature OAuth2 security utilities. |
| Data validation | Pydantic v2 | Enforces request/response schemas, drives JSON Schema (Draft 2020-12) generation, validates JSONB payload shapes before they hit the database. |
| ORM / DB access | SQLAlchemy 2.0 (async) + Alembic | Async engine pairs with FastAPI; Alembic gives version-controlled migrations. SQLAlchemy supports both relational columns and `JSONB` natively. |
| Primary database | PostgreSQL 16 | Hybrid relational + `JSONB`, Row-Level Security for tenant isolation, `pgcrypto`/TDE-adjacent encryption, time-partitioning for audit and activity logs, full-text search for provider/resource directories. Per Suggestion 3. |
| Analytics store | TimescaleDB extension on the same PostgreSQL | Hypertables for `burnout_signals` and `activity_logs` give time-series aggregation performance without a second database technology — addresses Suggestion 1's analytics-ceiling con while keeping single-DB ops. |
| Cache / session / queue broker | Redis 7 | Reward-point balances, session state, rate limiting, and Celery broker. |
| Task queue | Celery 5 (Redis broker) | Async workloads: HRIS file ingestion, device sync polling, burnout recomputation, LLM care-routing calls, outcomes-report generation. |
| LLM access | Pluggable provider via `litellm` (default Anthropic Claude) | Care routing, manager conversation guides, and outcomes-report narration. `litellm` abstracts provider so self-hosted deployments can point at a private endpoint. |
| AI grounding | MCP server (internal) wrapping content library + care-pathway logic | Per `standards.md`; keeps the AI companion grounded in structured programme data, reducing hallucination for clinical-adjacent guidance. |
| Auth (member) | OAuth 2.0 / OIDC (RFC 6749, RFC 7519) via `authlib` | API + member session tokens are JWTs; standard, interoperable. |
| Auth (enterprise SSO) | SAML 2.0 + OIDC via `python3-saml` / `authlib` | Enterprise IdPs require both (per `standards.md`). |
| Provisioning | SCIM 2.0 (RFC 7644) endpoint | Real-time provisioning — the documented integration advantage over incumbents who use batch SFTP. |
| Clinical interop | HL7 FHIR R4 via `fhir.resources` | PHQ-9/GAD-7 → `Questionnaire`/`QuestionnaireResponse`, care pathway → `CarePlan`, profile → `Patient`. Export-only projection. |
| Frontend | Next.js 14 (App Router, TypeScript) + Tailwind + shadcn/ui | Three surfaces: member portal, HR/manager admin dashboard, developer portal. SSR for fast deskless access; WCAG 2.2 AA target. |
| Mobile / deskless | Responsive PWA + SMS fallback (Twilio adapter) | Addresses the underserved deskless/frontline gap without a separate native app for v1. |
| Containerisation | Docker + docker-compose | Self-hosted data-residency deployment is a non-negotiable requirement; compose bundles API, workers, Postgres/Timescale, Redis. |
| Testing | pytest + pytest-asyncio + httpx + testcontainers | Unit, mocked integration, and real-dependency integration (Postgres/Redis via testcontainers). |
| Code quality | ruff (lint+format), mypy (strict), bandit (security) | Single fast toolchain; bandit enforces OWASP-relevant checks on PHI-handling code. |
| Package manager | uv (with `pyproject.toml`) | Fast, reproducible locking. |
| Secrets / encryption | `pgcrypto` for column-level PHI encryption; envelope keys via env/KMS | HIPAA AES-256 at rest; field-level for the most sensitive clinical free-text. |
| API docs | OpenAPI 3.1 (FastAPI-generated) + Redoc developer portal | Required differentiator per `research.md`; OAS 3.1 per `standards.md`. |

### Project Structure

```
employee-wellbeing-platform/
├── pyproject.toml
├── uv.lock
├── Dockerfile
├── docker-compose.yml
├── alembic.ini
├── .env.example
├── README.md
├── migrations/                      # Alembic revisions
│   └── versions/
├── src/
│   └── ewp/
│       ├── main.py                  # FastAPI app factory, router mounting
│       ├── config.py                # Pydantic Settings (env-driven)
│       ├── db/
│       │   ├── engine.py            # async engine, session factory
│       │   ├── base.py              # declarative base, mixins (TenantMixin, TimestampMixin)
│       │   ├── rls.py               # session-var RLS context manager
│       │   └── models/              # SQLAlchemy models grouped by domain
│       │       ├── identity.py
│       │       ├── clinical.py
│       │       ├── care.py
│       │       ├── engagement.py
│       │       ├── burnout.py
│       │       ├── financial.py
│       │       ├── rewards.py
│       │       └── compliance.py
│       ├── schemas/                 # Pydantic request/response + JSONB payload models
│       ├── api/
│       │   ├── deps.py              # auth, current_user, current_org, role guards
│       │   ├── v1/
│       │   │   ├── auth.py
│       │   │   ├── assessments.py
│       │   │   ├── care.py
│       │   │   ├── challenges.py
│       │   │   ├── activities.py
│       │   │   ├── burnout.py
│       │   │   ├── financial.py
│       │   │   ├── rewards.py
│       │   │   ├── admin_analytics.py
│       │   │   ├── manager.py
│       │   │   └── compliance.py
│       │   ├── scim/                # SCIM 2.0 endpoints
│       │   └── fhir/                # FHIR R4 export endpoints
│       ├── domain/                  # business logic (framework-agnostic)
│       │   ├── scoring.py           # PHQ-9/GAD-7/WHO-5 scoring + severity bands
│       │   ├── care_routing.py      # rule engine + LLM router
│       │   ├── burnout.py           # signal ingestion, composite score, aggregation
│       │   ├── rewards.py           # point earn/redeem ledger
│       │   └── outcomes.py          # ROI / clinical-trend report generation
│       ├── integrations/
│       │   ├── hris/                # SFTP eligibility + SCIM + Workday/BambooHR
│       │   ├── devices/             # Fitbit, Apple Health, Garmin, Google Fit
│       │   ├── llm/                 # litellm wrapper, prompt templates
│       │   ├── mcp/                 # internal MCP server
│       │   └── sms/                 # Twilio adapter (deskless)
│       ├── workers/                 # Celery tasks
│       │   ├── celery_app.py
│       │   ├── ingestion.py
│       │   ├── device_sync.py
│       │   ├── burnout_jobs.py
│       │   └── reports.py
│       ├── security/
│       │   ├── jwt.py
│       │   ├── saml.py
│       │   ├── oidc.py
│       │   ├── crypto.py            # pgcrypto helpers, envelope encryption
│       │   └── audit.py             # append-only audit writer
│       └── content/                 # seeded wellness content, instrument definitions
├── frontend/                        # Next.js app (member, admin, developer portals)
│   ├── app/
│   ├── components/
│   └── lib/
├── seeds/                           # PHQ-9/GAD-7/WHO-5 questions, sample content, fixtures
└── tests/
    ├── unit/
    ├── integration/
    ├── e2e/
    └── fixtures/
```

The structure groups by concern (domain logic, API, integrations, workers) so every phase adds files without restructuring.

---

## Phase 1: Foundation, Multi-Tenancy & Compliance Spine

### Purpose
Establish the project skeleton, configuration, database with Row-Level Security tenant isolation, the append-only audit log, and the encryption helpers. Because this is health data, the compliance spine (audit, consent, encryption, RLS) is foundational rather than bolted on later — every subsequent phase writes through it. After this phase the app boots, connects to Postgres, isolates tenants at the DB layer, and records auditable access.

### Tasks

#### 1.1 — Project scaffold & configuration

**What**: Create the FastAPI app factory, `pyproject.toml`, Docker/compose, and env-driven settings.

**Design**:
- `config.py` using `pydantic_settings.BaseSettings`:
```python
class Settings(BaseSettings):
    environment: Literal["dev", "staging", "prod"] = "dev"
    database_url: str
    redis_url: str
    jwt_secret: str
    jwt_algorithm: str = "HS256"
    access_token_ttl_seconds: int = 3600
    data_residency_region: Literal["us", "eu", "apac"] = "us"
    llm_provider: str = "anthropic/claude-3-7-sonnet"
    phi_encryption_key: str            # base64 32-byte key for envelope encryption
    tls_required: bool = True
    model_config = SettingsConfigDict(env_prefix="EWP_", env_file=".env")
```
- `main.py`: `create_app()` builds the FastAPI instance, mounts `/api/v1`, `/scim/v2`, `/fhir/r4`, adds CORS, request-ID middleware, and a `/healthz` endpoint returning `{"status":"ok","db":bool,"redis":bool}`.
- `docker-compose.yml` services: `api`, `worker`, `postgres` (TimescaleDB image `timescale/timescaledb:2.x-pg16`), `redis`.
- Enforce TLS-min headers (HSTS) via middleware when `tls_required`.

**Testing**:
- `Unit: Settings loads from env with EWP_ prefix → correct typed values; missing database_url → ValidationError naming the field.`
- `Integration (real, testcontainers): GET /healthz with Postgres+Redis up → 200 {"status":"ok","db":true,"redis":true}.`
- `Integration: docker compose build → image builds; container starts and /healthz returns 200.`

#### 1.2 — Base models, tenancy mixins & migrations

**What**: Declarative base, shared mixins, and the `organizations`/`users`/`employee_profiles` tables with Alembic baseline migration.

**Design**:
- Mixins in `db/base.py`:
```python
class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(server_default=func.now(), onupdate=func.now())

class TenantMixin:
    organization_id: Mapped[UUID] = mapped_column(ForeignKey("organizations.id"), index=True)
```
- `organizations`, `users`, `employee_profiles` per Suggestion 3's relational core (columns: org slug, `subscription_tier`, `data_residency_region`, `hipaa_baa_signed`; user `role` enum employee/manager/hr_admin/org_admin/system_admin, `sso_provider_id`, `sso_subject`; profile `department`, `location`, `manager_user_id`, `is_deskless`, `language_pref`). Add a tenant-scoped `settings JSONB` column on `organizations` for tenant-specific config (the JSONB-flexibility of Suggestion 3).
- Composite index `(organization_id, id)` and `(organization_id, email)` unique on users.

**Testing**:
- `Unit: TenantMixin adds organization_id column with FK and index.`
- `Integration (real): alembic upgrade head → tables exist; insert org + user with duplicate (org,email) → IntegrityError.`

#### 1.3 — Row-Level Security context

**What**: Postgres RLS policies plus a session context manager that sets `app.current_org`, `app.current_user`, `app.current_role`.

**Design**:
- `db/rls.py`:
```python
@asynccontextmanager
async def tenant_session(session: AsyncSession, org_id: UUID, user_id: UUID, role: str):
    await session.execute(text("SET LOCAL app.current_org = :o"), {"o": str(org_id)})
    await session.execute(text("SET LOCAL app.current_user = :u"), {"u": str(user_id)})
    await session.execute(text("SET LOCAL app.current_role = :r"), {"r": role})
    yield session
```
- Migration enables RLS on every `TenantMixin` table with policy `organization_id = current_setting('app.current_org')::uuid`. Clinical tables additionally restrict row visibility to `user_id = current_setting('app.current_user')::uuid OR current_setting('app.current_role') IN ('hr_admin','org_admin')` (per Suggestion 1's policy pattern).
- DB connection role is non-superuser so RLS is enforced (superusers bypass RLS).

**Testing**:
- `Integration (real): two orgs each with a user; query under org A context → only org A rows returned.`
- `Integration (real): employee context selecting another employee's assessment → 0 rows; hr_admin context → rows visible.`
- `Integration (real): no app.current_org set → query returns 0 rows (fail-closed).`

#### 1.4 — Audit log & consent records

**What**: Append-only `audit_log` (monthly partitioned) and `consent_records`, with a writer helper used by all PHI access paths.

**Design**:
- Tables per Suggestion 1 (`audit_log`: action enum incl. `phi_access`/`phi_export`/`consent_granted`/`consent_revoked`/`data_deletion_requested`, `resource_type`, `resource_id`, `ip_address INET`, `metadata JSONB`; `consent_records`: `consent_type`, `granted`, `consent_version`, timestamps).
- `audit_log` partitioned by month via TimescaleDB or native partitioning; REVOKE UPDATE/DELETE from app role.
- `security/audit.py`:
```python
async def record_audit(session, *, org_id, user_id, action: AuditAction,
                       resource_type: str, resource_id: UUID | None,
                       request: Request, metadata: dict | None = None) -> None: ...
```

**Testing**:
- `Unit: record_audit builds row with ip from request, action enum validated.`
- `Integration (real): attempt UPDATE on audit_log under app role → permission denied.`
- `Integration (real): grant then revoke consent → two consent_records rows; latest reflects revoked_at.`

#### 1.5 — Field-level encryption helpers

**What**: Envelope encryption utilities for the most sensitive clinical free-text and credentials.

**Design**:
- `security/crypto.py` using `cryptography` Fernet/AES-GCM with the `phi_encryption_key` as the key-encryption key; per-field data keys stored encrypted alongside ciphertext. Provide a SQLAlchemy `EncryptedString` TypeDecorator.
```python
class EncryptedString(TypeDecorator):
    impl = LargeBinary
    def process_bind_param(self, value, dialect): return encrypt(value)
    def process_result_value(self, value, dialect): return decrypt(value)
```

**Testing**:
- `Unit: encrypt→decrypt round-trips UTF-8 and empty string; ciphertext != plaintext.`
- `Unit: decrypt with wrong key → InvalidToken raised, not silent.`
- `Integration (real): persist model with EncryptedString field → raw DB bytes are not the plaintext; ORM read returns plaintext.`

---

## Phase 2: Authentication, SSO & Authorization

### Purpose
Provide member authentication (OIDC/JWT) and enterprise SSO (SAML 2.0 + OIDC), plus role-based authorization guards. This unblocks every protected endpoint and satisfies the SSO table-stakes requirement. After this phase, employees and admins can authenticate and the API enforces role boundaries.

### Tasks

#### 2.1 — JWT issuance & member auth

**What**: Password and token-refresh flows issuing JWT access tokens (RFC 7519).

**Design**:
- `POST /api/v1/auth/login` → body `{email, password}` → `{access_token, refresh_token, token_type:"bearer", expires_in}`. Passwords hashed with `argon2`.
- JWT claims: `sub` (user id), `org` (organization_id), `role`, `exp`, `iat`, `jti`.
- `api/deps.py`:
```python
async def current_principal(token = Depends(oauth2_scheme)) -> Principal: ...
def require_roles(*roles: str) -> Callable: ...  # FastAPI dependency factory
```

**Testing**:
- `Unit: valid credentials → JWT with correct sub/org/role claims.`
- `Unit: expired token → 401 with WWW-Authenticate header.`
- `Integration (mocked): require_roles("hr_admin") on endpoint, employee token → 403.`

#### 2.2 — OIDC SSO

**What**: OIDC authorization-code login against an enterprise IdP (OpenID Connect 1.0).

**Design**:
- `GET /api/v1/auth/oidc/{org_slug}/login` → redirect to IdP; `GET /api/v1/auth/oidc/{org_slug}/callback` → validate ID token, match/provision user by `sso_subject`, issue platform JWT.
- Per-org IdP config in `organizations.settings` JSONB (`oidc.issuer`, `client_id`, `client_secret` encrypted).

**Testing**:
- `Integration (mocked IdP): valid code+state → user resolved by sso_subject, JWT issued.`
- `Integration (mocked): state mismatch → 400, no session created.`

#### 2.3 — SAML 2.0 SSO

**What**: SP-initiated SAML 2.0 login for legacy enterprise IdPs.

**Design**:
- `POST /api/v1/auth/saml/{org_slug}/acs` consumes the SAML assertion (signature validated against org metadata), maps NameID → `sso_subject`. Uses `python3-saml`.

**Testing**:
- `Integration (fixture): valid signed assertion → JWT issued.`
- `Integration (fixture): tampered assertion signature → 401, audit `phi_access` not written.`

---

## Phase 3: Clinical Assessments & Scoring Engine

### Purpose
Deliver the onboarding clinical screener (PHQ-9, GAD-7, WHO-5) with validated public-domain instruments, response capture, and deterministic scoring with severity banding. This is the clinical foundation that drives care routing in Phase 4 and outcomes reporting in Phase 8. After this phase, an employee can complete a screener and receive a scored, banded result.

### Tasks

#### 3.1 — Instrument seeding & versioning

**What**: Seed `assessment_instruments`, `assessment_questions` (multilingual), and scoring metadata for PHQ-9, GAD-7, WHO-5.

**Design**:
- Tables per Suggestion 1 plus a `scoring_bands JSONB` column on `assessment_instruments` (Suggestion 3 flexibility) defining severity thresholds:
```json
{"PHQ-9":[{"min":0,"max":4,"level":"minimal"},{"min":5,"max":9,"level":"mild"},
{"min":10,"max":14,"level":"moderate"},{"min":15,"max":19,"level":"moderately_severe"},
{"min":20,"max":27,"level":"severe"}]}
```
- Seed `seeds/instruments/` with English + at least one validated translation placeholder; `standards.md` requires validated (not machine) translations — seed loader records `validated: bool` per language.
- PHQ-9 item 9 (self-harm) flagged `is_safety_item: true` in question metadata.

**Testing**:
- `Unit: seed loader → 9 PHQ-9 questions, 7 GAD-7, 5 WHO-5 with correct order and min/max 0-3 (WHO-5 0-5).`
- `Integration (real): re-running seed is idempotent (upsert by code+version+language).`

#### 3.2 — Assessment session lifecycle

**What**: Start, answer, and complete an assessment session.

**Design**:
- State machine `in_progress → completed | abandoned`.
- `POST /api/v1/assessments` `{instrument_code}` → creates session, returns questions in member's `language_pref`.
- `PUT /api/v1/assessments/{id}/responses` `{question_id, value}` (idempotent upsert per `(session,question)`).
- `POST /api/v1/assessments/{id}/complete` → validates all questions answered, computes score, writes `total_score`, `severity_level`, sets `completed_at`. Writes `phi_access` audit.

**Testing**:
- `Unit: completing with a missing answer → 422 listing unanswered question_ids.`
- `Integration (real): full PHQ-9 all-3 responses → total_score 27, severity "severe".`
- `Integration (real): completing an already-completed session → 409.`

#### 3.3 — Scoring engine & safety triage

**What**: `domain/scoring.py` deterministic scoring and a safety-flag for PHQ-9 item 9.

**Design**:
```python
@dataclass
class ScoreResult:
    instrument: str
    total: int
    severity: str
    safety_flag: bool          # PHQ-9 q9 > 0
    recommended_priority: Literal["standard","elevated","urgent","crisis"]

def score(instrument: AssessmentInstrument, responses: dict[int,int]) -> ScoreResult: ...
```
- `safety_flag` set when PHQ-9 item 9 response > 0 → `recommended_priority` forced to at least `urgent`; severe band → `crisis` surfaces crisis resources immediately.

**Testing**:
- `Unit: PHQ-9 q9=2, others 0 → safety_flag True, priority "urgent".`
- `Unit: GAD-7 sum=15 → severity "severe" per band table.`
- `Unit: WHO-5 raw 13 → percentage *4 = 52; banding correct.`

---

## Phase 4: AI Care Routing & Care Pathways

### Purpose
Implement the platform's headline differentiator: natural-language symptom intake routed to the right care type and urgency, producing a `care_pathway`. Combines a deterministic rule layer (always authoritative for safety) with an LLM classifier grounded via the internal MCP server. After this phase, a completed screener plus a free-text description yields a recommended, auditable care pathway.

### Tasks

#### 4.1 — Care pathway model & rule layer

**What**: `care_pathways` table and a deterministic routing rule engine.

**Design**:
- Table per Suggestion 1 (`pathway_type` self_guided/coaching/therapy/psychiatry/crisis/financial/legal, `status`, `priority_level`, `triggered_by_assessment_id`) plus `routing_rationale JSONB` (Suggestion 3) storing the explanation and signal inputs.
- `domain/care_routing.py` rule precedence (deterministic wins over LLM):
```
if safety_flag or severity == "severe": crisis/psychiatry, priority=crisis
elif severity == "moderately_severe": therapy, priority=urgent
elif severity == "moderate": therapy, priority=elevated
elif severity == "mild": coaching, priority=standard
else: self_guided, priority=standard
```

**Testing**:
- `Unit: severe PHQ-9 → pathway_type in {crisis,psychiatry}, priority crisis.`
- `Unit: mild → coaching, standard.`

#### 4.2 — LLM natural-language router (MCP-grounded)

**What**: NL intake refines care-type/urgency within bounds set by the rule layer; never downgrades a safety escalation.

**Design**:
- `integrations/llm/` prompt template (system):
```
You are a triage assistant for an employee wellbeing platform. You DO NOT diagnose.
Given a screener result (instrument, score, severity, safety_flag) and the employee's
free-text description, recommend ONE care_type from: self_guided, coaching, therapy,
psychiatry, financial, legal. You MUST NOT recommend a lower urgency than the provided
floor_priority. Output strict JSON: {care_type, urgency, rationale, confidence}.
Available programme resources (do not invent others): {mcp_resource_summary}
```
- Resource summary supplied by the internal MCP server (Phase 9 provides full server; here a minimal in-process tool returns the catalogue). Output validated against a Pydantic model; on parse failure or low confidence → fall back to rule-layer result.
- `POST /api/v1/care/route` `{assessment_id, description}` → creates `care_pathway` with `routing_rationale`.

**Testing**:
- `Integration (mocked LLM): description "panic attacks at work", moderate severity → therapy/elevated; rationale stored.`
- `Unit: LLM returns urgency below floor_priority → coerced up to floor.`
- `Integration (mocked): LLM returns invalid JSON → rule-layer fallback used, pathway still created, audit notes fallback.`

#### 4.3 — Work-life support directory

**What**: EAP-adjacent referral directory (financial, legal, childcare, eldercare).

**Design**:
- `support_resources` table (`category` enum, `region`, `title`, `description`, `contact JSONB`, `languages TEXT[]`). Postgres full-text index on title+description.
- `GET /api/v1/care/support?category=&region=&q=` → filtered, paginated (RFC 8288 `Link` header pagination).

**Testing**:
- `Integration (real): query category=childcare region=eu → only matching, region-scoped rows.`
- `Unit: pagination emits next/prev Link headers.`

---

## Phase 5: HRIS Integration, SCIM Provisioning & Eligibility

### Purpose
Connect the platform to the employer's source of truth for eligibility — both the table-stakes SFTP/REST eligibility import and the differentiating real-time SCIM 2.0 provisioning. After this phase, employees can be provisioned/deprovisioned automatically and eligibility files ingested. Depends on Phase 1–2; can be built in parallel with Phases 6–8.

### Tasks

#### 5.1 — SCIM 2.0 endpoint

**What**: SCIM 2.0 Users endpoint for real-time provisioning (RFC 7644).

**Design**:
- `/scim/v2/Users` (GET list/filter, POST create, GET/PUT/PATCH/DELETE by id) returning SCIM `urn:ietf:params:scim:schemas:core:2.0:User` resources. Bearer-token auth scoped per organization. DELETE → soft-deactivate (`users.status='deprovisioned'`), triggers consent/data handling.

**Testing**:
- `Integration (mocked): POST SCIM User → user + employee_profile created, mapped to org.`
- `Integration: DELETE SCIM User → status deprovisioned, audit recorded; subsequent login 403.`
- `Unit: SCIM filter `userName eq "x@y.com"` parsed correctly.`

#### 5.2 — SFTP / REST eligibility import

**What**: Batch eligibility ingestion as a Celery job.

**Design**:
- `workers/ingestion.py` task `ingest_eligibility(org_id, file_ref)`: parse CSV (columns email, employee_number, department, location, manager_email, hire_date, action[add/update/term]); upsert users/profiles; term → deprovision. Validation errors collected into an `ingestion_report` row (JSONB) rather than aborting whole file.
- `POST /api/v1/admin/eligibility/import` (hr_admin) enqueues job; `GET .../import/{job_id}` returns report.

**Testing**:
- `Unit: row with action=term → user marked deprovisioned.`
- `Integration (real): 100-row file, 3 malformed → 97 upserted, report lists 3 errors with line numbers.`

---

## Phase 6: Wellness Content, Challenges, Activity & Device Integrations

### Purpose
Deliver physical/holistic wellness: a self-guided content library, gamified multi-dimensional challenges, manual and device-sourced activity logging (Fitbit, Apple Health, Garmin, Google Fit). After this phase employees can consume content, join challenges, and have activity counted. Parallelisable with Phases 5, 7, 8.

### Tasks

#### 6.1 — Content library & WHO-5 wellness check

**What**: Seeded wellness content (meditation, sleep, stress) and a periodic WHO-5 wellbeing check.

**Design**:
- `content_items` table (`dimension`, `media_type`, `title`, `body/url`, `language`, `tags TEXT[]`, `metadata JSONB`). `GET /api/v1/content?dimension=&q=`.
- WHO-5 reuses the assessment engine (Phase 3) flagged as non-clinical wellness measure.

**Testing**:
- `Integration (real): filter dimension=mental → only mental items.`
- `Unit: content search matches tags and title.`

#### 6.2 — Challenges & enrollment

**What**: `wellness_challenges` and `challenge_enrollments` with progress.

**Design**:
- Tables per Suggestion 1 (`dimension`, `challenge_type`, `target_value/unit`, `reward_points`, date window). `POST /api/v1/challenges/{id}/enroll`; progress updated from activity logs (6.3) by a job.

**Testing**:
- `Unit: enroll after end_date → 422.`
- `Integration (real): activity totalling target → enrollment.completed True, reward points queued.`

#### 6.3 — Activity logging & device sync

**What**: Manual + device activity logging into a TimescaleDB hypertable.

**Design**:
- `activity_logs` as a Timescale hypertable (`source` enum manual/fitbit/apple_health/garmin/google_fit, `activity_type`, `value`, `unit`, `recorded_at`). 
- `integrations/devices/` OAuth2-with-PKCE connectors (Fitbit per `standards.md`); Apple HealthKit data pushed from the PWA client (no OAuth — permission-based). `device_connections` table stores encrypted tokens (EncryptedString).
- `workers/device_sync.py` polls connected devices, dedupes by `(user, source, activity_type, recorded_at)`.

**Testing**:
- `Unit: duplicate device sample (same user/source/type/recorded_at) → single row.`
- `Integration (mocked Fitbit): OAuth callback stores encrypted token; sync inserts steps.`
- `Integration (real): aggregate steps for a user over a week via hypertable query.`

---

## Phase 7: Rewards & Incentive Engine

### Purpose
Provide the incentive layer that drives engagement: a points ledger earned from challenge/assessment completion and a redemption flow. After this phase, participation produces balances that can be redeemed. Parallelisable with Phases 5, 6, 8.

### Tasks

#### 7.1 — Points ledger

**What**: `reward_accounts` + append-only `reward_transactions` ledger.

**Design**:
- Tables per Suggestion 1. `domain/rewards.py`:
```python
async def earn(session, user_id, org_id, points, source_type, source_id) -> None
async def redeem(session, user_id, org_id, points, catalogue_item_id) -> RedemptionResult
```
- Balance is derived/maintained transactionally; redemption is rejected if balance insufficient (row-locked to prevent double-spend). Redis caches read-only balance.

**Testing**:
- `Unit: redeem more than balance → InsufficientPoints, no transaction written.`
- `Integration (real): concurrent redemptions of full balance → exactly one succeeds (SELECT FOR UPDATE).`
- `Integration: earn from challenge completion → balance and lifetime_earned increment.`

#### 7.2 — Redemption catalogue & flow

**What**: Reward catalogue and redemption endpoint.

**Design**:
- `reward_catalogue` (`title`, `points_cost`, `category`, `region`, `metadata JSONB`). `POST /api/v1/rewards/redeem` `{catalogue_item_id}` → debits, records redemption, returns fulfilment reference.

**Testing**:
- `Integration (real): successful redeem → reward_transactions redeem row + lifetime_redeemed increment.`

---

## Phase 8: Burnout Analytics & HR/Manager Dashboards

### Purpose
Implement aggregate-only burnout/turnover-risk analytics from passive signals and the HR analytics + manager toolkit surfaces. Privacy-by-design: HR and managers see only aggregates above a minimum cohort size; never individual surveillance. After this phase, HR sees heat maps and managers get AI-drafted conversation guides. Depends on Phases 1–3; benefits from 6.

### Tasks

#### 8.1 — Signal ingestion & composite scoring

**What**: `burnout_signals` (per-user, daily) and a composite risk score.

**Design**:
- Table per Suggestion 1 as a Timescale hypertable (`calendar_density_score`, `overtime_hours`, `communication_volume`, `meeting_after_hours`, `pto_days_remaining`, `composite_risk_score`). Signals ingested via `POST /api/v1/burnout/signals` (system/integration role) or HRIS-derived job.
- `domain/burnout.py` composite = weighted, normalised blend (weights in `organizations.settings`); default weights documented. Individual signals/scores are NEVER exposed to HR/manager endpoints.

**Testing**:
- `Unit: composite score deterministic for fixed inputs and default weights; bounded 0..1.`
- `Integration (real): upsert by (user, signal_date) — second write same day updates not duplicates.`

#### 8.2 — Aggregation with k-anonymity floor

**What**: `burnout_aggregates` per department/location/segment with a minimum cohort threshold.

**Design**:
- Aggregation Celery job writes `burnout_aggregates` (`aggregation_key`, period, `avg_risk_score`, `employee_count`, `high_risk_count`, `trend_direction`). A cohort with `employee_count < MIN_COHORT (default 5)` is suppressed (returns `{suppressed:true}`), preventing re-identification (GDPR/ISO 45003 privacy-by-design).
- `GET /api/v1/admin/analytics/burnout?dimension=department&period=` (hr_admin) → only aggregates ≥ floor.

**Testing**:
- `Unit: cohort of 4 → suppressed; cohort of 5 → returned.`
- `Integration (real): heat map for org with two departments → correct avg/high_risk counts.`
- `Integration: employee or manager token hitting individual signal of another user → 403.`

#### 8.3 — HR utilisation dashboard & manager toolkit

**What**: Aggregate utilisation/engagement endpoints and AI-drafted manager conversation guides.

**Design**:
- `GET /api/v1/admin/analytics/utilisation` → assessment completion rate, challenge participation, content engagement — all aggregate.
- `GET /api/v1/manager/team-signals` → manager sees only their team's aggregate (cohort floor applies).
- `POST /api/v1/manager/conversation-guide` → LLM drafts a non-clinical, privacy-respecting conversation guide from aggregate team signals; prompt forbids referencing any individual.

**Testing**:
- `Integration (mocked LLM): guide generation → output contains no employee names/individual data (assert against input identifiers).`
- `Integration: manager requesting another team's signals → 403.`

---

## Phase 9: Financial Wellness & AI Wellbeing Companion (MCP)

### Purpose
Close the "deeply integrated by none" gap with a financial wellness module, and ship the conversational AI companion grounded by a full internal MCP server. After this phase the platform covers all wellbeing dimensions and offers a grounded chat companion.

### Tasks

#### 9.1 — Financial wellness module

**What**: Financial stress profile, resource directory, and budgeting/EWA referral.

**Design**:
- `financial_wellness_profiles` + `financial_resources` per Suggestion 1 (categories budgeting/debt_management/savings/earned_wage_access/retirement). Financial stress self-assessment (1–10) stored; high stress can trigger a `financial` care pathway (reusing Phase 4). `financial_data_processing` consent enforced before storing.

**Testing**:
- `Integration (real): financial assessment without consent → 403 consent_required; with consent → profile stored, audit written.`
- `Unit: stress score 9 → financial care pathway suggested.`

#### 9.2 — Internal MCP server

**What**: MCP server exposing content library, care-pathway logic, and (own) screener results as grounded tools.

**Design**:
- `integrations/mcp/` server exposing tools: `search_content(dimension,q)`, `list_care_options(severity)`, `get_my_screener_history(user)`. Auth-scoped to the requesting member only (RLS-aligned). Used by 4.2 router and 9.3 companion.

**Testing**:
- `Integration: MCP search_content returns only seeded resources; no fabrication path.`
- `Integration: get_my_screener_history scoped to caller — cannot read another user.`

#### 9.3 — Conversational companion (text + SMS)

**What**: Daily check-in / Q&A companion grounded via MCP, with SMS fallback for deskless workers.

**Design**:
- `POST /api/v1/companion/message` → LLM with MCP tools; system prompt enforces no-diagnosis, escalates to crisis resources on self-harm language (deterministic keyword + safety check before LLM). SMS path via `integrations/sms/` Twilio adapter mapping inbound SMS → same handler.

**Testing**:
- `Integration (mocked LLM): self-harm phrasing → crisis resources returned immediately, LLM bypassed, urgent audit.`
- `Integration (mocked): general stress question → grounded answer citing only MCP content.`
- `Integration (mocked Twilio): inbound SMS → reply sent; session linked to user by phone.`

---

## Phase 10: FHIR Export & Developer Portal

### Purpose
Deliver the documented open API and clinical interoperability that incumbents lack: OpenAPI 3.1 developer portal with OAuth2 client registration, and FHIR R4 export of clinical data. After this phase, third parties can integrate and clinical data is exportable in a standards-conformant format.

### Tasks

#### 10.1 — FHIR R4 projection

**What**: Export PHQ-9/GAD-7 as FHIR `Questionnaire`/`QuestionnaireResponse`, care pathways as `CarePlan`, profile as `Patient`.

**Design**:
- `api/fhir/` read-only endpoints `GET /fhir/r4/QuestionnaireResponse?patient=` etc., projecting internal rows to FHIR via `fhir.resources` (per Suggestion 4). Export gated by consent + `phi_export` audit. Bundle responses as FHIR `Bundle`.

**Testing**:
- `Unit: completed PHQ-9 session → valid FHIR QuestionnaireResponse passing fhir.resources validation; total score in a `valueInteger` extension.`
- `Integration: export without phi_export consent → 403.`

#### 10.2 — Developer portal, OAuth client registration & public API

**What**: OAuth2 dynamic client registration (RFC 7591), OpenAPI 3.1 spec, Redoc portal, rate limiting.

**Design**:
- `POST /api/v1/oauth/register` (RFC 7591) issues client credentials; scoped tokens via client-credentials grant. FastAPI auto-emits OpenAPI 3.1 at `/openapi.json`; Redoc served at `/developers`. Redis-backed rate limiting per client. Webhook subscriptions table for outbound events (assessment.completed, pathway.created).

**Testing**:
- `Integration: register client → credentials returned; client-credentials grant → scoped token; out-of-scope call → 403.`
- `Unit: /openapi.json is valid OpenAPI 3.1 (schema-validate).`
- `Integration: exceed rate limit → 429 with Retry-After.`

---

## Phase 11: GDPR/HIPAA Operations & Data Residency

### Purpose
Operationalise the compliance commitments: right-to-erasure workflow, regional data residency routing, and DPIA-supporting reporting. After this phase the platform is procurement-ready for enterprise health-data buyers.

### Tasks

#### 11.1 — Right to erasure & data deletion workflow

**What**: `data_deletion_requests` workflow (GDPR Art. 17).

**Design**:
- Table per Suggestion 1 (`request_type` gdpr_erasure/account_deletion, status machine pending→processing→completed/denied). Worker erases/anonymises PII while preserving aggregate analytics (replace user_id with a tombstone in aggregate-only rows) and retaining the append-only audit trail per legal-hold rules. Records `data_deletion_requested` audit.

**Testing**:
- `Integration (real): erasure request → PII fields nulled/anonymised, aggregates retain counts, audit_log entries preserved.`
- `Unit: completing erasure leaves no decryptable PHI for the user.`

#### 11.2 — Data residency routing

**What**: Region-aware routing per `organizations.data_residency_region`.

**Design**:
- Deployment supports per-region Postgres instances (us/eu/apac); a routing layer selects the connection by org region (per Suggestion 1 scaling notes). Compose profiles document multi-region setup; single-region default for self-hosted.

**Testing**:
- `Integration (mocked multi-region): org region=eu → connection resolves to EU engine.`
- `Unit: unknown region → fail-closed 500, no cross-region fallback.`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation, Tenancy, Compliance Spine     ── required by everything
   │
Phase 2: Auth & SSO                                ── requires 1
   │
Phase 3: Clinical Assessments & Scoring            ── requires 1,2
   │
Phase 4: AI Care Routing & Pathways                ── requires 3   ← core value prop
   │
   ├── Phase 5: HRIS / SCIM / Eligibility          ── requires 2   (parallel)
   ├── Phase 6: Content, Challenges, Devices        ── requires 1,2 (parallel)
   ├── Phase 7: Rewards & Incentives                ── requires 6   (parallel)
   └── Phase 8: Burnout Analytics & Dashboards      ── requires 3 (uses 6) (parallel)
        │
Phase 9: Financial Wellness & AI Companion (MCP)    ── requires 4,6
   │
Phase 10: FHIR Export & Developer Portal            ── requires 3,4
   │
Phase 11: GDPR/HIPAA Ops & Data Residency           ── requires 1 (best last; touches all data)
```

Parallelism: once Phases 1–4 are complete, Phases 5, 6, 7 (after 6), and 8 can be developed concurrently by separate contributors. Phase 9 needs 4+6; Phase 10 needs 3+4; Phase 11 is best done last as it touches every data domain.

---

## Definition of Done (per phase)

1. All tasks in the phase implemented.
2. All unit and integration tests pass (`pytest`); real-dependency tests pass under testcontainers.
3. `ruff check` and `ruff format --check` pass; `mypy --strict` passes; `bandit` reports no high-severity findings on PHI-handling modules.
4. `docker compose build` succeeds and the affected services start cleanly against `/healthz`.
5. The phase's feature works end-to-end through the API (verified by at least one e2e test).
6. New configuration options added to `.env.example` and documented in the README.
7. New API endpoints appear in the auto-generated OpenAPI 3.1 spec at `/openapi.json`.
8. Alembic migration(s) created, reversible, and applied cleanly from baseline.
9. Every endpoint that reads or writes PHI records an `audit_log` entry and enforces the relevant `consent_records` check.
10. RLS verified for any new tenant-scoped table (cross-tenant query returns zero rows).
11. WCAG 2.2 AA checks pass for any new frontend surface.
```
