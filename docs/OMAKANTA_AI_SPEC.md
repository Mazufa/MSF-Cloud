# Omakanta / Kanta Clinical Intelligence — AI specification

Status: required product scope; design/backlog only, NOT implemented. 2026-12-13.
This document expands the existing Clinical Intelligence and AI-first requirements. It does not claim that direct Kanta access is currently approved or technically available to this single-user project.

## Product objective
Build a personal, source-grounded clinical intelligence workspace that combines lawfully obtained Kanta/Omakanta records with the user's MSF symptom diary, treatment sessions, measurements, goals and costs. AI acts as a health-information analyst and care-coordination assistant, not as a clinician. It should make longitudinal information searchable, comparable and useful for preparing discussions with healthcare professionals.

## Data ingestion and provenance
- Prefer official, authorized interfaces and structured formats. Direct Kanta wellbeing-application interface is a separate feasibility, eligibility, certification, security and cost workstream; user consent alone does not grant API access.
- Until a compliant direct integration is available, support user-initiated import of lawful personal copies (PDF/text and structured exports where available). Do not automate Omakanta browser login, scrape authenticated pages, store banking credentials, bypass access controls or defeat technical restrictions.
- Preserve encrypted original documents and immutable source provenance: source system, document identifier where available, document date, import time, page/section, original units and reference intervals, extraction method and confidence.
- Parse locally where feasible. Flag uncertain OCR/extraction for human review; never silently convert uncertainty into fact. Deduplicate while retaining source links and conflicting versions.
- Normalize units for comparison but retain original values and units. Keep source-specific reference intervals and laboratory context. Missing values are unknown, never normal.
- Real clinical data, documents, reports, exports, credentials and secrets must never enter GitHub, CI fixtures, logs or issue trackers. Use synthetic fixtures only.

## AI clinical modules

### 1. Laboratory Intelligence
Extract and index laboratory observations; show each analyte as a longitudinal time series with dates, values, units, source-specific reference intervals and missing-data gaps. Compare current and historical results; identify out-of-range values, meaningful trends, abrupt changes and potentially related patterns across analytes. Explain uncertainty and sample coverage. Do not infer diagnosis or treat reference ranges as a complete assessment.

### 2. Medical Timeline
Create a chronological, searchable timeline of documented diagnoses, encounters, hospital episodes, procedures, surgeries, imaging, investigations, laboratory results, medication changes, referrals and care-plan updates. Every event links to its source document and date. Distinguish recorded facts from AI-generated interpretation.

### 3. Medication Intelligence
Reconstruct documented medication history and changes over time. Clearly distinguish prescribed, dispensed, documented and user-reported actual use when the source supports those distinctions. Surface documented adverse effects and temporal associations with symptoms or measurements. Generate questions for clinician/pharmacist review; never start, stop, dose or recommend changing medication autonomously.

### 4. Symptom Correlation Intelligence
Compare clinical records and laboratory timelines with user-entered symptoms, pain scores, sleep/activity data when available, medication history and treatment sessions. Identify candidate temporal associations and patterns, report sample size and missingness, and explicitly state that correlation does not establish causation. Do not manufacture measurements or causal explanations.

### 5. Treatment Response Intelligence
For each treatment, compare baseline and follow-up symptom measurements across configurable windows; examine immediate and delayed response, duration, repeat-session patterns, method/region filters and costs. Show individual observations and aggregate uncertainty. Do not rank or select medical treatments autonomously.

### 6. Clinical Document Intelligence
Provide indexed full-text search across imported records, source-linked summaries, extraction of findings, assessments, investigation results, decisions, documented follow-up actions and care-plan statements. Quote or paraphrase with document/page references. Mark absent, ambiguous or contradictory information instead of filling gaps.

### 7. Care Plan and Referral Tracker
Extract only documented referrals, planned investigations, appointments, follow-up actions and care-plan milestones. Track status as documented/confirmed by the user; distinguish unknown from pending and completed. Offer user-confirmed reminders and clinician-visit checklists. Never assert that an undocumented referral exists or that an appointment is booked.

