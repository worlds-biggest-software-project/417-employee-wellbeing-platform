# Standards & API Reference

> Project: Employee Wellbeing Platform · Generated: 2026-05-07

---

## Industry Standards & Specifications

### ISO Standards

**ISO 45003:2021 — Psychological Health and Safety at Work**
- URL: https://www.iso.org/standard/64283.html
- The first international standard dedicated to managing psychological health and safety in the workplace. Provides guidelines for identifying psychosocial hazards, assessing risk, and implementing controls within an ISO 45001 occupational health and safety management system. An employee wellbeing platform seeking enterprise procurement will be evaluated against whether employer programmes align with this standard's risk management framework.

**ISO 45001:2018 — Occupational Health and Safety Management Systems**
- URL: https://www.iso.org/standard/63787.html
- The parent standard for occupational health and safety management. ISO 45003 operates as a supplementary guideline within this framework. Relevant to any platform that captures workforce health risk data or produces aggregate health analytics used to inform employer OH&S programmes.

**ISO/IEC 27001:2022 — Information Security Management Systems**
- URL: https://www.iso.org/standard/27001
- The internationally recognised standard for information security management. Mental health data is classified as sensitive personal data under GDPR; ISO 27001 certification provides approximately 75–80% of the controls needed to satisfy GDPR Article 32 security obligations. Enterprise buyers routinely require ISO 27001 certification as a procurement prerequisite for health data platforms.

**ISO/IEC 27701:2019 — Privacy Information Management**
- URL: https://www.iso.org/standard/71670.html
- Extension to ISO 27001 covering privacy information management. Provides a framework for personally identifiable information (PII) controllers and processors, directly supporting GDPR compliance. Particularly relevant given that mental health data constitutes GDPR "special category" data requiring explicit consent and enhanced safeguards.

**ISO/IEC 27018:2019 — PII Protection in Public Clouds**
- URL: https://www.iso.org/standard/76559.html
- Standard for cloud service providers processing personally identifiable information. Relevant when the platform is hosted on public cloud infrastructure (AWS, Azure, GCP); specifies controls for consent management, data deletion, and transparency.

---

### W3C & IETF Standards

**WCAG 2.1 / WCAG 2.2 — Web Content Accessibility Guidelines**
- URL: https://www.w3.org/TR/WCAG22/
- W3C accessibility standard required for public-sector and large enterprise procurement in many jurisdictions (US Section 508, EU EN 301 549). Mental health platforms serving diverse workforces should target WCAG 2.1 AA conformance as a minimum. WCAG 2.2 AA is the current best practice target as of 2026.

**RFC 6749 — The OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- The foundational authorization framework for delegated access to APIs. Required for all third-party integrations (HRIS, benefits administration, fitness trackers) that access data on behalf of the employer or employee. All reviewed platforms use OAuth 2.0 as the basis for API authentication.

