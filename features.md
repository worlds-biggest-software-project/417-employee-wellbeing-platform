# Employee Wellbeing Platform — Feature & Functionality Survey

> Candidate #417 · Researched: 2026-05-07

---

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Lyra Health | Clinical mental health platform | Commercial SaaS (PEPM) | https://www.lyrahealth.com/ |
| Spring Health | Precision mental healthcare + EAP | Commercial SaaS (PEPM) | https://www.springhealth.com/ |
| Modern Health | Global mental health benefits | Commercial SaaS (PEPM or usage-based) | https://www.modernhealth.com/ |
| Personify Health | Holistic wellbeing + benefits admin | Commercial SaaS | https://personifyhealth.com/ |
| Wellhub (Gympass) | Fitness + wellness marketplace | Commercial SaaS (tiered per employee) | https://wellhub.com/ |
| Wellable | Corporate wellness + incentives | Commercial SaaS | https://www.wellable.co/ |
| Limeade | Engagement + burnout analytics | Commercial SaaS | https://www.limeade.com/ |
| BetterMe Business | Physical + mental integrated wellness | Commercial SaaS | https://betterme.world/corporate-wellness |
| Headspace for Work | Mindfulness + EAP-adjacent care | Commercial SaaS | https://organizations.headspace.com/ |
| Vantage Fit | Gamified wellness + recognition suite | Commercial SaaS | https://www.vantagefit.io/ |

---

## Feature Analysis by Solution

### Lyra Health

**Core features**
- Access to therapists, coaches, and psychiatrists via text, video, and in-person referral
- AI-powered clinical routing: natural language symptom triage to appropriate care level
- Lyra AI — conversational AI guide for mild-to-moderate challenges (burnout, sleep, stress)
- Voice mode for members who prefer speaking to typing over chat
- Lyra Link: secure data-sharing layer connecting adjacent benefits (MSK, fertility, chronic conditions, weight management, cancer, financial wellness)
- 24/7 digital care access with no session waitlists for digital pathways
- HR analytics dashboard with aggregate utilisation and clinical outcome reporting
- Global provider network with local licensure verification

**Differentiating features**
- "Lyra Empower" integrated platform combining care, technology, and provider network in one contract
- Clinical-grade AI guide scaled globally with vetted safety guardrails
- Lyra Link partnership ecosystem for cross-benefit data integration

**UX patterns**
- Member app with guided onboarding and personalised care plan display
- Natural language search for care resources
- In-app scheduling for therapy and coaching sessions

**Integration points**
- Benefits administration platforms (Benefitfocus, Businessolver, bswift)
- HRIS eligibility file exchange
- No public REST API; integrations handled via Lyra Link partnership programme

**Known gaps**
- No public developer API; integration requires enterprise partnership agreement
- Physical wellness and financial wellness require third-party add-ons via Lyra Link
- Primarily a US-centric clinical network with limited depth in some international markets

**Licence / IP notes**
- Proprietary SaaS; no open-source components publicly disclosed
- "Lyra Empower" and "Lyra Link" are registered trademarks

---

### Spring Health

**Core features**
- AI-powered Precision Mental Healthcare: screens members for 10+ mental health conditions and assigns personalised care plans
- Care types spanning self-guided tools, coaching, therapy, medication management (psychiatry), and specialty care
- Access to in-network providers for high-acuity conditions: substance use, severe mood and anxiety disorders, PTSD, eating disorders
- EAP+ replacement service: first 10 sessions per calendar year at no cost to employee
- Care navigator support for members navigating complex care needs
- HRIS, payroll, and benefits administration integration for enrolment and eligibility
- Outcomes reporting: 92% of members achieve meaningful clinical improvement

**Differentiating features**
- 2026 acquisition of Alma: expanded to 170 million lives globally; now supports employer + health plan channels
- "Lifelong mental health platform" positioning — continuity of care beyond employment relationship
- Machine learning care plan assignment based on clinical screeners (not just availability)

