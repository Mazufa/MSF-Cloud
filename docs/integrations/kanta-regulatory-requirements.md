# Kanta regulatory requirements and correspondence

Status: PROPOSED / BLOCKED — updated 2026-12-31.

## Evidence: Kela / Kanta services response

Source: written response from Kela's Kanta organizational customer support, supplied by the project owner in the project conversation on 2026-12-18. This is a summary, not an independent legal opinion, certification decision or production authorization. No personal health data or contact-person identifiers are reproduced.

Confirmed by the response:
- A health and wellbeing application may be developed exclusively for personal, non-commercial use; commercial purpose is not required. Applicable requirements still apply.
- Connection to Kanta is possible directly or through another system/application (including an ERA-type intermediary model in principle).
- The developed application must meet applicable essential requirements regardless of connection model. Partner certification does not automatically exempt MSF Cloud.
- Kanta's customer test service and participation in joint testing are free of charge. The developer bears required system development costs, e.g. test environment and information-security assessment.
- For intermediary-specific details and costs, contact the provider.

References supplied by Kela (full requirements and current applicability remain to be reviewed):
- [THL regulations and certification](https://thl.fi/ohjeita-ammattilaisille/maaraykset-ja-sertifiointi): Regulation 4/2024 on classification and certification, particularly Annex 1; Regulation 5/2024 on essential requirements, particularly profile Annex 3h for citizen digital services and wellbeing applications.
- [Kanta application connection process](https://www.kanta.fi/jarjestelmakehittajat/sovelluksen-liittaminen-hyvinvointisovellusten-rajapintaan).

## Partner follow-up

| Party | Status | Evidence / next action |
| --- | --- | --- |
| Kela / Kanta | Constructive response received | Personal use and both connection models possible in principle; scope, eligibility, authorization and assessment questions remain open. |
| Sensotrend | Preferred pilot candidate; automated API not available as of provider reply | Owner-provided response dated 2026-12-13: limited initial file-export service planned for restricted testing; third-party API is a future concept requiring identity and certification clarification. Pilot proposal drafted; no partnership, schedule or price agreed. |
| Atostek ERA | Current model unsuitable | Project owner's report of 2026-12-15: technical route possible but A1 certification/registration and commercial model make current proposal unsuitable. Revisit only if a compliant alternative and acceptable costs are confirmed. |

All three parties have responded based on owner-supplied correspondence; latest mailbox state has not been independently checked. Targeted follow-up drafts prepared on 2026-12-31; sending and any further approvals are not confirmed.

## Open questions / approval checklist

- [ ] Determine required legal entity/provider eligibility: business ID required for the direct connection process; clarify whether active registration is required and whether a compliant intermediary changes the requirements.
- [ ] Review THL Regulations 4/2024 and 5/2024 and relevant annexes; map applicable class, profiles, essential controls and required evidence to the exact deployment.
- [ ] Confirm division of certification, registration, joint testing and security assessment responsibilities for direct and intermediary models; ask whether a scoped assessment is possible (no exemption assumed).
- [ ] Confirm eligibility and access procedure for the free customer test service using synthetic data.
- [ ] Obtain documented data-category coverage, historical availability, machine-readable formats and source identifiers; verify automated retrieval of new, changed, corrected and deleted records where supported, authorization lifetime/revocation, permitted unattended access, reconciliation and any webhook support.
- [ ] Confirm onward transfer, EU cloud storage, legal/privacy responsibilities, retention, erasure, audit and whether/how external AI processing is permitted.
- [ ] Obtain itemized setup, assessment/certification, hosting and recurring provider costs. Integration target EUR 100–200/year is unverified; no spending without explicit approval.
- [ ] Select and record a written technically and legally approved route; validate with synthetic fixtures and complete applicable testing/security/registration before real data or production use.

## Decision

Compare direct connection, Sensotrend and Atostek/other approved intermediary models. No route has been approved for MSF Cloud production use. Comprehensive historical import and fully automated synchronization via an approved interface remain mandatory; manual PDF/XLSM imports are separate features, not substitutes. Existing independent diary/analytics development may proceed only with synthetic data or otherwise approved scope; no production Kanta adapter, live credentials or actual patient data before the gate is satisfied.

## Second Kanta clarification — 2026-12-31
Summary of owner-supplied written response; no confidential correspondence, case identifiers, personal data or contact details reproduced. This is not a legal opinion or production approval.
- Business ID is needed for necessary connection steps, including DVV server certificates and THL code service submissions. Active registration status and appropriate entity form remain to be confirmed.
- Historical records can in principle be retrieved; actual coverage depends on the application's authorized purpose and data categories. Prescription Centre medication data cannot currently be retrieved via this interface.
- Repeated user authorization is not required for every retrieval while valid consent/authorization remains in effect. Justified unattended synchronization outside an active session is possible if disclosed and consistent with approved purpose and technical requirements.
- Local copies, onward transfer and processing including AI may be possible under applicable conditions and GDPR-compliant consent; review functional requirements and THL Regulation 5/2024 Annex 1, including third-party privacy/resilience requirements for cloud services. Consent alone is not blanket approval.
- Kanta cannot provide audit cost estimates; contact authorized security assessment bodies. For certification detail consult THL.

Public references: [Kanta wellbeing application interface and planned extensions](https://www.kanta.fi/jarjestelmakehittajat/hyvinvointisovellusten-rajapinta), [technical specifications](https://www.kanta.fi/jarjestelmakehittajat/hyvinvointisovellusten-rajapinnan-maarittelyt), [technical connection models](https://www.kanta.fi/jarjestelmakehittajat/tekniset-liittymismallit), [information security requirements](https://www.kanta.fi/jarjestelmakehittajat/tieto-ja-sanomaliikenteen-tietoturvavaatimukset).

Full release is blocked until approved automatic medication/prescription retrieval and the other mandatory integration acceptance criteria are satisfied. Pilot participation or a limited interim export is not production authorization. No new business registration, costs, or production activity approved by this documentation update.

## Standards and pilot follow-up — 2026-12-31
Explore [HL7 Finland Personal Health SIG](https://www.hl7.fi/sig-toiminta/personal-health-sig/) to communicate authorized medication-data coverage and interoperability requirements. Discuss provider pilot eligibility and responsibilities using the [proposed interface](../architecture/sensotrend-api-proposal.md). Standards participation or a proposed pilot is not authorization, certification or a commitment to provide Prescription Centre access.
