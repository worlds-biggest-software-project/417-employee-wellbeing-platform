# Data Model Suggestion 3: Hybrid Relational + JSONB/Document Approach

> Project: Employee Wellbeing Platform (#417)
> Approach: PostgreSQL with strategic JSONB columns for flexible, multi-tenant health data

---

## Summary

This approach uses PostgreSQL as a single database technology but strategically combines normalized relational columns for stable, well-defined fields with JSONB columns for data that varies by tenant, evolves frequently, or has inherently semi-structured form. The result is a hybrid relational-document model that provides the integrity guarantees of a relational database with the flexibility of a document store.

The key insight for an employee wellbeing platform is that different data domains have different stability profiles. The organization/user identity model is stable and relational. Clinical assessment instruments (PHQ-9, GAD-7) have fixed structures. But tenant-specific configurations, custom wellness dimensions, fitness tracker payloads, AI-generated care recommendations, and burnout signal inputs vary dramatically. JSONB handles this variability without schema migrations, while relational columns handle the core domain model with full constraint enforcement.

This approach is the pragmatic middle ground: simpler than event sourcing, more flexible than pure normalization, and deployable as a single PostgreSQL instance.

---

## Key Entities and Relationships

### Organization and Multi-Tenancy

```sql
CREATE TABLE organizations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(255) NOT NULL,
    slug                VARCHAR(100) UNIQUE NOT NULL,
    subscription_tier   VARCHAR(50) NOT NULL DEFAULT 'standard',
    data_residency      VARCHAR(10) NOT NULL DEFAULT 'us',
    hipaa_baa_signed    BOOLEAN NOT NULL DEFAULT FALSE,

    -- JSONB: tenant-specific configuration that varies per org
    settings            JSONB NOT NULL DEFAULT '{}',
    /*  Example settings:
        {
            "enabled_modules": ["mental_health", "physical", "financial", "challenges"],
            "custom_wellness_dimensions": ["spiritual", "creative"],
            "branding": { "primary_color": "#1a73e8", "logo_url": "..." },
            "sso_config": { "provider": "okta", "entity_id": "...", "metadata_url": "..." },
            "assessment_config": {
                "onboarding_instruments": ["PHQ-9", "GAD-7"],
                "reassessment_interval_days": 90
            },
            "burnout_signals": {
                "calendar_weight": 0.3,
                "overtime_weight": 0.4,
                "communication_weight": 0.3
            },
            "data_retention_days": 2555
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_org_settings ON organizations USING GIN (settings);
```

### Users and Profiles

```sql
CREATE TABLE users (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    email               VARCHAR(320) NOT NULL,
    hashed_password     VARCHAR(255),
    role                VARCHAR(50) NOT NULL DEFAULT 'employee',
    status              VARCHAR(30) NOT NULL DEFAULT 'active',
    sso_subject         VARCHAR(255),

    -- JSONB: profile data that varies by org and role
    profile             JSONB NOT NULL DEFAULT '{}',
    /*  Example profile:
        {
            "employee_number": "EMP-2847",
            "department": "Engineering",
            "location": "New York",
            "manager_id": "uuid-...",
            "hire_date": "2023-06-15",
            "timezone": "America/New_York",
            "language": "en",
            "is_deskless": false,
            "contact_preferences": {
                "sms_enabled": true,
                "phone": "+1-555-0123"
            },
            "custom_fields": {
                "cost_center": "CC-4420",
                "union_status": "non_union"
            }
        }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organization_id, email)
);

-- Functional indexes on frequently queried JSONB paths
CREATE INDEX idx_users_dept ON users ((profile->>'department'));
CREATE INDEX idx_users_location ON users ((profile->>'location'));
CREATE INDEX idx_users_org ON users (organization_id);
```

### Clinical Assessments (Relational Core + JSONB Responses)

```sql
CREATE TABLE assessment_instruments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(50) UNIQUE NOT NULL,
    name            VARCHAR(255) NOT NULL,
    version         VARCHAR(20) NOT NULL,
    max_score       INTEGER NOT NULL,

    -- JSONB: the full instrument definition (questions, scoring, translations)
    definition      JSONB NOT NULL,
    /*  Example:
        {
            "questions": [
                {
                    "order": 1,
                    "text": { "en": "Little interest or pleasure...", "es": "Poco interés..." },
                    "options": [
                        { "value": 0, "label": { "en": "Not at all" } },
                        { "value": 1, "label": { "en": "Several days" } },
                        { "value": 2, "label": { "en": "More than half the days" } },
                        { "value": 3, "label": { "en": "Nearly every day" } }
                    ]
                },
                ...
            ],
            "scoring": {
                "method": "sum",
                "thresholds": [
                    { "min": 0, "max": 4, "severity": "minimal" },
                    { "min": 5, "max": 9, "severity": "mild" },
                    { "min": 10, "max": 14, "severity": "moderate" },
                    { "min": 15, "max": 19, "severity": "moderately_severe" },
                    { "min": 20, "max": 27, "severity": "severe" }
                ]
            }
        }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE assessment_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    instrument_id   UUID NOT NULL REFERENCES assessment_instruments(id),
    status          VARCHAR(30) NOT NULL DEFAULT 'in_progress',
    total_score     INTEGER,
    severity_level  VARCHAR(50),

    -- JSONB: all responses stored as a single document
    responses       JSONB NOT NULL DEFAULT '[]',
    /*  Example:
        [
            { "question_order": 1, "value": 2, "answered_at": "2026-05-25T10:30:00Z" },
            { "question_order": 2, "value": 1, "answered_at": "2026-05-25T10:30:15Z" },
            ...
        ]
    */

    -- JSONB: AI-generated care recommendation
    care_recommendation JSONB,
    /*  Example:
        {
            "pathway_type": "therapy",
            "priority": "elevated",
            "reasoning": "PHQ-9 score 16 indicates moderately severe depression...",
            "confidence": 0.87,
            "model_version": "care-router-v2.3"
        }
    */

    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Care Pathways

```sql
CREATE TABLE care_pathways (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    pathway_type    VARCHAR(100) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'recommended',
    priority_level  VARCHAR(20) DEFAULT 'standard',
    triggered_by    UUID REFERENCES assessment_sessions(id),

    -- JSONB: pathway configuration and progress tracking
    pathway_data    JSONB NOT NULL DEFAULT '{}',
    /*  Example:
        {
            "recommended_sessions": 12,
            "completed_sessions": 4,
            "provider_preferences": {
                "gender": "female",
                "languages": ["en", "es"],
                "specializations": ["anxiety", "work_stress"]
            },
            "milestones": [
                { "name": "initial_assessment", "completed_at": "2026-03-01" },
                { "name": "30_day_checkin", "completed_at": "2026-04-01" },
                { "name": "mid_pathway_reassessment", "due_at": "2026-05-01" }
            ]
        }
    */

    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE care_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    care_pathway_id UUID NOT NULL REFERENCES care_pathways(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    provider_id     UUID,
    session_type    VARCHAR(50) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'scheduled',
    scheduled_at    TIMESTAMPTZ,
    duration_minutes INTEGER,

    -- JSONB: session metadata (varies by session type)
    session_data    JSONB NOT NULL DEFAULT '{}',
    /*  Example for video session:
        { "video_platform": "zoom", "meeting_url": "...", "recording_consent": true }
        Example for self-guided module:
        { "module_id": "cbt-thought-record", "completion_pct": 75, "time_spent_minutes": 22 }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Activity and Fitness Data (JSONB-Heavy)

```sql
CREATE TABLE activity_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    activity_type   VARCHAR(100) NOT NULL,
    source          VARCHAR(100) NOT NULL,
    value           NUMERIC NOT NULL,
    unit            VARCHAR(50) NOT NULL,
    recorded_at     TIMESTAMPTZ NOT NULL,

    -- JSONB: raw device payload (varies dramatically by source)
    raw_data        JSONB,
    /*  Fitbit example:
        {
            "device": "Charge 5",
            "heart_rate_avg": 72,
            "heart_rate_zones": { "fat_burn": 45, "cardio": 12, "peak": 3 },
            "calories": 2340,
            "distance_km": 8.2
        }
        Apple Health example:
        {
            "source_name": "Apple Watch",
            "workout_type": "HKWorkoutActivityTypeRunning",
            "active_energy_burned": 456.2,
            "basal_energy_burned": 1823.1
        }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Time-based partitioning for activity data
-- Partition by month: activity_logs_2026_05, activity_logs_2026_06, ...

CREATE INDEX idx_activity_user_time ON activity_logs (user_id, recorded_at DESC);
CREATE INDEX idx_activity_org_type ON activity_logs (organization_id, activity_type, recorded_at);
```

### Burnout Signals

```sql
CREATE TABLE burnout_signals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    signal_date     DATE NOT NULL,
    composite_risk_score NUMERIC NOT NULL,

    -- JSONB: individual signal components (evolving as new signals are added)
    signal_components   JSONB NOT NULL,
    /*  Example:
        {
            "calendar_density": 0.82,
            "overtime_hours": 12.5,
            "meeting_after_hours_count": 4,
            "communication_volume_zscore": 1.8,
            "pto_days_used_pct": 0.15,
            "focus_time_hours": 2.1,
            "slack_after_hours_messages": 23,
            "model_version": "burnout-v3.1",
            "contributing_factors": ["high_calendar_density", "low_pto_usage"]
        }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(user_id, signal_date)
);

-- Materialized view for aggregate burnout dashboards
CREATE MATERIALIZED VIEW burnout_team_aggregates AS
SELECT
    bs.organization_id,
    u.profile->>'department' AS department,
    u.profile->>'location' AS location,
    date_trunc('week', bs.signal_date) AS week,
    COUNT(DISTINCT bs.user_id) AS employee_count,
    AVG(bs.composite_risk_score) AS avg_risk,
    COUNT(*) FILTER (WHERE bs.composite_risk_score > 0.7) AS high_risk_count,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY bs.composite_risk_score) AS median_risk
FROM burnout_signals bs
JOIN users u ON bs.user_id = u.id
GROUP BY bs.organization_id, u.profile->>'department', u.profile->>'location',
         date_trunc('week', bs.signal_date);

CREATE UNIQUE INDEX idx_burnout_agg ON burnout_team_aggregates
    (organization_id, department, location, week);
```

### Wellness Challenges

```sql
CREATE TABLE wellness_challenges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    title           VARCHAR(255) NOT NULL,
    dimension       VARCHAR(50) NOT NULL,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,

    -- JSONB: challenge rules and configuration (varies by challenge type)
    challenge_config JSONB NOT NULL,
    /*  Step challenge:
        { "type": "step_count", "target": 10000, "unit": "steps", "period": "daily",
          "reward_points": 50, "team_based": false }
        Meditation streak:
        { "type": "streak", "activity": "meditation", "min_minutes": 10,
          "target_days": 21, "reward_points": 200 }
        Custom:
        { "type": "custom", "tracking_method": "self_report",
          "custom_fields": ["glasses_of_water", "servings_of_vegetables"],
          "reward_points": 30 }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE challenge_enrollments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    challenge_id    UUID NOT NULL REFERENCES wellness_challenges(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    progress_value  NUMERIC DEFAULT 0,
    completed       BOOLEAN DEFAULT FALSE,

    -- JSONB: progress details (varies by challenge type)
    progress_data   JSONB NOT NULL DEFAULT '{}',
    /*  Example:
        {
            "daily_log": [
                { "date": "2026-05-20", "steps": 11234, "met_target": true },
                { "date": "2026-05-21", "steps": 8901, "met_target": false },
                ...
            ],
            "current_streak": 3,
            "best_streak": 7
        }
    */

    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    UNIQUE(challenge_id, user_id)
);
```

### Rewards and Incentives

```sql
CREATE TABLE reward_accounts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID UNIQUE NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    balance_points  INTEGER NOT NULL DEFAULT 0,
    lifetime_earned INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE reward_transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    transaction_type VARCHAR(20) NOT NULL,
    points          INTEGER NOT NULL,
    source_type     VARCHAR(100),
    source_id       UUID,
    description     TEXT,

    -- JSONB: transaction-specific metadata
    metadata        JSONB NOT NULL DEFAULT '{}',
    /*  Earn: { "challenge_title": "May Step Challenge", "achievement": "7_day_streak" }
        Redeem: { "vendor": "amazon", "gift_card_amount": 25.00, "confirmation": "GC-123" }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Audit and Compliance

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(100) NOT NULL,
    resource_type   VARCHAR(100) NOT NULL,
    resource_id     UUID,

    -- JSONB: flexible audit context
    context         JSONB NOT NULL DEFAULT '{}',
    /*  Example:
        {
            "ip_address": "192.168.1.100",
            "user_agent": "Mozilla/5.0...",
            "session_id": "sess-abc-123",
            "changes": { "status": { "from": "recommended", "to": "active" } },
            "consent_version": "2.1"
        }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE TABLE consent_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    consent_type    VARCHAR(100) NOT NULL,
    granted         BOOLEAN NOT NULL,
    consent_version VARCHAR(20) NOT NULL,

    -- JSONB: consent-specific details
    details         JSONB NOT NULL DEFAULT '{}',
    /*  { "ip_address": "...", "browser": "...", "presented_text_hash": "sha256-..." } */

    effective_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    revoked_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Row-Level Security

```sql
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE assessment_sessions ENABLE ROW LEVEL SECURITY;
ALTER TABLE care_pathways ENABLE ROW LEVEL SECURITY;
ALTER TABLE activity_logs ENABLE ROW LEVEL SECURITY;
ALTER TABLE burnout_signals ENABLE ROW LEVEL SECURITY;

-- Tenant isolation: all queries see only current org's data
CREATE POLICY org_isolation ON users
    USING (organization_id = current_setting('app.current_org')::UUID);

-- PHI access: employees see only their own clinical data
CREATE POLICY phi_self_access ON assessment_sessions
    FOR SELECT USING (
        user_id = current_setting('app.current_user')::UUID
        OR current_setting('app.current_role') IN ('hr_admin', 'system_admin')
    );
```

---

## Pros and Cons

### Pros

- **Single technology stack.** PostgreSQL handles both relational and document patterns. No need for a separate MongoDB, Elasticsearch, or document store. Simpler operations, simpler deployment.
- **Schema flexibility where needed.** Fitness tracker payloads, burnout signal components, tenant configurations, and AI model outputs can evolve without database migrations. Adding a new burnout signal (e.g., Slack after-hours messages) requires only application code changes.
- **Relational integrity where needed.** Foreign keys enforce that assessment sessions belong to real users, care pathways reference real assessments, and reward transactions reference real accounts. The core domain model is protected.
- **Multi-lingual assessments in one field.** The JSONB definition of assessment instruments includes all translations inline, eliminating the need for a separate translations table and complex join queries for multilingual rendering.
- **Custom tenant fields without EAV.** Organizations can have custom employee profile fields (cost_center, union_status, shift_pattern) stored in the JSONB profile column without the complexity and performance problems of an Entity-Attribute-Value pattern.
- **GIN indexing for JSONB.** PostgreSQL GIN indexes on JSONB columns enable fast containment queries (`@>`), path queries, and full-text search within document columns. The `jsonb_path_ops` GIN operator class is particularly efficient for containment queries.
- **Materialized views for analytics.** The `burnout_team_aggregates` materialized view pre-computes aggregate analytics, providing fast dashboard queries without a separate analytics database.

### Cons

- **Partial schema enforcement.** Data inside JSONB columns is not validated by the database unless CHECK constraints with jsonb_typeof or JSON Schema validation are added. Application-level validation must be rigorous, or invalid data will accumulate.
- **Migration complexity for JSONB.** When the shape of JSONB data changes, existing rows need backfill migrations that are more complex than ALTER TABLE operations. A `burnout_signals.signal_components` field that adds a new key requires an UPDATE across all historical rows.
- **Query complexity.** Queries that filter or aggregate on JSONB paths (`WHERE profile->>'department' = 'Engineering'`) are less intuitive than querying regular columns and can have surprising performance characteristics without proper functional indexes.
- **Materialized view freshness.** The burnout_team_aggregates materialized view must be refreshed periodically (REFRESH MATERIALIZED VIEW CONCURRENTLY). There is a lag between data writes and aggregate availability.
- **Reporting tool compatibility.** Business intelligence tools (Metabase, Looker, Tableau) handle relational columns well but have varying support for querying JSONB columns. Reporting queries may require views that extract JSONB fields into regular columns.
- **Type safety gaps.** JSONB columns lose the type safety of relational columns. A `composite_risk_score` stored in a NUMERIC column is guaranteed to be numeric; the same value in a JSONB field could accidentally be stored as a string.

---

## Technology Recommendations

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Database | PostgreSQL 16+ | JSONB, GIN indexes, RLS, table partitioning, materialized views |
| JSON validation | pg_jsonschema extension or CHECK constraints | Enforce JSONB structure at database level where critical |
| Connection pooling | PgBouncer | Multi-tenant connection management |
| Caching | Redis | Materialized view refresh schedules, session state, reward balances |
| Search | PostgreSQL GIN indexes + tsvector | Provider search, resource library search -- avoids Elasticsearch dependency |
| Audit | pgAudit extension | HIPAA-compliant access logging |
| Migration | Prisma Migrate or Flyway | Schema migrations + JSONB backfill scripts |
| Monitoring | pg_stat_statements + custom JSONB query monitoring | Identify slow JSONB path queries |

---

## Migration and Scaling Considerations

- **JSONB validation evolution.** Start with application-level validation (Zod, JSON Schema) and add database-level CHECK constraints for the most critical JSONB fields (assessment responses, burnout signal components) as schemas stabilize.
- **Gradual denormalization.** If query patterns reveal that `profile->>'department'` is hit on every dashboard query, promote it to a regular indexed column while keeping the JSONB profile for less-frequently-queried fields.
- **Materialized view strategy.** Refresh `burnout_team_aggregates` every 15 minutes during business hours, hourly otherwise. Use `CONCURRENTLY` to avoid locking. For real-time dashboards, consider replacing with a LISTEN/NOTIFY-based incremental update.
- **Partitioning.** Partition `activity_logs` and `audit_log` by month. Partition `burnout_signals` by quarter. Drop old partitions per data retention policy.
- **JSONB compression.** PostgreSQL TOAST automatically compresses large JSONB values. For `activity_logs.raw_data` containing verbose device payloads, consider extracting only the fields needed for analytics and storing raw data in object storage.
- **Read replica routing.** Route materialized view refresh and dashboard queries to a streaming read replica. Keep the primary for transactional writes (assessment submissions, activity logging).
- **Data residency.** Deploy regional PostgreSQL instances. Application routing layer directs requests to the correct region based on `organizations.data_residency`.
- **Migration to event sourcing.** If the platform outgrows this model, the JSONB data structures align closely with event payloads, making a future migration to event sourcing more tractable than migrating from a pure normalized model.
