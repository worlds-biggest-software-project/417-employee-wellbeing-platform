# Data Model Suggestion 1: Normalized Relational (PostgreSQL)

> Project: Employee Wellbeing Platform (#417)
> Approach: Fully normalized relational schema with Row-Level Security multi-tenancy

---

## Summary

A traditional normalized relational database design using PostgreSQL as the sole data store. All entities are modeled as discrete tables with foreign key relationships, enforcing referential integrity at the database level. Multi-tenancy is implemented using a shared-schema, shared-table approach with PostgreSQL Row-Level Security (RLS) policies keyed on `organization_id`, ensuring employer data isolation without the operational overhead of per-tenant databases.

This approach prioritizes data integrity, HIPAA/GDPR compliance auditability, and simplicity of deployment. It is the most straightforward path from design to production and is well-suited for a team that wants to move quickly without introducing architectural complexity.

---

## Key Entities and Relationships

### Organization and Identity Domain

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) UNIQUE NOT NULL,
    subscription_tier VARCHAR(50) NOT NULL DEFAULT 'standard',
    data_residency_region VARCHAR(10) NOT NULL DEFAULT 'us',
    hipaa_baa_signed BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    email           VARCHAR(320) NOT NULL,
    hashed_password VARCHAR(255),
    role            VARCHAR(50) NOT NULL DEFAULT 'employee',
        -- employee, manager, hr_admin, org_admin, system_admin
    status          VARCHAR(30) NOT NULL DEFAULT 'active',
    sso_provider_id VARCHAR(255),
    sso_subject     VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organization_id, email)
);

CREATE TABLE employee_profiles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID UNIQUE NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    employee_number VARCHAR(100),
    department      VARCHAR(255),
    location        VARCHAR(255),
    manager_user_id UUID REFERENCES users(id),
    hire_date       DATE,
    timezone        VARCHAR(50) DEFAULT 'UTC',
    language_pref   VARCHAR(10) DEFAULT 'en',
    is_deskless     BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Clinical Assessment Domain

```sql
CREATE TABLE assessment_instruments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(50) UNIQUE NOT NULL,  -- 'PHQ-9', 'GAD-7', 'WHO-5'
    name            VARCHAR(255) NOT NULL,
    version         VARCHAR(20) NOT NULL,
    question_count  INTEGER NOT NULL,
    max_score       INTEGER NOT NULL,
    scoring_method  VARCHAR(50) NOT NULL,  -- 'sum', 'weighted'
    is_public_domain BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE assessment_questions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    instrument_id   UUID NOT NULL REFERENCES assessment_instruments(id),
    question_order  INTEGER NOT NULL,
    question_text   TEXT NOT NULL,
    language        VARCHAR(10) NOT NULL DEFAULT 'en',
    min_value       INTEGER NOT NULL DEFAULT 0,
    max_value       INTEGER NOT NULL DEFAULT 3,
    UNIQUE(instrument_id, question_order, language)
);

CREATE TABLE assessment_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    instrument_id   UUID NOT NULL REFERENCES assessment_instruments(id),
    status          VARCHAR(30) NOT NULL DEFAULT 'in_progress',
        -- in_progress, completed, abandoned
    total_score     INTEGER,
    severity_level  VARCHAR(50),
        -- minimal, mild, moderate, moderately_severe, severe
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    care_pathway_recommended VARCHAR(100),
        -- self_guided, coaching, therapy, psychiatry, crisis
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE assessment_responses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id      UUID NOT NULL REFERENCES assessment_sessions(id),
    question_id     UUID NOT NULL REFERENCES assessment_questions(id),
    response_value  INTEGER NOT NULL,
    responded_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(session_id, question_id)
);
```

### Care Pathway and Provider Domain

