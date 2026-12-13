# MSF Cloud 4.0 — Kanta integration proposal

Status: PROPOSED / BLOCKED pending provider and regulatory confirmation. 2026-12-13.

## Partner preference
1. Sensotrend — preferred candidate for personal health data export.
2. Atostek ERA — alternative integration partner; select instead if coverage, authorization and pricing are better.
3. Kanta/Kela — authoritative clarification of applicable requirements, not a commercial integration partner.

All three have received supplementary inquiries. Follow-up planned for 2026-12-21. No export capability, partnership, certification exemption or pricing has been confirmed.

## Proposed architecture
Kanta → authorized certified provider → approved automated FHIR R4 export → MSF Cloud on Oracle Cloud VPS → encrypted storage, AI analysis, PDF reports, Web and Android interfaces and notifications.

Prefer FHIR R4 REST API with webhooks if supported, scheduled reconciliation, FHIR Bundles and original CDA R2 documents where available. Use only provider-approved authentication and transfer methods; confirm consent, onward processing, hosting, AI processing and certification obligations before implementation. No direct unauthorized Kanta access.

## Mandatory acceptance criteria
- Comprehensive historical import and automated incremental synchronization of new and changed records, including corrections and deletions where supported.
- All available Kanta data categories: patient narratives, laboratory results (values, units, reference ranges, dates and identifiers), diagnoses, medications and prescriptions, referrals, care feedback, investigations, imaging reports, procedures, care plans, vaccinations, risks and allergies. Explicitly document any coverage gaps; do not assume prescription access or complete FHIR coverage.
- Machine-readable data, unattended operation within approved authorization limits, secure transport/storage, auditability and reliable reconciliation.
- Personal, non-commercial single-user deployment. Target integration budget EUR 100–200/year; avoiding separate certification is a preference only if legally permitted.

## Candidate technology stack (not locked)
Oracle Cloud VPS; Python/FastAPI; HL7 FHIR R4; CDA R2; HAPI FHIR; PostgreSQL; APScheduler; provider-supported webhooks; multi-model AI routing; React/TypeScript; Kotlin Android; Docker.

## Decision gate
Obtain written confirmation of coverage, historical and incremental export, authentication/consent lifecycle, lawful onward processing, certification scope and total costs. Compare providers before selecting a partner. No production integration development until the legal and technical route is confirmed. Never commit actual patient records or credentials to GitHub.
