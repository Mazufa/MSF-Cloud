# Kanta Certification Independence Strategy

Status: feasibility and partnership strategy; investigation only, NOT an approved integration or implemented capability.
Date: 2026-12-13
Scope: MSF Cloud single-user personal health information system.

## 1. Objective

Find a lawful, technically supportable and economically realistic way for MSF Cloud to receive the user's own Kanta/Omakanta information automatically, without unnecessarily making the MSF Cloud project itself the Kanta-connected wellbeing application provider.

The objective is not to bypass Kanta security, authorization, certification, joint testing, contractual terms or data-protection requirements. "Certification independence" means investigating whether an already-authorized/appropriately certified provider can lawfully perform the Kanta-facing role while MSF Cloud performs downstream storage, display and analysis under a valid data flow, contract and legal basis.

Automatic synchronization remains the target. Manual PDF upload is a fallback/initial import path, not the desired final integration.

## 2. Non-negotiable legal and security boundaries

- No automated scraping of authenticated Omakanta pages, browser automation against protected pages, credential sharing, storing bank credentials, bypassing access controls, reverse engineering private interfaces, or defeating technical restrictions.
- Do not assume that the user's consent or GDPR access right alone grants API access, permits onward disclosure, or removes Kanta certification requirements.
- Do not receive data from a provider unless that provider confirms in writing that the proposed data transfer, recipient, purpose, technical method, retention and onward processing are permitted.
- Establish roles and responsibilities (controller/processor or other applicable roles), lawful basis, purpose limitation, data minimization, user authorization/consent where required, security controls, retention/deletion, incident handling and auditability before production data transfer.
- Assess whether a DPIA, contractual agreements, Kanta-specific agreements, security assessment, certification or joint testing is required. Obtain qualified legal/privacy and Kanta guidance where needed.
- Never put real health records, exports, credentials, API tokens, reports or database dumps in GitHub, CI, issue trackers or public logs. Use synthetic fixtures only.
- External AI processing is a separate processing operation: require explicit user choice, minimize data, document provider terms/retention, apply budget controls and audit access. No autonomous diagnosis or medication changes.

## 3. Preferred routes to investigate

### Route A — Authorized provider as Kanta-facing integration partner

Sensotrend is the primary candidate. Atostek is excluded from active consideration and is not a fallback under the owner decision of 2026-12-31.

Ask a provider that already operates an approved Kanta wellbeing application integration whether it can lawfully expose the user's authorized data to MSF Cloud through a documented API, webhook, export endpoint or other supported mechanism.

Questions:
1. Does the provider permit onward transfer to a separate personal application/server controlled by the same individual?
2. Which data categories are available (documents, encounters, diagnoses, laboratory results, medications, referrals, care plans, imaging metadata, etc.)?
3. Is transfer automatic, incremental and recurring, or only user-triggered?
4. What authentication, user authorization and revocation model applies?
5. Is the interface documented and supported for third-party integration?
6. What contractual, privacy, security, certification and audit obligations would apply to MSF Cloud?
7. Are there per-user, setup, subscription, API or support fees?
8. Can data be delivered in standard formats such as FHIR or another documented structured format, with source identifiers and provenance?
9. Can the provider confirm the proposed architecture in writing?

A provider's own Kanta certification does not automatically authorize every onward transfer. Written confirmation is required.

### Route B — Partnership / co-branded or companion application model

Investigate whether MSF Cloud can operate as a companion analytics interface or contracted technical component of an authorized provider's service, with the provider retaining the Kanta-facing integration and required governance.

Clarify:
- Which organization is the application provider and which party is responsible for Kanta compliance?
- Is MSF Cloud a processor, subcontractor, separate controller or another role?
- Does the arrangement require Kanta approval, new certification, joint testing, security assessment or contract changes?
- Can the user access their own data through the companion interface and authorize analysis?
- Can the partner's service transfer data to a private Oracle-hosted instance?
- Who handles user support, access revocation, audit logs, incidents and deletion?

This route is viable only if the provider and relevant authorities accept the exact arrangement.

### Route C — Outsourced Kanta-facing implementation / certification support

Ask qualified vendors whether they can supply a compliant Kanta-connected component or operate the certified application service on behalf of the project, while MSF Cloud supplies downstream user interface and analytics.

Request a scoped proposal covering:
- Eligibility and certification path.
- Security assessment and joint testing.
- Architecture and responsibility split.
- Minimum recurring and setup costs.
- Maintenance, version upgrades and support.
- Data portability and exit plan.
- Whether a single-user deployment is commercially supported.

Do not assume certification can simply be "rented" or transferred. The legal entity, product, service, deployment and subcontracting model must be accepted under the applicable requirements.

### Route D — Lawful personal data access and export

Ask Kanta and the relevant provider what official personal data access, download, export or portability processes are available, and whether any supported recurring or machine-readable delivery exists.

Distinguish:
- One-time access/download or a data-subject access request.
- A structured export made available by an authorized service.
- A recurring automated API feed.

A data-subject access right does not itself create an automated API or authorize scraping. This route may support an interim import workflow, but it meets the final automation goal only if an official recurring delivery mechanism is confirmed.

## 4. Decision tree after provider replies

- Positive response with supported API and written permission: evaluate Route A first; verify data coverage, consent, security, costs and contract.
- Partially positive response: identify exactly which data types, delivery cadence or technical permissions are missing; negotiate a limited pilot or companion model.
- If Sensotrend cannot support the required model: request Kanta's written clarification on lawful alternatives, including conditional direct integration, and reassess Routes B–D without Atostek.
- No affordable compliant route: continue MSF Cloud development using user-initiated lawful imports and provider-neutral adapters; keep the automatic Kanta integration as an open feasibility workstream. Do not replace it with scraping or credential automation.