```sql
CREATE TABLE care_pathways (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    pathway_type    VARCHAR(100) NOT NULL,
        -- self_guided, coaching, therapy, psychiatry, crisis, financial, legal
    status          VARCHAR(50) NOT NULL DEFAULT 'recommended',
        -- recommended, active, paused, completed, declined
    triggered_by_assessment_id UUID REFERENCES assessment_sessions(id),
    priority_level  VARCHAR(20) DEFAULT 'standard',
        -- standard, elevated, urgent, crisis
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE care_providers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_type   VARCHAR(50) NOT NULL,
        -- therapist, coach, psychiatrist, financial_advisor, legal_advisor
    name            VARCHAR(255) NOT NULL,
    credentials     VARCHAR(255),
    specializations TEXT[],
    languages       TEXT[],
    accepts_new     BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE care_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    care_pathway_id UUID NOT NULL REFERENCES care_pathways(id),
    provider_id     UUID REFERENCES care_providers(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    session_type    VARCHAR(50) NOT NULL,
        -- video, text, phone, in_person, self_guided_module
    scheduled_at    TIMESTAMPTZ,
    started_at      TIMESTAMPTZ,
    ended_at        TIMESTAMPTZ,
    status          VARCHAR(30) NOT NULL DEFAULT 'scheduled',
        -- scheduled, in_progress, completed, cancelled, no_show
    duration_minutes INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Wellness Challenges and Engagement Domain

```sql
CREATE TABLE wellness_challenges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    title           VARCHAR(255) NOT NULL,
    description     TEXT,
    dimension       VARCHAR(50) NOT NULL,
        -- physical, mental, nutritional, social, financial, environmental
    challenge_type  VARCHAR(50) NOT NULL,
        -- step_count, activity_minutes, meditation, hydration, custom
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    target_value    NUMERIC,
    target_unit     VARCHAR(50),
    reward_points   INTEGER DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE challenge_enrollments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    challenge_id    UUID NOT NULL REFERENCES wellness_challenges(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    progress_value  NUMERIC DEFAULT 0,
    completed       BOOLEAN DEFAULT FALSE,
    completed_at    TIMESTAMPTZ,
    UNIQUE(challenge_id, user_id)
);

CREATE TABLE activity_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    activity_type   VARCHAR(100) NOT NULL,
        -- steps, workout, meditation, sleep, nutrition_log, hydration
    source          VARCHAR(100) NOT NULL,
        -- manual, fitbit, apple_health, garmin, google_fit
    value           NUMERIC NOT NULL,
    unit            VARCHAR(50) NOT NULL,
    recorded_at     TIMESTAMPTZ NOT NULL,
    device_metadata VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Burnout Analytics Domain

```sql
CREATE TABLE burnout_signals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    signal_date     DATE NOT NULL,
    calendar_density_score  NUMERIC,  -- 0.0 to 1.0
    overtime_hours          NUMERIC,
    communication_volume    INTEGER,
    meeting_after_hours     INTEGER,
    pto_days_remaining      INTEGER,
    composite_risk_score    NUMERIC,  -- 0.0 to 1.0
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(user_id, signal_date)
);

CREATE TABLE burnout_aggregates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    aggregation_key VARCHAR(255) NOT NULL,
        -- department:engineering, location:nyc, etc.
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    avg_risk_score  NUMERIC NOT NULL,
    employee_count  INTEGER NOT NULL,
    high_risk_count INTEGER NOT NULL,
    trend_direction VARCHAR(20),
        -- improving, stable, declining
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organization_id, aggregation_key, period_start)
);
```

### Financial Wellness Domain

```sql
CREATE TABLE financial_wellness_profiles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID UNIQUE NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    financial_stress_score INTEGER,  -- 1-10
    has_emergency_fund BOOLEAN,
    debt_comfort_level VARCHAR(30),
    financial_goals TEXT[],
    last_assessed_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE financial_resources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title           VARCHAR(255) NOT NULL,
    category        VARCHAR(100) NOT NULL,
        -- budgeting, debt_management, savings, earned_wage_access, retirement
    resource_type   VARCHAR(50) NOT NULL,
        -- article, tool, referral, calculator
    url             TEXT,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Incentives and Rewards Domain

```sql
CREATE TABLE reward_accounts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID UNIQUE NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    balance_points  INTEGER NOT NULL DEFAULT 0,
    lifetime_earned INTEGER NOT NULL DEFAULT 0,
    lifetime_redeemed INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE reward_transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    transaction_type VARCHAR(20) NOT NULL,  -- earn, redeem
    points          INTEGER NOT NULL,
    source_type     VARCHAR(100),
        -- challenge_completion, assessment_completion, streak_bonus
    source_id       UUID,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Audit and Compliance Domain

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(100) NOT NULL,
        -- phi_access, phi_export, consent_granted, consent_revoked,
        -- assessment_viewed, data_deletion_requested
    resource_type   VARCHAR(100) NOT NULL,
    resource_id     UUID,
    ip_address      INET,
    user_agent      TEXT,
    metadata        JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
-- Partitioned by month for retention management
-- No UPDATE or DELETE allowed on this table