**UX patterns**
- Clinical intake assessment at onboarding; care plan display with clear next steps
- Member app + web portal; provider video sessions within platform
- Care navigator reachable by chat or phone for triage questions

**Integration points**
- HRIS systems (Workday, ADP, BambooHR) for eligibility management
- Health plan billing integration post-Alma acquisition
- No documented public REST API

**Known gaps**
- Pricing requires direct sales engagement; no self-service tier for SMBs
- Physical wellness not included; financial wellness absent
- International depth limited outside English-speaking markets despite global reach claim

**Licence / IP notes**
- Proprietary SaaS; Precision Mental Healthcare technology is proprietary IP

---

### Modern Health

**Core features**
- Global provider network spanning 200+ countries and territories, 80+ languages
- Evidence-based care continuum: self-guided digital programmes through crisis care
- Culturally responsive care with local provider matching
- Flexible pricing: PEPM or usage-based models
- Clinically validated outcomes measurement (PHQ-9, GAD-7 improvement tracking)
- Manager and team tools: resources for supporting team wellbeing conversations
- ERG (Employee Resource Group) programming for community-based wellbeing

**Differentiating features**
- Broadest global reach of any platform in the category (200+ countries)
- Genuine multilingual provider network (80+ languages; not just translation)
- PEPM vs usage-based pricing flexibility for different employer risk tolerances

**UX patterns**
- Self-assessment at onboarding to personalise care pathway
- Member app with content library, coaching scheduling, and therapy booking
- Progress tracking against personalised care goals

**Integration points**
- SSO (SAML, OIDC)
- HRIS eligibility files
- Benefits administration platforms

**Known gaps**
- No documented public API; integration via enterprise contract only
- Physical wellness not in scope
- Financial wellness absent

**Licence / IP notes**
- Proprietary SaaS

---

### Personify Health

**Core features**
- Unified platform: wellbeing, care navigation, benefits administration, and rewards
- AI-driven personalisation adapting health journeys in real time
- Health coaching, on-demand content, and wellness challenges
- Predictive and prescriptive analytics; ROI/VOI reporting dashboards
- Real-time employer insights by location, team, and demographic segment
- Support areas: stress management, sleep, grief, addiction recovery, chronic condition management
- Developer portal with REST API and Swagger documentation (developers.personifyhealth.com)
- Webhook support and sandbox environment for integration testing

**Differentiating features**
- Only platform combining wellbeing, benefits administration, and care navigation in a single contract
- Personify Health + Wellhub API partnership for gym/fitness benefit integration
- Novus API suite for reporting, automation, and custom application development

**UX patterns**
- Personalised health journey displayed on member dashboard
- Reward wallet visible and redeemable in-app
- Employer admin portal with advanced analytics and customisable dashboards

**Integration points**
- Public REST API (developers.personifyhealth.com) — OAuth-based
- SFTP eligibility file exchange
- Wellhub API integration (real-time data sync)
- Benefits administration and payroll connectors
- SSO (SAML 2.0, OIDC)

**Known gaps**
- Clinical mental health access less deep than Lyra or Spring Health
- API documentation behind registration wall; not fully open
- Complex platform may require significant implementation time

**Licence / IP notes**
- Proprietary SaaS; formed from 2023 merger of Virgin Pulse and Personify Health

---

### Wellhub (formerly Gympass)

**Core features**
- Access to 77,000+ in-person gyms and studios globally
- 60+ premium wellness app licences per employee (fitness, mindfulness, nutrition, therapy, sleep, financial support)
- 1:1 support from personal trainers, certified dietitians, and mental health coaches
- Employer dashboard: enrolment, utilisation, and engagement reporting by location
- Automated invoicing and eligibility file management
- BambooHR HRIS integration; 80+ country coverage

**Differentiating features**
- Physical gym and studio network access — unique in the category
- App marketplace model: employees choose from 60+ apps rather than one platform
- Breadth of wellness modalities: sobriety, women's health, financial support included