## 5. Questions for Kanta / Kela

1. Can a private individual build a single-user personal health application using the wellbeing application interface, and what exact eligibility and certification requirements apply?
2. Can an authorized provider deliver data to a separate personal application/server, and under what approval, contractual and consent conditions?
3. Is a companion-app, subcontractor, technical-service-provider or outsourced integration model supported?
4. Which data categories and FHIR resources are currently available, and what are the limitations?
5. What are the required security assessment, joint testing, documentation, audit and ongoing maintenance obligations?
6. Are there official recurring export or personal data delivery mechanisms that do not require the recipient to become a Kanta wellbeing application provider?
7. Which guidance documents and contact points should a single-user project use before investing in development?

## 6. Questions for Sensotrend

1. Can your service provide an authorized, recurring data feed to the user's own MSF Cloud instance?
2. Is an API, webhook, FHIR endpoint, structured export or other supported interface available?
3. Which clinical data categories are included and which are excluded?
4. Does the user explicitly authorize this transfer, and how is consent/revocation handled?
5. Do your terms permit onward transfer to the user's private server and AI-assisted analysis?
6. What technical, contractual, privacy and security conditions apply?
7. Are there setup, subscription, per-user, API or support costs?
8. Can you support a single-user pilot and provide architecture guidance?
9. If direct transfer is not possible, can you offer a companion-app, partnership or subcontracting model?

## 7. MSF Cloud architecture implications

Keep the existing provider-neutral architecture:
- Oracle Cloud Infrastructure Free Tier is the preferred hosting target, subject to current account eligibility, quota and availability verification.
- React + TypeScript responsive web UI / installable PWA for desktop and Android.
- FastAPI backend, PostgreSQL, Docker Compose and background worker/scheduler.
- A provider adapter boundary separates source-specific ingestion from the canonical MSF Cloud data model.
- Prefer documented standards and structured formats; retain original values, units, reference intervals, timestamps, source identifiers and provenance.
- Encrypt data in transit and at rest; use least privilege, MFA, restricted network access, server-side secrets and encrypted offsite backups.
- AI reads authorized records through scoped search and structured tools; never send the whole database by default.
- Keep manual, user-initiated import available as an interim path. It must not be represented as the completed automatic integration.

## 8. Budget and procurement constraints

Target operating budget remains approximately EUR 100–200 per year for the whole project, with Oracle Free Tier preferred. This is a target, not a confirmed achievable price for Kanta integration.

Before accepting any provider route, calculate:
- VPS and storage costs.
- Provider subscription/API fees.
- Certification, security assessment and testing costs.
- Maintenance and support fees.
- Backup and data-egress costs.
- AI usage costs.

If a compliant integration exceeds the target, present the exact recurring and one-time costs before commitment. Do not create paid accounts, sign contracts or incur charges without the user's explicit approval.

## 9. Deliverables and acceptance criteria

This workstream is complete only when:
1. Written responses from Kanta/Kela and the contacted providers are archived or summarized without storing unnecessary sensitive data.
2. At least one legally reviewed, technically documented data-flow option is identified, or the absence of a viable automatic route is clearly established.
3. Data categories, frequency, authorization, revocation, provenance and error handling are documented.
4. Controller/processor roles, contracts, lawful basis, privacy notices, security assessment and certification responsibilities are assigned.
5. Full cost and exit/portability plan are known.
6. A synthetic-data proof of concept validates the provider adapter before any real health data is connected.
7. Production use is blocked until legal, contractual, security and technical gates are satisfied.

## 10. Current status and next actions

- Kanta/Kela, Sensotrend and Atostek inquiries have been sent by the user on 2026-12-13, as confirmed in the current project conversation. Do not resend duplicate inquiries.
- Historical inquiries are retained for traceability; focus further partner discussions on Sensotrend and do not reopen Atostek inquiries.
- Map current Kanta and Sensotrend answers against Routes A–D and the question lists above.
- Do not claim any provider has agreed until a written response confirms it.
- Continue independent MSF Cloud development on the existing roadmap while the integration feasibility workstream is pending.

Related documents:
- docs/CLINICAL_INTELLIGENCE.md
- docs/OMAKANTA_AI_SPEC.md
- docs/AI_CAPABILITIES.md
- docs/SECURITY.md
- ROADMAP.md

## 11. Update — 2026-12-18
Kela's written response supplied by the project owner confirms that an application can be personal/non-commercial and that direct or intermediary connection is possible in principle. Applicable essential requirements remain regardless of the model, so no separate-certification exemption is assumed. The free customer test service and joint testing do not remove development or assessment costs. Add a direct connection to the options being compared; keep Sensotrend preferred and retain the earlier Atostek assessment as historical context. Follow the open approval checklist in [Kanta regulatory requirements](integrations/kanta-regulatory-requirements.md). Automatic historical and incremental synchronization is mandatory for full MSF Cloud; manual imports are not a substitute. No production integration approval yet.

## 12. Partner decision — 2026-12-31
Sensotrend is the primary integration partner candidate; Atostek is removed from all active and fallback planning. Discuss pilot feasibility, requirements and costs with Sensotrend. Direct Kanta connection remains conditional; no partnership, certification exemption or production access is assumed.
