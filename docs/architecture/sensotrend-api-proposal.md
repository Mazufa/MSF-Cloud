# MSF Cloud — proposed interoperability interface

Status: draft for discussion, 2026-12-31. This is a proposed consumer-side contract, not an available or accepted Sensotrend API specification, partnership, approval or delivery commitment.

## Goals and boundaries

- Single-user, read-only, authorized access to the user's own data through a provider-approved interface. No scraping, unauthorized endpoints, access to other patients' records or production credentials in development.
- Support a one-time historical import and automated, authorized background synchronization, subject to provider capabilities, terms and applicable requirements.
- Prefer HL7 FHIR R4 JSON and published Finnish profiles when available; confirm version, profiles, resource coverage, export format and conformance with the provider. Preserve original source identifiers and provenance.
- Medication and prescriptions are mandatory for the full release; production availability of an approved authoritative source is a separate unresolved dependency. Do not equate notes, inferred medicines or a manual file with complete automatic prescription coverage.

## Proposed contract for discussion

| Area | Preferred capability |
| --- | --- |
| Discoverability | Versioned schema, documented data categories, supported operations and capability statement where applicable. |
| Historical import | Authorized snapshot or paginated FHIR Bundle export; explicit coverage dates, limitations and stable identifiers. |
| Incremental sync | Provider-supported cursor or change timestamp, pagination, retry limits, correction/deletion semantics, replay and periodic reconciliation. Optional notifications trigger a permitted fetch rather than carry sensitive content. |
| Data | Request coverage of observations and laboratory results, conditions, encounters, documents, procedures and other approved categories. MedicationRequest and MedicationDispense only where an authorized, authoritative source exposes them. Confirm profiles and actual availability. |
| Authorization | Provider-supported OAuth/OIDC or equivalent sanctioned flow, least privilege, user-visible authorization and revocation, secure token handling; background use only where explicitly permitted. |
| Integrity | Idempotent imports; source and resource version, timestamps, status, explicit incomplete/stale/unsupported flags; no inferred clinical facts or automated treatment instructions. |
| Operations | Documented rate limits, retries, outage handling, support/escalation, version compatibility and cost structure. |

## Development and privacy gates

1. Confirm export schema, approved use, contractual responsibilities, identity/authorization, test environment, pricing, certification and business registration requirements.
2. Implement consumer adapter against synthetic test fixtures only; test parsing, validation, deduplication, corrections, missing coverage, reconciliation, revocation and failures.
3. Discuss a limited pilot and documented acceptance criteria; no real records, external AI processing or production connectivity until the relevant permissions, security and compliance requirements are established.
4. Any approved real-data processing must have encrypted transport/storage, minimal retention, access controls, protected audit logs (no clinical payloads), documented deletion/export and a reviewed cloud/AI-processing policy. No real clinical data, secrets or private correspondence in public GitHub.
5. Keep medication functionality disabled or explicitly incomplete until authoritative permitted access is verified. Full release remains blocked until all mandatory gates are met.

## Discussion agenda

- Is the preferred interface and historical export format feasible? Can a synthetic test dataset and documentation be shared?
- What are the available categories, known omissions, scope of incremental changes, expected development milestones and service limits?
- What would a single-user pilot require, and who is responsible for certification, agreements, incident handling, authorization and data protection?
- What are the one-time and recurring costs, support model and conditions for cloud-based and AI-assisted processing?
- How can the project contribute requirements for future lawful prescription/medication access through the national standards community?

## Standards participation

Explore the open HL7 Finland Personal Health SIG forum for interoperability and future data coverage requirements. Participation or a provider discussion does not confer access rights, certification or production approval.

See also [Kanta proposal](kanta-fhir-integration-proposal.md) and [regulatory checklist](../integrations/kanta-regulatory-requirements.md).