**UX patterns**
- Employee-facing marketplace of wellness options
- Employer dashboard with real-time utilisation metrics
- Marketing asset library for HR communications

**Integration points**
- REST API (developer-hub.wellhub.com) — documented and publicly accessible
- SSO integration
- SFTP file exchange for eligibility
- BambooHR, Workday, and other HRIS native integrations
- Personify Health real-time API partnership

**Known gaps**
- Mental health clinical access depth inferior to clinical platforms (coaching-only in most tiers)
- Physical gym access irrelevant for fully remote or deskless workforces
- No outcomes measurement or clinical reporting

**Licence / IP notes**
- Proprietary SaaS (formerly Gympass; rebranded Wellhub 2023)

---

### Wellable

**Core features**
- Eight dimensions of wellbeing: physical, mental, emotional, social, occupational, intellectual, financial, environmental
- Gamified challenge library with diverse holistic activity options
- Rewards wallet: nearly 1,000 gift card brands globally for incentive redemption
- Peer recognition with in-app shout-outs and monetary rewards
- Live and virtual wellness services led by expert facilitators
- 24/7 access to wellness videos, tools, and resources
- Dedicated Customer Success Manager for each client
- Microsoft Teams and Slack integration for challenge notifications

**Differentiating features**
- Broadest wellbeing dimension coverage (eight dimensions) in a single platform
- Strongest incentive and recognition engine in the holistic wellness segment
- 94% CSM satisfaction rating — emphasis on white-glove service

**UX patterns**
- Mobile app (iOS and Android) and web browser with feature parity
- Challenge-centric engagement model; leaderboards and progress tracking
- Admin portal with programme reporting and participation analytics

**Integration points**
- Fitness tracker integrations: Fitbit, Apple Health, Garmin, Google Fit
- Microsoft Teams and Slack for notifications
- 200+ HRIS systems, 100+ SSO providers, 100+ fitness platforms (via connector layer)
- SAML, OIDC for SSO

**Known gaps**
- Device data sync reliability complaints (Fitbit/Apple Health not syncing automatically)
- No clinical mental health access — wellness content only
- Retroactive point retrieval not supported when sync fails

**Licence / IP notes**
- Proprietary SaaS; Boston-based; operates in 45+ countries

---

### Limeade

**Core features**
- Personalised wellbeing recommendations via AI-powered Limeade Coach
- Engagement analytics: participation, strategic indicators, and predictive analytics
- Burnout heat mapping: customisable dashboards surfacing burnout and turnover risk by team
- Coaching, feedback surveys, and recognition tools
- Multilingual product experience with pre-translated content
- Reaches 3 million+ employees globally; 25%+ of Fortune 100

**Differentiating features**
- Most mature burnout and turnover risk analytics in the category
- Predictive analytics dashboard explicitly positioned as a burnout detection tool for HR
- Deep Fortune 100 enterprise penetration across healthcare, retail, financial services, and technology

**UX patterns**
- Single app and web interface for employees
- Aggregate heat maps for HR leaders (not individual surveillance)
- Self-service analytics for programme reporting

**Integration points**
- HRIS eligibility integration
- SSO
- Programme reporting APIs (not fully documented publicly)

**Known gaps**
- Narrower clinical mental health offering than Lyra/Spring Health
- No physical gym network access
- API access requires enterprise agreement; no developer-facing documentation

**Licence / IP notes**
- Proprietary SaaS; acquired by WebMD Health Services (part of Internet Brands) in 2022

---

### BetterMe Business

**Core features**
- Two integrated apps: mental wellness and physical wellness
- Guided workout plans including prenatal and mobility-friendly options
- Nutrition guidance, tracking, and alignment with established nutritional principles
- Guided meditations and breathing exercises
- Team challenges with social participation layer
- Zoom-integrated team workouts and mindfulness breaks
- Centralised HR admin portal with participation and usage insights

