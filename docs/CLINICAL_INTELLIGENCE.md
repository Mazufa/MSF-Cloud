# Clinical Intelligence — proposed extension
2026-12-13. Design only; not implemented.

Phase 1: user-initiated import of lawful copies of personal clinical records (PDF/text and structured exports where available). Parse locally where feasible; preserve original encrypted source, date, provenance, units, reference intervals, document/page references, extraction confidence; review uncertain fields, deduplicate and reconcile. No credentials, real records or reports in GitHub or CI. Use synthetic fixtures. Separate consent for external AI processing; minimize payloads and retain audit trail.

Clinical modules: laboratory time series with source-specific reference intervals, medical timeline, diagnosis/procedure history, medication history (manual/imported, distinguish prescription from actual use), care plans and documented referrals, document search, source-linked AI summaries, clinician visit preparation, symptom/treatment/lab associations with uncertainty. No diagnosis, autonomous treatment changes, emergency monitoring or safety clearance. Missing data not normal results. Do not infer causation.

Phase 2 feasibility: official Kanta wellbeing application interface, introduced 2024-12-01; certification and security assessment required. User authorization alone insufficient. Verify eligibility, costs, specifications, approval and separate consent for downstream processing before implementation. Prescription Centre integration listed as future development by Kanta. No automated login scraping, storage of bank credentials or bypass of access controls. Provider-neutral import adapter design. Official source: https://www.kanta.fi/jarjestelmakehittajat/hyvinvointisovellusten-rajapinta ; https://www.kanta.fi/tutkimustulokset .

Acceptance: source-linked extraction verified, unit and reference range handling, duplicate tests, access controls, consent, encrypted backups and restore test before real records. Direct Kanta connection not a dependency for initial release.