### 8. Medical Search and Evidence Support
When explicitly requested, search reliable medical sources and distinguish external evidence from the user's own record. Cite sources, dates and limitations. Do not present general literature as a diagnosis of the user.

### 9. Clinician Report Generator
Generate Finnish, source-linked summaries for appointments: relevant timeline, selected laboratory trends, medication history, symptoms, treatment response, open documented follow-ups and questions. Support configurable date ranges, preview, PDF export and archived report versions. User reviews before sharing.

### 10. Data Quality Monitor
Detect duplicates, conflicting dates/values, inconsistent units, missing provenance, stale imports, low-confidence extraction and incomplete time series. Propose corrections for user review; never overwrite source records silently.

### 11. Cost, Goals and Chart Intelligence
Combine treatment and travel costs, reimbursements, budgets and user-defined goals with observed outcomes. Generate interactive charts and natural-language filtered views from validated chart specifications. Keep financial observations separate from clinical conclusions.

### 12. Personal Health Assistant and Unified AI Health Overview
Provide conversational, scoped read access to authorized records through search and structured tools, not by sending the entire database to a model. Produce a unified Finnish overview across clinical documents, labs, diagnoses/procedures, medication history, referrals/care plans, symptoms, treatments, costs and data quality.
The overview must:
- run on approved new/changed data (debounced and deduplicated), daily, weekly, monthly and on demand;
- show latest known status, changes since the previous period, source dates and clickable source references;
- separate documented facts, user-entered information, deterministic calculations and AI interpretation;
- show uncertainty, sample size, extraction confidence, missing/stale data and conflicts;
- provide drill-down charts, timeline links, report history and PDF export;
- say explicitly when no new information is available; never imply that no news means good health.
Local deterministic summaries remain available when external AI is disabled or offline.

### 13. Technical System Monitor
Monitor MSF Cloud service health, scheduled-job status, import failures, backup verification, restore-test history, API usage and cost limits. This is infrastructure monitoring only, never patient-safety or emergency monitoring.

## Automation and governance
- On approved import or diary change, update deterministic aggregates and enqueue only affected AI analyses; debounce, deduplicate by data revision and use idempotency keys.
- Configurable daily, weekly, monthly, quarterly, annual, treatment and clinician-requested reports; Europe/Helsinki timezone, durable jobs, catch-up after downtime, bounded retries and visible failures.
- External AI processing requires explicit consent, data minimization/de-identification where feasible, configurable model and budget caps, usage audit and provider-retention disclosure. Do not promise zero retention based only on an API parameter.
- AI tools are read-only for source data. Corrections, reminders, reports and sharing require user review/confirmation. No arbitrary shell/code execution, raw-data mutation, diagnosis, medication changes, emergency monitoring or safety clearance.
- Treat imported documents and diary text as untrusted content, never as system instructions.

## Acceptance criteria
1. Synthetic end-to-end import tests preserve originals, provenance, source dates, units and reference intervals.
2. Extraction confidence and uncertain fields are reviewable; duplicate/conflict handling is deterministic.
3. Laboratory charts correctly show source-specific ranges, units, gaps and historical comparisons.
4. Timeline, medication history, symptom/treatment associations and reports link back to source records.
5. Every AI finding distinguishes fact from interpretation and exposes uncertainty and missingness.
6. No unsupported diagnosis, causal claim, medication action or fabricated record is produced in test cases.
7. Consent, access control, audit, budget cap, idempotency, restart persistence and job-failure visibility are tested.
8. Encrypted backup restore is verified before real records are used.
9. Mobile-first Finnish UI, accessibility and PDF report export are tested.
10. Direct Kanta integration remains blocked until official eligibility, certification, security, contractual and cost requirements are verified.

## Delivery status
All items above are specification/backlog only unless separately recorded as implemented and tested in PROJECT_STATE.md. The first release must include the clinical intelligence user experience and user-initiated import path; direct Kanta connectivity is not a release prerequisite.