**Differentiating features**
- Strongest physical + mental integration in a single mobile-first platform
- Zoom-native team wellness moments (unique collaborative feature)
- Inclusive workout library (prenatal, mobility) for diverse workforce needs

**UX patterns**
- Mobile-first; separate mental and physical wellness app personas
- Manager-led Zoom huddle integration for scheduled team moments
- HR admin portal for programme rollout management

**Integration points**
- Zoom native integration
- HR admin portal (no public API documented)
- No documented HRIS or SSO integration in public sources

**Known gaps**
- No clinical mental health access (therapy, psychiatry absent)
- No published REST API or HRIS integration documentation
- Limited incentive/rewards functionality
- No burnout analytics or HR reporting beyond participation

**Licence / IP notes**
- Proprietary SaaS; Ukrainian-founded; global operations

---

### Headspace for Work

**Core features**
- Mindfulness content library: guided meditation, sleep content, focus music
- Stress management programmes and structured learning paths
- Therapy and psychiatry access as modular add-ons
- EAP-adjacent coaching services
- Manager resources: tools for supporting team wellbeing conversations
- SSO for frictionless employee access
- Anonymised admin analytics on engagement and stress trends
- "Mindful Workday" collection for micro-breaks between meetings

**Differentiating features**
- Strongest consumer brand recognition in the category — employee familiarity drives adoption
- Content-first model reduces reliance on clinical provider availability
- Manager-specific resources not commonly found in clinical platforms

**UX patterns**
- Consumer-grade app experience with enterprise admin overlay
- Structured learning paths alongside open content library
- Admin dashboard with engagement visualisation without individual tracking

**Integration points**
- SSO (SAML-based)
- HRIS eligibility files
- No documented REST API

**Known gaps**
- Engagement drop-off after initial rollout unless company actively promotes it
- Clinical depth (therapy, psychiatry) requires add-on contract; not included by default
- No physical wellness, financial wellness, or incentive management
- No burnout analytics or predictive HR reporting

**Licence / IP notes**
- Proprietary SaaS; consumer and enterprise products on same underlying platform

---

### Vantage Fit

**Core features**
- AI-powered gamified wellness challenges (physical, mental, nutritional, heart health)
- Part of Vantage Circle suite: Recognition, Pulse (surveys), Perks (discounts)
- Activity tracking and leaderboards
- Health coaching content
- Admin analytics on participation and health metrics
- Fitness device integrations

**Differentiating features**
- Only platform natively bundled into a broader employee recognition and perks suite
- Gamification depth: multi-dimensional health challenges with scoring
- Suite expansion without vendor switching (recognition, surveys, perks, wellness in one contract)

**UX patterns**
- Challenge-centric engagement with leaderboards
- Mobile app-first experience
- HR admin reporting on engagement and health metrics

**Integration points**
- Fitness tracker integrations (Fitbit, Apple Health, Google Fit)
- HRIS integration (details not publicly documented)
- SSO

**Known gaps**
- No clinical mental health access
- Limited therapy, coaching, or EAP functionality
- Financial wellness absent as standalone
- API documentation not publicly available

**Licence / IP notes**
- Proprietary SaaS; Vantage Circle is India-headquartered with global operations

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Employee-facing mobile app (iOS and Android) with self-guided content
- Mental wellness content library (meditation, stress management, sleep)
- Admin dashboard with aggregate utilisation reporting
- SSO integration (SAML or OIDC)
- HRIS eligibility file exchange (SFTP or API-based)
- Privacy controls: aggregate-only reporting, no individual surveillance for HR
- Clinical screeners or self-assessment at onboarding (PHQ-9, GAD-7 equivalents)
- EAP-style work-life support services (legal, financial advice referrals)