CREATE TABLE consent_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    consent_type    VARCHAR(100) NOT NULL,
        -- clinical_data_processing, analytics_participation,
        -- fitness_data_sharing, financial_data_processing
    granted         BOOLEAN NOT NULL,
    granted_at      TIMESTAMPTZ,
    revoked_at      TIMESTAMPTZ,
    consent_version VARCHAR(20) NOT NULL,
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE data_deletion_requests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    request_type    VARCHAR(50) NOT NULL,  -- gdpr_erasure, account_deletion
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
        -- pending, processing, completed, denied
    requested_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    processed_by    UUID REFERENCES users(id)
);
```

### Row-Level Security

```sql
-- Enable RLS on all tenant-scoped tables
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE employee_profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE assessment_sessions ENABLE ROW LEVEL SECURITY;
-- ... (all tenant-scoped tables)

-- Example policy: employees see only their own org's data
CREATE POLICY tenant_isolation ON users
    USING (organization_id = current_setting('app.current_org')::UUID);

-- Example policy: employees see only their own clinical data
CREATE POLICY own_clinical_data ON assessment_sessions
    FOR SELECT
    USING (
        user_id = current_setting('app.current_user')::UUID
        OR current_setting('app.current_role') IN ('hr_admin', 'org_admin')
    );
```

---

## Pros and Cons

### Pros

- **Strong data integrity.** Foreign keys, constraints, and normalized tables prevent orphaned records and data inconsistency -- critical for clinical health data.
- **HIPAA/GDPR audit readiness.** PostgreSQL RLS enforces tenant isolation at the database layer. Even application bugs cannot leak data across organizations.
- **Mature tooling.** PostgreSQL has decades of production hardening, extensive monitoring (pg_stat_statements, pgAudit), and broad hosting support (AWS RDS, Azure, GCP Cloud SQL, self-hosted).
- **Simple deployment.** Single database technology to operate, monitor, and back up. No event bus, no read replicas with different schemas, no polyglot persistence.
- **Straightforward migration path.** Schema changes via standard SQL migrations (Flyway, Alembic, Prisma Migrate). Every ORM and query builder supports PostgreSQL natively.
- **Compliance-friendly.** Append-only audit_log table with time-based partitioning supports HIPAA audit requirements. Consent records are first-class entities.

### Cons

- **Analytics performance ceiling.** Aggregate burnout heat maps, ROI dashboards, and trend analyses across millions of activity_log rows will require careful indexing and may hit performance limits. Read-heavy analytics queries compete with write-heavy activity logging on the same database.
- **Schema rigidity.** Adding new wellness dimensions, custom assessment instruments, or tenant-specific fields requires schema migrations. Multi-tenant customization (e.g., one employer wants a custom burnout signal) is harder without JSONB or EAV patterns.
- **Scaling limits.** A single PostgreSQL instance can handle significant load, but horizontal write scaling requires Citus or application-level sharding. For a platform targeting thousands of organizations with millions of employees, the single-node model may become a bottleneck.
- **Complex reporting queries.** Generating clinical outcome reports (PHQ-9 improvement over time, ROI calculations) requires multi-table joins that grow in complexity as the schema grows.
- **Temporal data challenges.** Tracking how an employee's risk score changes over time or how care pathways evolve requires explicit versioning patterns (effective_from/effective_to columns) that add schema complexity.

---

## Technology Recommendations

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Primary database | PostgreSQL 16+ | RLS, JSONB fallback, partitioning, pgAudit |
| Connection pooling | PgBouncer | Essential for multi-tenant SaaS with many concurrent connections |
| Audit logging | pgAudit extension | HIPAA-compliant audit trail of all data access |
| Encryption at rest | PostgreSQL TDE or volume-level encryption (AWS EBS, Azure) | HIPAA requirement |
| Migration tooling | Flyway or Prisma Migrate | Version-controlled schema evolution |
| Search | PostgreSQL full-text search (tsvector) | Searching care provider directories, resource libraries |
| Caching | Redis | Session state, reward point balances, frequently accessed aggregates |

---

## Migration and Scaling Considerations

- **Partitioning.** Time-partition `audit_log`, `activity_logs`, `burnout_signals`, and `assessment_sessions` by month or quarter to manage table size and enable efficient retention policies.
- **Read replicas.** Route analytics dashboard queries to PostgreSQL streaming replicas to separate read load from transactional writes.
- **Citus extension.** If the platform grows beyond single-node capacity, Citus distributed PostgreSQL can shard tables by `organization_id`, preserving RLS policies and SQL compatibility.
- **Data residency.** For GDPR compliance, deploy separate PostgreSQL instances per region (US, EU, APAC) with application-level routing based on `organizations.data_residency_region`.
- **Archival strategy.** Move completed assessment sessions and old activity logs to cold storage (S3 + Parquet) after retention period expires, maintaining aggregate summaries in the primary database.
- **Index strategy.** Composite indexes with `organization_id` as leading column on every tenant-scoped table. GIN indexes on array columns (specializations, languages) for provider search.
