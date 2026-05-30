# Data Model Suggestion 2: Event-Sourced / CQRS Approach

> Project: Employee Wellbeing Platform (#417)
> Approach: Event sourcing with Command Query Responsibility Segregation (CQRS)

---

## Summary

This approach models the entire employee wellbeing domain as a series of immutable events. Every state change -- a clinical assessment completed, a wellness challenge joined, a burnout signal recorded, a care pathway updated -- is captured as a domain event in an append-only event store. The current state of any entity is derived by replaying its event stream.

CQRS separates the write path (commands that produce events) from the read path (materialized views optimized for specific query patterns). The write side uses PostgreSQL as an event store. The read side uses purpose-built materialized projections: PostgreSQL views for operational queries, ClickHouse (or TimescaleDB) for analytics dashboards, and Elasticsearch for search.

This architecture is particularly compelling for an employee wellbeing platform because: (1) clinical and health data demands a complete audit trail by regulation (HIPAA, GDPR), and event sourcing provides this by default; (2) burnout analytics and predictive dashboards require complex read models that differ substantially from the transactional write model; and (3) the ability to replay events enables retroactive analytics when new burnout detection algorithms are developed.

---

## Key Entities and Relationships

### Event Store Schema (Write Side)

```sql
-- Core event store: the single source of truth
CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,          -- aggregate root ID
    stream_type     VARCHAR(100) NOT NULL,   -- Employee, CarePathway, Challenge, etc.
    organization_id UUID NOT NULL,
    event_type      VARCHAR(200) NOT NULL,
    event_data      JSONB NOT NULL,
    metadata        JSONB NOT NULL DEFAULT '{}',
        -- { user_id, ip_address, correlation_id, causation_id }
    event_version   INTEGER NOT NULL,        -- optimistic concurrency control
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(stream_id, event_version)
);

-- Partition by month for retention and performance
CREATE INDEX idx_event_store_stream ON event_store (stream_id, event_version);
CREATE INDEX idx_event_store_type ON event_store (event_type, created_at);
CREATE INDEX idx_event_store_org ON event_store (organization_id, created_at);
```

### Domain Events

```
── Employee Lifecycle ──────────────────────────
EmployeeOnboarded          { user_id, org_id, department, location, hire_date }
EmployeeProfileUpdated     { user_id, changed_fields }
EmployeeOffboarded         { user_id, reason, effective_date }
ConsentGranted             { user_id, consent_type, version }
ConsentRevoked             { user_id, consent_type }

── Clinical Assessments ────────────────────────
AssessmentStarted          { user_id, instrument_code, session_id }
AssessmentQuestionAnswered { session_id, question_id, value }
AssessmentCompleted        { session_id, total_score, severity, care_recommendation }
AssessmentAbandoned        { session_id, last_question }

── Care Pathways ───────────────────────────────
CarePathwayRecommended    { user_id, pathway_type, triggered_by, priority }
CarePathwayAccepted       { pathway_id, user_id }
CarePathwayDeclined       { pathway_id, user_id, reason }
CareSessionScheduled      { pathway_id, provider_id, session_type, scheduled_at }
CareSessionCompleted      { pathway_id, session_id, duration_minutes }
CareSessionCancelled      { pathway_id, session_id, reason }

── Wellness Activities ─────────────────────────
ActivityRecorded           { user_id, activity_type, value, unit, source }
ChallengeEnrolled          { user_id, challenge_id }
ChallengeProgressUpdated   { user_id, challenge_id, progress_value }
ChallengeCompleted         { user_id, challenge_id }

── Burnout Signals ─────────────────────────────
BurnoutSignalCaptured     { user_id, signal_date, calendar_density, overtime_hours,
                            communication_volume, composite_score }
BurnoutRiskElevated       { user_id, risk_level, contributing_factors }
BurnoutRiskResolved       { user_id, previous_level }

── Rewards ─────────────────────────────────────
PointsEarned              { user_id, points, source_type, source_id }
PointsRedeemed            { user_id, points, redemption_type, redemption_id }

── Financial Wellness ──────────────────────────
FinancialAssessmentCompleted { user_id, stress_score, goals }
FinancialResourceAccessed    { user_id, resource_id, category }
```

### Command Handlers (Write Model Aggregates)

```
EmployeeAggregate
├── Handle: StartAssessment → validate instrument exists, no active session
├── Handle: RecordAnswer → validate session in_progress, question valid
├── Handle: CompleteAssessment → calculate score, determine severity, recommend pathway
└── Invariants: one active assessment per instrument at a time

CarePathwayAggregate
├── Handle: AcceptPathway → validate pathway exists and is recommended
├── Handle: ScheduleSession → validate pathway active, provider available
├── Handle: CompleteSession → update session count, check pathway completion
└── Invariants: cannot schedule on completed/declined pathway

ChallengeAggregate
├── Handle: EnrolEmployee → validate challenge active, employee not already enrolled
├── Handle: UpdateProgress → validate enrolled, challenge not ended
├── Handle: CompleteChallenge → validate target met
└── Invariants: progress only increases, cannot enrol after end_date
```

### Read Model Projections (Query Side)

```sql
-- Projection 1: Employee Current State (operational queries)
CREATE TABLE read_employee_state (
    user_id             UUID PRIMARY KEY,
    organization_id     UUID NOT NULL,
    email               VARCHAR(320),
    department          VARCHAR(255),
    location            VARCHAR(255),
    latest_phq9_score   INTEGER,
    latest_phq9_date    TIMESTAMPTZ,
    latest_gad7_score   INTEGER,
    latest_gad7_date    TIMESTAMPTZ,
    active_care_pathway VARCHAR(100),
    reward_balance      INTEGER DEFAULT 0,
    burnout_risk_level  VARCHAR(20),
    active_challenges   INTEGER DEFAULT 0,
    last_activity_at    TIMESTAMPTZ,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Projection 2: Burnout Analytics (ClickHouse or TimescaleDB)
-- Optimized for aggregate dashboards by department, location, time period
CREATE TABLE read_burnout_analytics (
    organization_id     UUID NOT NULL,
    aggregation_key     VARCHAR(255) NOT NULL,
    period_date         DATE NOT NULL,
    avg_composite_score FLOAT,
    median_composite_score FLOAT,
    p90_composite_score FLOAT,
    employee_count      INTEGER,
    high_risk_count     INTEGER,
    signal_count        INTEGER,
    PRIMARY KEY (organization_id, aggregation_key, period_date)
);

-- Projection 3: Clinical Outcomes (for ROI reporting)
CREATE TABLE read_clinical_outcomes (
    organization_id     UUID NOT NULL,
    period_start        DATE NOT NULL,
    period_end          DATE NOT NULL,
    instrument_code     VARCHAR(50) NOT NULL,
    assessments_completed INTEGER,
    avg_initial_score   FLOAT,
    avg_latest_score    FLOAT,
    avg_improvement     FLOAT,
    pct_clinically_improved FLOAT,
    pathways_initiated  INTEGER,
    sessions_completed  INTEGER,
    PRIMARY KEY (organization_id, period_start, instrument_code)
);

-- Projection 4: Challenge Leaderboards (real-time engagement)
CREATE TABLE read_challenge_leaderboard (
    challenge_id        UUID NOT NULL,
    user_id             UUID NOT NULL,
    display_name        VARCHAR(255),
    progress_value      NUMERIC,
    rank                INTEGER,
    completed           BOOLEAN DEFAULT FALSE,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (challenge_id, user_id)
);

-- Projection 5: Manager Team Dashboard
CREATE TABLE read_team_wellbeing (
    manager_user_id     UUID NOT NULL,
    organization_id     UUID NOT NULL,
    team_size           INTEGER,
    avg_burnout_risk    FLOAT,
    active_challenge_participation_pct FLOAT,
    avg_engagement_score FLOAT,
    period_date         DATE NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (manager_user_id, period_date)
);
```

### Event Processing Pipeline

```
                    ┌──────────────┐
  Commands ──────►  │  Command     │ ──► Event Store (PostgreSQL)
                    │  Handlers    │          │
                    └──────────────┘          │
                                             ▼
                                    ┌────────────────┐
                                    │  Event Bus     │
                                    │  (Kafka/NATS)  │
                                    └────────────────┘
                                      │    │    │    │
                              ┌───────┘    │    │    └───────┐
                              ▼            ▼    ▼            ▼
                    ┌──────────┐  ┌────────┐  ┌────────┐  ┌──────────┐
                    │ Employee │  │Burnout │  │Clinical│  │Challenge │
                    │ State    │  │Analytics│ │Outcomes│  │Leaderboard│
                    │Projection│  │Projection│ │Projection│ │Projection│
                    └──────────┘  └────────┘  └────────┘  └──────────┘
                         │             │           │            │
                         ▼             ▼           ▼            ▼
                    PostgreSQL    ClickHouse   PostgreSQL   PostgreSQL
                    (operational) (analytics)  (reporting)  (real-time)
```

---

## Pros and Cons

### Pros

- **Complete audit trail by design.** Every state change is an immutable event. HIPAA audit requirements are satisfied structurally -- there is no need for a separate audit logging system. You can answer "what was this employee's care pathway status on March 15?" by replaying events to that point.
- **Optimized read models.** Each dashboard (burnout heat maps, clinical ROI reports, challenge leaderboards, manager views) gets its own purpose-built projection. No complex multi-table joins -- each read model is pre-computed for its specific access pattern.
- **Retroactive analytics.** When a new burnout detection algorithm is developed, events can be replayed through the new algorithm to generate historical insights. This is impossible with a mutable state-based model.
- **Temporal queries.** Event sourcing naturally supports "as-of" queries: what was the state at any point in time. Critical for compliance investigations and clinical outcome analysis.
- **Independent scaling.** Write throughput (activity logging, assessment recording) and read throughput (dashboard queries, reporting) scale independently. Activity logging spikes during business hours; reporting runs during off-hours.
- **Consent and deletion handling.** GDPR right-to-erasure can be implemented via crypto-shredding: encrypt each user's events with a per-user key, and delete the key to make data irrecoverable without affecting aggregate projections.

### Cons

- **Operational complexity.** Running an event store, event bus (Kafka/NATS), multiple projection databases, and projection rebuild infrastructure is significantly more complex than a single PostgreSQL instance.
- **Eventual consistency.** Read models are updated asynchronously. A user who completes an assessment may not see their updated score for milliseconds to seconds. For most wellbeing platform use cases this is acceptable, but it requires careful UX design.
- **Event schema evolution.** As the domain evolves, event schemas change. Old events must remain readable: this requires versioning strategies (upcasting, event transformers) that add development overhead.
- **Projection rebuild time.** If a read model's projection logic changes, the entire event stream must be replayed to rebuild it. For a platform with millions of daily events, this can take hours without parallelized replay infrastructure.
- **Higher development barrier.** Event sourcing requires developers to think in events rather than CRUD operations. The paradigm shift is significant and increases onboarding time for new team members.
- **Testing complexity.** Testing event-sourced systems requires verifying both event generation (given commands, expect events) and projection correctness (given events, expect read model state).

---

## Technology Recommendations

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Event store | PostgreSQL 16+ | ACID transactions for event writes; JSONB for event data; partitioning by month |
| Event bus | Apache Kafka or NATS JetStream | Durable, ordered event delivery to projection consumers; Kafka for scale, NATS for simplicity |
| Operational read models | PostgreSQL | Employee state, care pathways, challenge leaderboards |
| Analytics read models | ClickHouse or TimescaleDB | Columnar storage for burnout aggregates, clinical outcomes, time-series dashboards |
| Search | Elasticsearch | Full-text search over care provider directory, resource library |
| Event processing | Custom consumers (Node.js/Go) | Projection builders subscribing to event bus topics |
| Snapshotting | PostgreSQL | Periodic aggregate snapshots to avoid replaying entire streams |
| Monitoring | Kafka lag monitoring + projection health checks | Detect projection consumers falling behind |

---

## Migration and Scaling Considerations

- **Event store partitioning.** Partition `event_store` by `created_at` month. Drop old partitions when retention period expires (note: aggregate projections survive partition drops since they are pre-computed).
- **Snapshotting strategy.** For aggregates with long event histories (e.g., an employee with years of activity logs), store periodic snapshots and replay only from the latest snapshot.
- **Crypto-shredding for GDPR.** Encrypt PII within event data using per-user encryption keys. On erasure request, delete the key from the key management service. Events remain in the store but are unreadable. Aggregate projections (which contain no PII) remain valid.
- **Projection versioning.** When projection logic changes, deploy the new projection consumer alongside the old one, rebuild from the event stream, and switch traffic when the new projection is current.
- **Kafka topic design.** One topic per aggregate type (employee-events, care-events, challenge-events) with `organization_id` as the partition key to guarantee event ordering within an organization.
- **Data residency.** Deploy separate Kafka clusters and event stores per region. Events for EU organizations are never stored outside EU infrastructure.
- **Gradual adoption.** Consider applying event sourcing only to the clinical assessment and care pathway domains initially (where audit trail value is highest), and using a simpler CRUD model for wellness challenges and rewards.
