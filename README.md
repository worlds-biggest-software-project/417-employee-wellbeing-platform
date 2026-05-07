# Employee Wellbeing Platform

> Part of the [worlds-biggest-software-project](https://github.com/worlds-biggest-software-project) initiative.
>
> An AI-native, open-source platform that unifies mental health access, burnout detection, and financial wellness into a single employer-managed benefit -- replacing fragmented point solutions and underutilised EAPs.

Employee wellbeing platforms help organisations support the physical, mental, financial, and social health of their workforce. This project targets the gap between expensive clinical-grade platforms (Lyra Health, Spring Health) and shallow engagement tools (step challenges, meditation libraries) by delivering clinically-grounded care routing, predictive burnout analytics, and holistic wellness programming in a single open-source system. It is designed for HR leaders, benefits administrators, and people operations teams at organisations of any size.

---

## Why Employee Wellbeing Platform?

- **Traditional EAPs are failing.** Utilisation rates on phone-based EAP programmes hover around 3--6% of eligible employees, while modern digital platforms report 20--40% active engagement. The incumbent model of referral-based counselling with 6--8 session limits is being replaced, but only by expensive proprietary alternatives.
- **Clinical platforms are enterprise-only.** Lyra Health, Spring Health, and Modern Health require enterprise sales engagement and per-employee-per-month contracts with no self-service tier. Small and mid-market employers are effectively locked out of evidence-based mental health benefits.
- **No platform covers all dimensions well.** Clinical platforms lack physical wellness and financial wellness. Holistic wellness platforms lack clinical depth. Financial wellness is "mentioned by all platforms but deeply integrated by none" -- typically limited to referral links.
- **Vendor lock-in with no API ecosystem.** Of ten platforms surveyed, only Personify Health and Wellhub offer documented public APIs. Most require enterprise partnership agreements for any integration, making it impossible for employers to build a connected benefits stack.
- **Deskless and frontline workers are underserved.** Most platforms are designed for knowledge workers at desks. Offline-capable, SMS-accessible, or shift-friendly UX is rare across the category.

---

## Key Features

### Mental Health Access and Care Routing

- Onboarding clinical screener using public-domain instruments (PHQ-9, GAD-7) to assess mental health status
- AI-powered care routing: natural language symptom intake matched to appropriate care type and urgency level
- Personalised care pathway recommendations based on clinical screeners, not just provider availability
- EAP-adjacent work-life support directory: financial, legal, childcare, and eldercare referrals

### Burnout Detection and Predictive Analytics

- Aggregate burnout and turnover risk heat maps surfaced per team, location, and demographic segment
- Passive signal analysis from calendar density, communication patterns, and overtime hours
- Predictive analytics dashboards for HR leaders -- aggregate risk indicators, never individual surveillance
- Automated clinical outcomes reporting: PHQ-9 and GAD-7 trend analysis generating ROI reports without manual effort

### Physical and Financial Wellness

- Gamified wellness challenges across physical, mental, nutritional, and social dimensions
- Fitness tracker integrations: Apple Health, Fitbit, Garmin, Google Fit
- Financial wellness module: budgeting tools, debt management resources, earned wage access referrals
- Incentive and reward redemption engine for programme participation

### Manager and Team Tools

- AI-drafted conversation guides for managers based on aggregated team wellbeing signals
- Team wellbeing signal dashboards for people managers
- Resources for supporting wellbeing conversations without crossing privacy boundaries
- Zoom-compatible team wellness moments (guided breathing, mindfulness breaks)

### Compliance and Integration

- HIPAA-compliant and GDPR-compliant data architecture with configurable data residency
- SSO integration via SAML 2.0 and OIDC
- HRIS eligibility file import via SFTP and REST API
- Open REST API and developer portal for third-party integrations and benefits administration connectors

---

## AI-Native Advantage

AI transforms this platform beyond what incumbents offer in three critical areas. First, intelligent care routing uses natural language processing to triage employees to the right type of care (coaching, therapy, psychiatry, self-guided) based on symptom descriptions rather than rigid decision trees or provider availability. Second, burnout prediction from passive behavioural signals -- calendar density, communication pattern shifts, overtime accumulation -- surfaces workforce risk before it becomes resignation, providing HR with actionable aggregate intelligence. Third, automated outcomes reporting parses clinical assessment trends to generate ROI documentation without the manual effort that currently makes outcomes measurement impractical for most employers.

---

## Tech Stack & Deployment

The platform is designed for self-hosted, cloud, or hybrid deployment to meet data residency requirements that are non-negotiable for mental health data. Clinical assessment instruments (PHQ-9, GAD-7) are public-domain and free to use without licence fees. Integration follows standard patterns: SAML 2.0 / OIDC for SSO, SFTP and REST API for HRIS eligibility exchange, and device integrations via Apple Health, Fitbit, Garmin, and Google Fit APIs. An open developer portal and documented REST API differentiate this from incumbents where integration requires enterprise partnership agreements.

---

## Market Context

The employee wellbeing software market spans clinical mental health platforms (Lyra Health, Spring Health, Modern Health) and holistic wellness engagement tools (Wellable, Limeade, Vantage Fit), both operating on per-employee-per-month commercial SaaS models that require enterprise sales engagement. Employer investment in wellbeing has accelerated post-pandemic as burnout, absenteeism, and attrition costs have made mental health a measurable workforce risk. The primary buyers are HR leaders and benefits administrators at mid-market and enterprise organisations who face increasing CFO pressure to demonstrate clinical outcomes and cost avoidance from wellbeing programme spend.

---

## Project Status

> This project is in the **research and specification phase**.
> Contributions, feedback, and domain expertise are welcome.

---

## Contributing

We welcome contributions from developers, domain experts, and potential users.
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Important:** All contributions must be your own original work or clearly attributed
open-source material with a compatible licence. Copyright infringement and licence
violations will not be tolerated and will result in immediate removal of the offending
contribution. If you are unsure whether a piece of code, text, or other material is
safe to contribute, open an issue and ask before submitting.

---

## Licence

Licence to be determined. See [discussion](#) for context.