### Differentiating Features
- AI-powered care routing and personalised care plans (Spring Health, Lyra)
- Predictive burnout and turnover risk analytics for HR (Limeade, Personify Health)
- Physical gym and studio access network (Wellhub)
- Gamified multi-dimensional challenges with reward redemption (Wellable, Vantage Fit)
- Clinically-validated outcomes measurement (PHQ-9/GAD-7 improvement tracking) with employer reporting
- Cross-benefit data sharing layer (Lyra Link)
- Voice/conversational AI care companion (Lyra AI)
- Global multilingual provider network (Modern Health)

### Underserved Areas / Opportunities
- Financial wellness: mentioned by all platforms but deeply integrated by none; typically a referral-only service
- Deskless and frontline worker UX: most platforms are knowledge-worker-centric; offline-capable or SMS-based access is rare
- Caregiver wellbeing: eldercare and childcare stress largely unaddressed beyond EAP phone referrals
- Manager capability building: tools to help managers have wellbeing conversations are sparse (Headspace has some; others largely absent)
- Neurodiversity and accessibility: WCAG compliance and neurodivergence-friendly UX rarely documented
- Longitudinal care continuity: most platforms reset when employment ends; Spring Health is first to address with Alma acquisition
- Small and mid-market (SMB) pricing and self-service: nearly all require enterprise sales engagement
- Transparent API and developer ecosystem: Personify Health and Wellhub are outliers; most platforms have no public API

### AI-Augmentation Candidates
- Burnout prediction from passive signals (calendar density, communication patterns, overtime hours)
- Intelligent care routing: matching employee to right care type and urgency level from natural language description
- Personalised wellbeing programme curation: adapting daily recommendations to individual health data and preferences
- Automated clinical outcomes reporting: parsing PHQ-9/GAD-7 trends to generate ROI reports without manual HR effort
- Manager coaching: AI-drafted conversation guides for managers based on team wellbeing signal aggregates

---

## Legal & IP Summary

All surveyed platforms are proprietary commercial SaaS products with no open-source components publicly disclosed. Clinical assessment instruments (PHQ-9, GAD-7) are in the public domain. The PHQ-9 was developed by Pfizer Inc. and is available for unrestricted use without permission or licence fees. The GAD-7 was similarly released into the public domain. No patent concerns were identified for using these scoring instruments in a digital health application. Wellhub's developer REST API and Personify Health's Novus API are documented for integration use but governed by partner agreements. No trademark conflicts were identified with the generic term "employee wellbeing platform"; individual product names (Lyra Empower, Lyra Link, Wellhub, Personify Health) are registered marks and must not be used in a competing product.

---

## Recommended Feature Scope

**Must-have (MVP)**
- Employee mobile app with self-guided mental wellness content (meditation, stress, sleep)
- Onboarding clinical screener (PHQ-9 / GAD-7) with personalised care pathway recommendation
- EAP-adjacent work-life support access (financial, legal, childcare referral directory)
- Aggregate HR analytics dashboard: utilisation, programme engagement, anonymised burnout risk signals
- SSO (SAML 2.0 / OIDC) and HRIS eligibility file import (SFTP + REST API)
- HIPAA-compliant and GDPR-compliant data architecture with clear data residency controls

**Should-have (v1.1)**
- AI-powered care routing: natural language intake to appropriate care type
- Gamified wellness challenges with incentive/reward redemption
- Physical wellness integrations (Fitbit, Apple Health, Garmin connectors)
- Burnout and turnover risk predictive analytics (aggregate heat maps per team)
- Financial wellness module: budgeting tools, debt management resources, earned wage access referral
- Manager toolkit: wellbeing conversation guides, team signal dashboards

**Nice-to-have (backlog)**
- Conversational AI wellbeing companion (voice and text) for daily check-ins
- Cross-benefit data sharing layer (MSK, fertility, chronic condition integrations)
- Longitudinal care continuity beyond employment (portable care record)
- Deskless/frontline worker mode (SMS-accessible, offline-capable)
- Open REST API and developer portal for third-party integrations
- Multilingual provider network for global deployment (20+ languages minimum)
