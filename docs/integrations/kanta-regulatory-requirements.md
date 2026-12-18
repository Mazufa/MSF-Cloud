# Kanta regulatory requirements and correspondence

Status: PROPOSED / BLOCKED — updated 2026-12-18.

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
| Sensotrend | Preferred candidate; response not confirmed | Await provider reply and confirm supported automatic historical and incremental export, permitted onward processing and pricing. |
| Atostek ERA | Current model unsuitable | Project owner's report of 2026-12-15: technical route possible but A1 certification/registration and commercial model make current proposal unsuitable. Revisit only if a compliant alternative and acceptable costs are confirmed. |

Two of three parties have responded based on owner-supplied correspondence; latest mailbox state has not been independently checked. Follow-up planned 2026-12-21; do not resend duplicate inquiries.

## Open questions / approval checklist

- [ ] Determine required legal entity/provider eligibility, including whether a private individual without a business ID can participate.
- [ ] Review THL Regulations 4/2024 and 5/2024 and relevant annexes; map applicable class, profiles, essential controls and required evidence to the exact deployment.
- [ ] Confirm division of certification, registration, joint testing and security assessment responsibilities for direct and intermediary models; ask whether a scoped assessment is possible (no exemption assumed).
- [ ] Confirm eligibility and access procedure for the free customer test service using synthetic data.
- [ ] Obtain documented data-category coverage, historical availability, machine-readable formats and source identifiers; verify automated retrieval of new, changed, corrected and deleted records where supported, authorization lifetime/revocation, permitted unattended access, reconciliation and any webhook support.
- [ ] Confirm onward transfer, EU cloud storage, legal/privacy responsibilities, retention, erasure, audit and whether/how external AI processing is permitted.
- [ ] Obtain itemized setup, assessment/certification, hosting and recurring provider costs. Integration target EUR 100–200/year is unverified; no spending without explicit approval.
- [ ] Select and record a written technically and legally approved route; validate with synthetic fixtures and complete applicable testing/security/registration before real data or production use.

## Decision

Compare direct connection, Sensotrend and Atostek/other approved intermediary models. No route has been approved for MSF Cloud production use. Comprehensive historical import and fully automated synchronization via an approved interface remain mandatory; manual PDF/XLSM imports are separate features, not substitutes. Existing independent diary/analytics development may proceed only with synthetic data or otherwise approved scope; no production Kanta adapter, live credentials or actual patient data before the gate is satisfied.
