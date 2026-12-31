# MSF Cloud — Kanta integration proposal

Status: PROPOSED / BLOCKED pending provider and regulatory confirmation. Updated 2026-12-31.

## Partner preference
1. Sensotrend — primary candidate for authorized personal health data export and potential pilot cooperation.
2. Direct Kanta connection — conditional alternative, subject to eligibility and applicable requirements.

Atostek ERA is excluded from active consideration and is not a fallback (owner decision, 2026-12-31). Historical assessments are retained only for traceability.

Kanta/Kela is the authoritative source of applicable requirements, not a commercial integration partner.

All three received supplementary inquiries. Kela's response supplied by the owner on 2026-12-18 confirms that personal non-commercial use and both direct and intermediary connection models are possible in principle, with essential requirements applying regardless of model. Customer test service and joint testing are free; development and security assessment costs remain open. Sensotrend's 2026-12-13 response confirms a planned initial one-time file export and a possible future API; no automated third-party interface is currently confirmed. Pilot cooperation is proposed, not agreed. The existing Atostek model is unsuitable per the owner-reported 2026-12-15 response. Kanta's 2026-12-31 clarification confirms historical retrieval and justified unattended synchronization in principle, business-ID requirements, and current lack of Prescription Centre retrieval. No production connection, partnership, certification exemption or pricing has been confirmed. See [regulatory checklist](../integrations/kanta-regulatory-requirements.md).

## Proposed architecture
Kanta → approved direct connection OR authorized intermediary → approved automated FHIR R4 export → MSF Cloud on Oracle Cloud VPS → encrypted storage, AI analysis, PDF reports, Web and Android interfaces and notifications.

Prefer FHIR R4 REST API with webhooks if supported, scheduled reconciliation, FHIR Bundles and original CDA R2 documents where available. Use only provider-approved authentication and transfer methods; confirm consent, onward processing, hosting, AI processing and certification obligations before implementation. No direct unauthorized Kanta access.

## Mandatory acceptance criteria
- Comprehensive historical import and automated incremental synchronization of new and changed records, including corrections and deletions where supported.
- All available Kanta data categories: patient narratives, laboratory results (values, units, reference ranges, dates and identifiers), diagnoses, medications and prescriptions, referrals, care feedback, investigations, imaging reports, procedures, care plans, vaccinations, risks and allergies. Explicitly document any coverage gaps; do not assume prescription access or complete FHIR coverage.
- Machine-readable data, unattended operation within approved authorization limits, secure transport/storage, auditability and reliable reconciliation.
- Personal, non-commercial single-user deployment. Target integration budget EUR 100–200/year; avoiding separate certification is a preference only if legally permitted.

## Candidate technology stack (not locked)
Oracle Cloud VPS; Python/FastAPI; HL7 FHIR R4; CDA R2; HAPI FHIR; PostgreSQL; APScheduler; provider-supported webhooks; multi-model AI routing; React/TypeScript; Kotlin Android; Docker.

## Decision gate
Obtain written confirmation of coverage, historical and incremental export, authentication/consent lifecycle, lawful onward processing, certification scope and total costs. Assess Sensotrend feasibility and the conditional direct route before making a final implementation decision. No production integration development until the legal and technical route is confirmed. Never commit actual patient records or credentials to GitHub.

Manual PDF and XLSM imports remain separate supporting features, not acceptance substitutes for approved automated Kanta synchronization. Review THL Regulations 4/2024 and 5/2024 and the relevant profiles before selecting a route.

## Medication and prescription coverage — mandatory release gate
Use an approved authoritative source for automatic prescription and medication retrieval, historical import and updates. Preserve provenance, timestamps, statuses, and distinctions between prescriptions, dispensed medicines and documented medication mentions where available. Do not infer a complete or current medication list from narrative notes alone. Mark missing, stale or partial coverage explicitly; avoid automated clinical decisions. Official user-export imports may support a limited interim implementation but do not satisfy the automatic full-release requirement. The Prescription Centre interface extension currently has no confirmed schedule. Develop adapters and reconciliation tests on synthetic data while awaiting approved technical specifications; no live data or production credentials until authorization and certifications are fulfilled.

## Related provider proposal
See [proposed Sensotrend interoperability interface](sensotrend-api-proposal.md) for the consumer-side contract and pilot discussion agenda. It is not a confirmed provider specification. Keep source selection and medication coverage gates independent of any potential pilot.
