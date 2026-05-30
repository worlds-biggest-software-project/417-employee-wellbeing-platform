# Data Model Suggestion 4: FHIR-Aligned Clinical Data Model with Care Graph

> Project: Employee Wellbeing Platform (#417)
> Approach: HL7 FHIR-native resource model with a graph layer for care pathway intelligence

---

## Summary

This approach models the clinical and care domains using HL7 FHIR (Fast Healthcare Interoperability Resources) as the canonical data representation, while the organizational and engagement domains use a conventional relational model. Clinical assessments become FHIR Questionnaire and QuestionnaireResponse resources. Care pathways become FHIR CarePlan resources. Employee health profiles become FHIR Patient resources. All clinical data is stored as FHIR-conformant JSONB documents in PostgreSQL, enabling native interoperability with EHR systems, health plans, and clinical research partners.

A graph layer (Neo4j or Apache AGE within PostgreSQL) models the relationships between employees, care pathways, providers, interventions, and outcomes as a knowledge graph. This enables AI-powered care routing to traverse complex relationships (e.g., "find therapists who specialize in work-related anxiety, speak Spanish, accept this employer's plan, and have availability within 48 hours") and supports the predictive analytics engine for burnout detection across organizational hierarchies.

This is the most clinically sophisticated approach and is designed for a platform that intends to integrate with healthcare systems, pursue clinical validation studies, and differentiate on interoperability in enterprise procurement. It is the most complex to implement but provides the strongest foundation for long-term clinical credibility.

---

## Key Entities and Relationships

### Organizational Domain (Relational)

```sql
-- Standard relational tables for non-clinical entities
CREATE TABLE organizations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(255) NOT NULL,
    slug                VARCHAR(100) UNIQUE NOT NULL,
    subscription_tier   VARCHAR(50) NOT NULL DEFAULT 'standard',
    data_residency      VARCHAR(10) NOT NULL DEFAULT 'us',
    fhir_tenant_id      VARCHAR(100) UNIQUE,  -- maps to FHIR server tenant
    settings            JSONB NOT NULL DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    email               VARCHAR(320) NOT NULL,
    role                VARCHAR(50) NOT NULL DEFAULT 'employee',
    status              VARCHAR(30) NOT NULL DEFAULT 'active',
    fhir_patient_id     VARCHAR(100),  -- reference to FHIR Patient resource
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organization_id, email)
);
```

### Clinical Domain (FHIR Resources in PostgreSQL)

```sql
-- FHIR resource store: stores any FHIR resource type as JSONB
CREATE TABLE fhir_resources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    fhir_id         VARCHAR(100) NOT NULL,          -- FHIR resource logical ID
    resource_type   VARCHAR(100) NOT NULL,           -- Patient, Questionnaire, etc.
    organization_id UUID NOT NULL REFERENCES organizations(id),
    version_id      INTEGER NOT NULL DEFAULT 1,
    status          VARCHAR(50),                     -- FHIR resource status
    resource        JSONB NOT NULL,                  -- Full FHIR resource as JSONB
    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(fhir_id, resource_type, organization_id, version_id)
);

CREATE INDEX idx_fhir_type_org ON fhir_resources (resource_type, organization_id);
CREATE INDEX idx_fhir_resource ON fhir_resources USING GIN (resource);
CREATE INDEX idx_fhir_status ON fhir_resources (resource_type, status);
```

### FHIR Resource Examples

#### Patient (Employee Health Profile)

```json
{
    "resourceType": "Patient",
    "id": "emp-uuid-12345",
    "meta": {
        "versionId": "1",
        "lastUpdated": "2026-05-25T10:00:00Z",
        "security": [
            { "system": "http://terminology.hl7.org/CodeSystem/v3-Confidentiality",
              "code": "R", "display": "Restricted" }
        ]
    },
    "identifier": [
        { "system": "https://wellbeing-platform.example/employee-id",
          "value": "EMP-2847" }
    ],
    "name": [{ "family": "Smith", "given": ["Jane"] }],
    "telecom": [
        { "system": "email", "value": "jane.smith@example.com" }
    ],
    "extension": [
        { "url": "https://wellbeing-platform.example/department",
          "valueString": "Engineering" },
        { "url": "https://wellbeing-platform.example/location",
          "valueString": "New York" },
        { "url": "https://wellbeing-platform.example/is-deskless",
          "valueBoolean": false }
    ]
}
```

#### Questionnaire (PHQ-9 Instrument)

```json
{
    "resourceType": "Questionnaire",
    "id": "phq-9-v1",
    "status": "active",
    "title": "Patient Health Questionnaire (PHQ-9)",
    "code": [
        { "system": "http://loinc.org", "code": "44249-1",
          "display": "PHQ-9 quick depression assessment panel" }
    ],
    "item": [
        {
            "linkId": "phq9-q1",
            "text": "Little interest or pleasure in doing things",
            "type": "choice",
            "answerOption": [
                { "valueCoding": { "code": "0", "display": "Not at all" } },
                { "valueCoding": { "code": "1", "display": "Several days" } },
                { "valueCoding": { "code": "2", "display": "More than half the days" } },
                { "valueCoding": { "code": "3", "display": "Nearly every day" } }
            ]
        }
    ]
}
```

#### QuestionnaireResponse (Completed Assessment)

```json
{
    "resourceType": "QuestionnaireResponse",
    "id": "qr-uuid-67890",
    "questionnaire": "Questionnaire/phq-9-v1",
    "status": "completed",
    "subject": { "reference": "Patient/emp-uuid-12345" },
    "authored": "2026-05-25T10:30:00Z",
    "item": [
        { "linkId": "phq9-q1", "answer": [{ "valueCoding": { "code": "2" } }] },
        { "linkId": "phq9-q2", "answer": [{ "valueCoding": { "code": "1" } }] }
    ],
    "extension": [
        { "url": "https://wellbeing-platform.example/total-score",
          "valueInteger": 16 },
        { "url": "https://wellbeing-platform.example/severity",
          "valueString": "moderately_severe" },
        { "url": "https://wellbeing-platform.example/care-recommendation",
          "valueString": "therapy" }
    ]
}
```

#### CarePlan (Active Care Pathway)

```json
{
    "resourceType": "CarePlan",
    "id": "cp-uuid-11111",
    "status": "active",
    "intent": "plan",
    "subject": { "reference": "Patient/emp-uuid-12345" },
    "category": [
        { "coding": [{ "system": "https://wellbeing-platform.example/care-type",
                        "code": "therapy", "display": "Therapy" }] }
    ],
    "period": { "start": "2026-03-01" },
    "supportingInfo": [
        { "reference": "QuestionnaireResponse/qr-uuid-67890" }
    ],
    "activity": [
        {
            "detail": {
                "kind": "Appointment",
                "status": "completed",
                "description": "Initial therapy session",
                "scheduledPeriod": { "start": "2026-03-05T14:00:00Z" },
                "performer": [{ "reference": "Practitioner/prov-uuid-222" }]
            }
        },
        {
            "detail": {
                "kind": "Appointment",
                "status": "scheduled",
                "description": "Follow-up session",
                "scheduledPeriod": { "start": "2026-03-19T14:00:00Z" },
                "performer": [{ "reference": "Practitioner/prov-uuid-222" }]
            }
        }
    ],
    "goal": [
        { "reference": "Goal/goal-uuid-333" }
    ]
}
```

#### Observation (Burnout Risk Score)

```json
{
    "resourceType": "Observation",
    "id": "obs-burnout-uuid",
    "status": "final",
    "category": [
        { "coding": [{ "system": "https://wellbeing-platform.example/observation-category",
                        "code": "burnout-risk" }] }
    ],
    "code": {
        "coding": [{ "system": "https://wellbeing-platform.example/signal",
                      "code": "composite-burnout-risk" }]
    },
    "subject": { "reference": "Patient/emp-uuid-12345" },
    "effectiveDateTime": "2026-05-25",
    "valueQuantity": { "value": 0.78, "unit": "score" },
    "component": [
        { "code": { "coding": [{ "code": "calendar-density" }] },
          "valueQuantity": { "value": 0.82, "unit": "score" } },
        { "code": { "coding": [{ "code": "overtime-hours" }] },
          "valueQuantity": { "value": 12.5, "unit": "hours" } },
        { "code": { "coding": [{ "code": "communication-volume-zscore" }] },
          "valueQuantity": { "value": 1.8, "unit": "z-score" } }
    ]
}
```

### Care Pathway Knowledge Graph (Neo4j or Apache AGE)

```cypher
// Node types
(:Employee {id, org_id, department, location, hire_date})
(:Assessment {id, instrument, score, severity, date})
(:CarePathway {id, type, status, priority, start_date})
(:Provider {id, name, type, specializations, languages, availability})
(:Session {id, type, status, date, duration})
(:Challenge {id, title, dimension, start_date, end_date})
(:BurnoutSignal {id, date, composite_score, risk_level})
(:WellnessDimension {name})  // physical, mental, financial, social, etc.
(:Intervention {id, type, evidence_level})

// Relationships
(:Employee)-[:COMPLETED]->(:Assessment)
(:Employee)-[:ON_PATHWAY]->(:CarePathway)
(:CarePathway)-[:TRIGGERED_BY]->(:Assessment)
(:CarePathway)-[:INCLUDES]->(:Session)
(:Session)-[:PROVIDED_BY]->(:Provider)
(:Provider)-[:SPECIALIZES_IN]->(:WellnessDimension)
(:Employee)-[:ENROLLED_IN]->(:Challenge)
(:Challenge)-[:TARGETS]->(:WellnessDimension)
(:Employee)-[:HAS_SIGNAL]->(:BurnoutSignal)
(:Employee)-[:REPORTS_TO]->(:Employee)
(:Intervention)-[:ADDRESSES]->(:WellnessDimension)
(:CarePathway)-[:APPLIES]->(:Intervention)
(:Assessment)-[:MEASURES]->(:WellnessDimension)

// Example: AI care routing query
// "Find therapists for work anxiety who speak Spanish and have openings this week"
MATCH (p:Provider)-[:SPECIALIZES_IN]->(d:WellnessDimension {name: 'mental'})
WHERE 'anxiety' IN p.specializations
  AND 'es' IN p.languages
  AND p.availability = true
RETURN p
ORDER BY p.match_score DESC
LIMIT 5;

// Example: Burnout cascade analysis
// "Which teams have employees with escalating burnout AND declining assessment scores?"
MATCH (e:Employee)-[:HAS_SIGNAL]->(b:BurnoutSignal)
WHERE b.composite_score > 0.7
  AND b.date > date() - duration('P30D')
WITH e, AVG(b.composite_score) AS avg_burnout
MATCH (e)-[:COMPLETED]->(a:Assessment)
WHERE a.instrument = 'PHQ-9'
  AND a.date > date() - duration('P90D')
WITH e, avg_burnout, COLLECT(a) AS assessments
WHERE SIZE(assessments) >= 2
  AND assessments[-1].score > assessments[0].score  -- score increasing = worsening
RETURN e.department, COUNT(e) AS at_risk_count, AVG(avg_burnout) AS dept_avg_burnout
ORDER BY at_risk_count DESC;

// Example: Care pathway effectiveness
// "What interventions led to the best PHQ-9 improvements?"
MATCH (e:Employee)-[:ON_PATHWAY]->(cp:CarePathway)-[:APPLIES]->(i:Intervention)
WHERE cp.status = 'completed'
MATCH (e)-[:COMPLETED]->(pre:Assessment {instrument: 'PHQ-9'})
WHERE pre.date < cp.start_date
MATCH (e)-[:COMPLETED]->(post:Assessment {instrument: 'PHQ-9'})
WHERE post.date > cp.start_date
WITH i, AVG(pre.score - post.score) AS avg_improvement, COUNT(e) AS sample_size
WHERE sample_size >= 10
RETURN i.type, avg_improvement, sample_size
ORDER BY avg_improvement DESC;
```

### Engagement Domain (Relational -- Non-Clinical)

```sql
-- Wellness challenges, rewards, and engagement stay relational
-- (These are NOT clinical data and don't need FHIR representation)

CREATE TABLE wellness_challenges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    title           VARCHAR(255) NOT NULL,
    dimension       VARCHAR(50) NOT NULL,
    config          JSONB NOT NULL,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE challenge_enrollments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    challenge_id    UUID NOT NULL REFERENCES wellness_challenges(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    progress_value  NUMERIC DEFAULT 0,
    progress_data   JSONB NOT NULL DEFAULT '{}',
    completed       BOOLEAN DEFAULT FALSE,
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(challenge_id, user_id)
);

CREATE TABLE reward_accounts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID UNIQUE NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    balance_points  INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE reward_transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    transaction_type VARCHAR(20) NOT NULL,
    points          INTEGER NOT NULL,
    source_type     VARCHAR(100),
    source_id       UUID,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE activity_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    activity_type   VARCHAR(100) NOT NULL,
    source          VARCHAR(100) NOT NULL,
    value           NUMERIC NOT NULL,
    unit            VARCHAR(50) NOT NULL,
    recorded_at     TIMESTAMPTZ NOT NULL,
    raw_data        JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);
```

### FHIR API Layer

```
┌───────────────────────────────────────────────────────┐
│                    API Gateway                         │
│              (SMART on FHIR + OAuth 2.0)              │
├───────────────────────────────────────────────────────┤
│                                                       │
│   /fhir/Patient/{id}                                  │
│   /fhir/Questionnaire/{id}                            │
│   /fhir/QuestionnaireResponse?patient={id}            │
│   /fhir/CarePlan?patient={id}&status=active           │
│   /fhir/Observation?patient={id}&category=burnout-risk│
│   /fhir/Practitioner?specialty=anxiety&language=es    │
│                                                       │
│   /api/v1/challenges                                  │
│   /api/v1/rewards                                     │
│   /api/v1/activities                                  │
│   /api/v1/analytics/burnout                           │
│   /api/v1/analytics/outcomes                          │
│                                                       │
├───────────────────────────────────────────────────────┤
│                                                       │
│   FHIR Resources ──► fhir_resources (PostgreSQL JSONB)│
│                  ──► Knowledge Graph (Neo4j/AGE)      │
│                                                       │
│   Engagement    ──► Relational tables (PostgreSQL)    │
│                                                       │
│   Analytics     ──► Graph queries + Materialized views│
│                                                       │
└───────────────────────────────────────────────────────┘
```

---

## Pros and Cons

### Pros

- **Healthcare interoperability by default.** FHIR-native resources can be exchanged with EHR systems (Epic, Cerner), health plans, and clinical research partners without transformation. PHQ-9 assessments are already represented as standard FHIR QuestionnaireResponse resources with LOINC codes, making clinical data portable.
- **Enterprise procurement advantage.** FHIR compliance is increasingly expected by healthcare buyers and health plans. Spring Health's Alma acquisition connects to health plan billing; a FHIR-native platform is positioned for similar integrations.
- **Graph-powered AI care routing.** The knowledge graph enables sophisticated care matching that traverses provider specializations, availability, languages, patient preferences, and clinical history in a single query. This is the technical foundation for the "AI-powered care routing" feature that differentiates clinical platforms.
- **Outcome analytics via graph traversal.** Queries like "which interventions produce the best PHQ-9 improvements for employees in engineering departments with moderate depression?" are natural graph traversals but would require complex multi-table joins in a relational model.
- **Clinical research readiness.** FHIR-native data can be exported for clinical validation studies, IRB submissions, and peer-reviewed outcomes research. This supports the clinical credibility required for enterprise procurement.
- **SMART on FHIR app ecosystem.** Third-party clinical apps (therapy tools, specialized assessments) can integrate via the SMART on FHIR launch framework without custom integration work.

### Cons

- **Highest implementation complexity.** This approach requires expertise in three domains: FHIR specification, graph databases, and relational database design. The team must understand FHIR resource modeling, Cypher/GQL query language, and PostgreSQL -- a rare combination.
- **FHIR verbosity.** FHIR resources are verbose by design (a simple PHQ-9 response is hundreds of lines of JSON). Storage requirements are higher than a compact relational model. Queries on nested FHIR JSON structures are more complex than querying flat relational columns.
- **Graph database operations.** Running Neo4j (or Apache AGE) alongside PostgreSQL doubles the operational surface. Data must be synchronized between the FHIR resource store and the graph layer, introducing eventual consistency concerns.
- **Over-engineering risk for MVP.** A wellbeing platform in its research phase does not need EHR interoperability or clinical research data exports on day one. The FHIR overhead may slow initial development without delivering immediate user value.
- **Limited FHIR tooling for non-clinical data.** Wellness challenges, rewards, and gamification have no natural FHIR representation. The platform necessarily becomes a dual-model system (FHIR for clinical, relational for engagement), increasing cognitive complexity.
- **Graph query performance tuning.** Graph queries with multiple hops (e.g., finding burnout cascades across organizational hierarchies) require careful index design and query optimization in Neo4j. Poorly written Cypher queries can be extremely slow.

---

## Technology Recommendations

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| FHIR resource store | PostgreSQL 16+ with JSONB | Stores FHIR resources natively; GIN indexes for resource queries |
| FHIR server | HAPI FHIR (Java) or custom (Node.js) | HAPI provides complete FHIR R4/R5 compliance; custom is lighter-weight |
| Knowledge graph | Neo4j Community or Apache AGE (PostgreSQL extension) | Neo4j for full graph power; AGE to stay within PostgreSQL |
| Engagement database | PostgreSQL 16+ | Standard relational for challenges, rewards, activities |
| Graph sync | Change Data Capture (Debezium) | Sync FHIR resource changes to graph layer in near-real-time |
| API gateway | SMART on FHIR launch framework + custom REST | FHIR endpoints for clinical data; REST for engagement data |
| Authentication | OAuth 2.0 + OpenID Connect + SMART on FHIR scopes | Clinical-grade access control with granular FHIR resource permissions |
| Terminology | LOINC, SNOMED CT (via FHIR ValueSet) | Standard clinical coding for assessments, conditions, observations |
| Audit | FHIR AuditEvent resources + pgAudit | HIPAA-compliant audit trail using FHIR-native audit resources |

---

## Migration and Scaling Considerations

- **Phased adoption.** Start with the relational engagement model and a simple JSONB-based assessment store (Suggestion 3). Introduce FHIR resource modeling when the platform begins integrating with health plans or EHR systems. Add the graph layer when AI care routing demands exceed what SQL can deliver.
- **Apache AGE vs. Neo4j.** If the team wants to minimize operational complexity, Apache AGE (a PostgreSQL extension) provides graph query capabilities within PostgreSQL itself. This eliminates the need for a separate database but offers less query performance and fewer features than Neo4j. Start with AGE; migrate to Neo4j if graph query complexity demands it.
- **FHIR resource versioning.** The `version_id` column in `fhir_resources` supports FHIR's versioning requirements. Each update creates a new version; previous versions are retained for audit trail and temporal queries.
- **Data residency.** Deploy separate PostgreSQL + graph instances per region. FHIR resource partitioning by `organization_id` enables per-tenant data isolation.
- **Graph warm-up.** Pre-compute common graph traversals (provider matching, team burnout analysis) as cached results with TTL-based invalidation. Graph queries are expensive; caching is essential for dashboard responsiveness.
- **FHIR bulk export.** Implement FHIR Bulk Data Export (NDJSON format) for clinical research partners and health plan data exchange. This is a standardized API for large-scale data extraction.
- **Terminology server.** Deploy a FHIR terminology server (or use a hosted service) for LOINC, SNOMED CT, and ICD-10 code lookups. Clinical coding is essential for interoperability but adds infrastructure.
- **Migration from simpler models.** If starting with Suggestion 1 or 3, assessment data can be transformed into FHIR QuestionnaireResponse resources through a one-time migration script. The relational schema maps naturally to FHIR resource fields.