**RFC 7519 — JSON Web Token (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- Standard for representing claims as a JSON object inside a cryptographically signed token. The primary token format used in OAuth 2.0 and OpenID Connect flows for API access and SSO sessions.

**RFC 7591 — OAuth 2.0 Dynamic Client Registration**
- URL: https://datatracker.ietf.org/doc/html/rfc7591
- Enables third-party app developers to register OAuth clients dynamically — relevant for a developer portal and open API ecosystem.

**OpenID Connect 1.0 (OIDC)**
- URL: https://openid.net/specs/openid-connect-core-1_0.html
- Identity layer built on OAuth 2.0 providing standardised authentication, ID token format, and userinfo endpoint. The standard used by all enterprise SSO implementations (Okta, Azure AD, Google Workspace). Required for compliant enterprise SSO integration.

**SAML 2.0 — Security Assertion Markup Language**
- URL: https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf
- XML-based standard for enterprise SSO, widely deployed in legacy corporate identity providers. Enterprise HR platforms often require SAML 2.0 support alongside OIDC to support the full range of corporate identity providers.

**SCIM 2.0 — System for Cross-domain Identity Management (RFC 7642–7644)**
- URL: https://datatracker.ietf.org/doc/html/rfc7644
- Protocol for automated provisioning and deprovisioning of user accounts between an HRIS (Workday, BambooHR, ADP) and the wellbeing platform. Eliminates manual eligibility file uploads; reduces time-to-access for new employees and ensures immediate access removal on offboarding.

**RFC 8288 — Web Linking**
- URL: https://datatracker.ietf.org/doc/html/rfc8288
- Defines the Link header and link relation types used in hypermedia APIs. Relevant for REST API pagination and navigation in developer-facing APIs.

---

### Data Model & API Specifications

**HL7 FHIR R4 / R5 — Fast Healthcare Interoperability Resources**
- URL: https://hl7.org/fhir/
- The dominant standard for healthcare data interoperability. FHIR defines structured data models for clinical observations, assessments, and care plans using REST APIs and JSON/XML serialisation. Relevant for platforms that integrate with EHR systems or export clinical outcomes data to health plan partners. PHQ-9 and GAD-7 assessments can be represented as FHIR Questionnaire and QuestionnaireResponse resources.

**SMART on FHIR — App Launch Framework**
- URL: https://hl7.org/fhir/smart-app-launch/
- Combines FHIR with OAuth 2.0 and OpenID Connect to enable EHR-embedded or EHR-connected app launch with clinical context. Allows a wellbeing platform to launch within Epic or Cerner environments with patient context pre-populated, enabling seamless handoff between employer wellbeing and clinical care.

**OpenAPI Specification 3.1 (OAS 3.1)**
- URL: https://spec.openapis.org/oas/v3.1.0
- The industry standard for describing REST APIs in a machine-readable format. Personify Health uses Swagger (OpenAPI 2.0 / 3.x) for their Novus API developer portal. Required for any developer-facing API offering SDK generation, interactive documentation, and automated testing.

**JSON Schema (Draft 2020-12)**
- URL: https://json-schema.org/specification
- Standard for validating JSON document structure. Used in conjunction with OpenAPI for request/response schema validation in REST APIs.

**HL7 V2.x — Legacy Healthcare Messaging**
- URL: https://www.hl7.org/implement/standards/product_brief.cfm?product_id=185
- Older HL7 messaging standard still widely used for ADT (Admission, Discharge, Transfer) and lab result exchange in hospital systems. Less directly relevant to a standalone wellbeing platform but may be encountered when integrating with health plan or EAP legacy systems.

---

### Security & Authentication Standards

**HIPAA — Health Insurance Portability and Accountability Act (US)**
- URL: https://www.hhs.gov/hipaa/index.html
- US federal law governing the privacy and security of Protected Health Information (PHI). The Security Rule requires: TLS 1.2 or higher for data in transit, AES-256 encryption for data at rest, comprehensive audit logs, Business Associate Agreements (BAAs) with all subprocessors. Clinical mental health data qualifies as PHI; any platform storing or processing therapy session notes, clinical assessments, or diagnoses must comply.

**GDPR — General Data Protection Regulation (EU)**
- URL: https://gdpr-info.eu/
- EU regulation governing personal data. Mental health data is "special category" personal data under Article 9 requiring explicit consent or a specific legal basis. Key obligations: data minimisation, purpose limitation, right to erasure, privacy-by-design, data residency options (EU data residency required for many enterprise buyers), Data Protection Impact Assessment (DPIA) mandatory for large-scale processing of sensitive health data.

**CCPA / CPRA — California Consumer Privacy Act / California Privacy Rights Act (US)**
- URL: https://oag.ca.gov/privacy/ccpa
- California state privacy law applying to businesses meeting revenue or data volume thresholds. Grants consumers rights over personal data including health information. Applies alongside HIPAA for California employees.

**OWASP Top 10 — Web Application Security Risks**
- URL: https://owasp.org/www-project-top-ten/
- The de-facto baseline checklist for web application security. Particularly relevant for injection flaws, broken authentication, and sensitive data exposure in the context of health data APIs. Enterprise security reviews will reference OWASP Top 10 compliance.

**NIST SP 800-53 Rev. 5 — Security and Privacy Controls**
- URL: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf
- Comprehensive security control catalogue used by US federal and regulated-industry buyers. Relevant when selling to government-adjacent employers or US health plan partners. Maps to HIPAA Security Rule controls.

**TLS 1.3 — Transport Layer Security**
- URL: https://datatracker.ietf.org/doc/html/rfc8446
- Current standard for encrypting data in transit. HIPAA requires TLS 1.2 as minimum; TLS 1.3 is best practice for 2026 deployments. Required for all API endpoints, member-facing web and mobile traffic, and HRIS data exchange.

---

### Clinical Assessment Instruments (Public Domain)

**PHQ-9 — Patient Health Questionnaire (Depression Screener)**
- URL: https://www.phqscreeners.com/
- Nine-item validated screening instrument for depression severity. In the public domain; developed by Pfizer and released for unrestricted use at no cost. Widely used as both intake screener and outcomes measurement tool in digital mental health platforms. Threshold scores map to care level recommendations (coaching vs. therapy vs. psychiatry).

**GAD-7 — Generalized Anxiety Disorder Scale**
- URL: https://www.phqscreeners.com/
- Seven-item validated screening instrument for anxiety severity. Public domain. Used alongside PHQ-9 for comprehensive intake assessment and clinical outcomes tracking. PHQ-9/GAD-7 improvement rates are the primary efficacy metric used in employer RFPs.

**WHO-5 — WHO Wellbeing Index**
- URL: https://www.psykiatri-regionh.dk/who-5/Pages/default.aspx
- Five-item validated wellbeing questionnaire developed by the World Health Organization. Public domain. Used as a general wellbeing screen and repeated-measures outcome metric in wellness (non-clinical) programmes. Less clinical specificity than PHQ-9/GAD-7 but appropriate for holistic wellness platforms.

---

### MCP Server Specifications

The Model Context Protocol (MCP) is relevant for AI-powered features within the platform, particularly a conversational AI wellbeing companion or an AI care routing agent.

**Model Context Protocol (MCP) — Anthropic**
- URL: https://modelcontextprotocol.io/introduction
- Open protocol enabling AI assistants to securely connect to data sources and tools. An MCP server wrapping the platform's wellness content library, care pathway logic, and clinical screener results would allow AI agents to provide personalised recommendations grounded in structured programme data without hallucination. Relevant for the Lyra AI-equivalent conversational companion and for AI-powered burnout reporting tools.

---

## Similar Products — Developer Documentation & APIs

### Personify Health

- **Description:** Unified platform combining wellbeing, care navigation, benefits administration, and rewards. Formed from the 2023 merger of Virgin Pulse and Personify Health.
- **API Documentation:** https://developers.personifyhealth.com/ (Swagger/OpenAPI interface; registration required)
- **SDKs/Libraries:** Not publicly documented; API access via direct REST calls
- **Developer Guide:** https://developers.personifyhealth.com/ — getting started and endpoint reference available via apiable.io portal
- **Standards:** REST/JSON, OpenAPI (Swagger), OAuth 2.0
- **Authentication:** OAuth 2.0 (bearer token)

---

### Wellhub (Gympass)

- **Description:** Global wellness marketplace giving employees access to 77,000+ gyms and 60+ wellness apps; employer-facing REST API for eligibility management and reporting.
- **API Documentation:** https://developer-hub.wellhub.com/docs/integrations/api/
- **SDKs/Libraries:** Not publicly documented
- **Developer Guide:** https://developer-hub.wellhub.com/docs/integrations/api/getting-started
- **Standards:** REST/JSON, OpenAPI
- **Authentication:** OAuth 2.0; SSO via SAML; SFTP for eligibility files

---

### Wellable

- **Description:** Holistic corporate wellness platform covering eight wellbeing dimensions with gamified challenges, rewards, and enterprise HRIS connectors.
- **API Documentation:** Not publicly accessible; available to enterprise clients via Wellable partner agreement
- **SDKs/Libraries:** Not documented publicly
- **Developer Guide:** Not publicly available
- **Standards:** SAML 2.0 and OIDC for SSO; SCORM for LMS content; REST for fitness platform connectors
- **Authentication:** SAML 2.0, OIDC, API key (partner access)

---

### Spring Health

- **Description:** AI-powered precision mental healthcare platform; EAP replacement and clinical care navigation for employers and health plans.
- **API Documentation:** Not publicly available; HRIS and benefits administration integrations via enterprise implementation
- **SDKs/Libraries:** Not documented
- **Developer Guide:** Not publicly available; integration handled by Spring Health implementation team
- **Standards:** REST/JSON; HRIS eligibility files via SFTP
- **Authentication:** OAuth 2.0 for HRIS connections; SSO (SAML, OIDC)

---

### Lyra Health

- **Description:** Clinical-grade mental health benefits platform with AI care routing and the Lyra Link cross-benefits data sharing layer.
- **API Documentation:** Not publicly available; no open developer API
- **SDKs/Libraries:** Not available
- **Developer Guide:** Integration via Lyra Link partnership programme only (enterprise agreement required)
- **Standards:** REST/JSON; proprietary data sharing protocol via Lyra Link
- **Authentication:** OAuth 2.0 for benefits administration platform integrations

---

### BambooHR (HRIS with Wellness Integrations)

- **Description:** Mid-market HRIS platform with a marketplace of wellness and benefits integrations; provides the eligibility data layer for employee wellbeing platforms including Wellhub.
- **API Documentation:** https://documentation.bamboohr.com/reference
- **SDKs/Libraries:** JavaScript, Python (community); official client libraries not maintained
- **Developer Guide:** https://documentation.bamboohr.com/
- **Standards:** REST/JSON, OpenAPI 2.0
- **Authentication:** API Key (Basic Auth over HTTPS)

---

### Workday (HRIS with Wellbeing Module)

- **Description:** Enterprise HRIS and HCM platform; provides the primary eligibility and employment data source for wellbeing platform integrations at large enterprises.
- **API Documentation:** https://community.workday.com/sites/default/files/file-hosting/restapi/index.html
- **SDKs/Libraries:** Workday Studio (proprietary integration tooling); Workday Extend for custom apps
- **Standards:** REST/JSON, SOAP/XML (legacy), OpenAPI, RAML
- **Authentication:** OAuth 2.0 (preferred); SAML 2.0 for SSO

---

### Fitbit Web API (Google)

- **Description:** REST API for accessing Fitbit activity, sleep, and biometric data; primary fitness tracker integration for wellness challenges and health monitoring features.
- **API Documentation:** https://dev.fitbit.com/build/reference/web-api/
- **SDKs/Libraries:** JavaScript, Python (community maintained)
- **Developer Guide:** https://dev.fitbit.com/
- **Standards:** REST/JSON, OAuth 2.0
- **Authentication:** OAuth 2.0 with PKCE

---

### Apple HealthKit

- **Description:** iOS framework for accessing health and fitness data stored in the Apple Health app; essential integration for employee wellness platforms targeting iPhone users.
- **API Documentation:** https://developer.apple.com/documentation/healthkit
- **SDKs/Libraries:** Swift/Objective-C native; React Native HealthKit community libraries
- **Developer Guide:** https://developer.apple.com/health-fitness/
- **Standards:** Apple proprietary; data export to FHIR R4 supported via Apple Health Records
- **Authentication:** iOS permission prompt (user-granted per data type); no OAuth required

---

## Notes

**Emerging standard to watch: HL7 Da Vinci Project**
The Da Vinci Project (https://www.hl7.org/about/davinci/) is producing a set of FHIR implementation guides for value-based care data exchange between payers, providers, and employers. As employee wellbeing platforms increasingly integrate with health plans (Spring Health / Alma model), Da Vinci guides for coverage and clinical data exchange become relevant.

**SCIM 2.0 adoption gap:**
While SCIM 2.0 is the correct standard for automated employee provisioning, few wellbeing platforms in the category have documented SCIM support. Most still rely on SFTP eligibility file exchange on a daily or weekly batch schedule. An AI-native platform offering real-time SCIM provisioning would have a meaningful integration advantage over existing vendors.

**PHQ-9 / GAD-7 digital administration:**
When deploying these instruments digitally, platforms should note that the instruments require validated translation for non-English languages. The PHQ website (phqscreeners.com) provides validated translations for 30+ languages. Any platform claiming clinical validity in a multilingual deployment must use these validated translations, not machine-translated equivalents.
