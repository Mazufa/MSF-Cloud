# Autonomous Operations, Reports and Notifications

Status: mandatory initial-release requirement; design/backlog only, not implemented.
Date: 2026-12-13.

## Product requirement

MSF Cloud must be a continuously running background service on the dedicated Oracle Cloud Infrastructure Free Tier VPS, subject to account eligibility, available free capacity and current Oracle terms. The user must not need to keep a browser tab, desktop or Android app open to trigger scheduled processing.

The desktop and Android experiences are browser-based interfaces to the same deployed system:
- Desktop browser: full responsive web interface.
- Android browser/installable PWA: responsive touch interface and supported notifications.
- One backend, one authoritative PostgreSQL database, shared authentication and consistent state. Do not build separate desktop and Android applications.

## 24/7 backend operation

- Run API, durable scheduler, background worker, database and reverse proxy as managed Docker Compose services.
- Services restart after host/process restart and recover pending jobs from persistent storage.
- Use PostgreSQL-backed durable job records/queue or an equivalent persistent queue; do not rely solely on in-memory timers.
- Use idempotency keys, job leases/locking, bounded retries with exponential backoff, dead-letter/failure state and visible retry controls.
- Catch up missed scheduled jobs after downtime without duplicate reports or duplicate notifications.
- Scheduler timezone is Europe/Helsinki; persist timestamps in UTC and display local time.
- Provide health checks, service logs with sensitive-data redaction, worker/scheduler status, last-success timestamps and alerting for infrastructure failures.
- A VPS outage or free-tier reclamation must not destroy the only copy of user data; maintain encrypted offsite backups and tested restore procedures.

## Automatic data-change processing

When an approved import, new observation, edited diary entry or treatment session is saved:
1. Validate and persist the source data with provenance.
2. Recalculate affected deterministic aggregates and charts.
3. Enqueue only analyses affected by the changed data revision.
4. Debounce and deduplicate jobs for the same revision.
5. Run scoped AI analysis when consent, model availability and budget permit.
6. Validate structured output, attach source references and uncertainty, then store a versioned finding.
7. Generate or update relevant reports and the unified AI Health Overview.
8. Notify the user according to notification preferences.

Manual user action must not be required for these background steps after the user has enabled the relevant automation and consent.

## Scheduled analysis and PDF generation

User-configurable defaults:
- Daily AI Health Overview and concise activity digest.
- Weekly health and symptom/treatment trend report.
- Monthly comprehensive health report.
- Quarterly and annual comparison reports.
- New-laboratory-result analysis when imported.
- New clinical-document analysis when imported.
- Treatment-session response summary after a session and configurable follow-up window.
- User-requested or clinician-visit reports on demand.

Every report is generated as an archived PDF plus structured report data, with creation time, data revision/cut-off, report type, model/version where AI was used, source citations, calculations, uncertainty, missing/stale data and prior-period comparisons. Re-running a report creates a new version; it does not silently overwrite an issued report.

If no new data is available, the report must state that clearly. It must not infer that unchanged data means the user is healthy or safe. Deterministic reports remain available if the AI API is unavailable or budget is exhausted.

## Notifications

- Support Android PWA Web Push where supported and permission granted, plus browser notifications for active sessions.
- Provide configurable email as an optional fallback only after a provider is configured and user approves it.
- Notify on completed reports, newly imported data, configured meaningful data changes, failed imports/jobs, backup/restore failures, budget threshold and service outage.
- Notification payloads should be privacy-preserving by default: no diagnosis, laboratory value or detailed health content on a lock screen. Link to authenticated report details.
- User controls categories, quiet hours, frequency, digest mode and thresholds. Avoid duplicate/noisy alerts.
- Browser push requires installation/permission and a supported browser/service worker; do not promise delivery when the device/browser blocks notifications or is offline. Queue notifications and deliver when possible.
- Notifications are informational, not emergency alerts or continuous patient monitoring. No safety clearance.

## User controls

Provide settings for:
- Enable/disable background AI analysis independently from deterministic automation.
- Explicit consent for external AI processing and clear explanation of data sent.
- Daily/weekly/monthly report schedule and timezone.
- Notification channels, categories, quiet hours and digest frequency.
- AI model selection (admin/configuration), cost ceiling and warning thresholds.
- Pause/resume queue and inspect job/report history.
- Retry failed jobs and inspect understandable failure reasons.
- Download/archive/delete report versions under the configured retention policy.

## AI model strategy — OpenAI API

Use a configurable model ID; never hardcode a deprecated alias. Initial default for cost-sensitive, high-volume background work: `gpt-6-luna` (GPT-6 Luna), subject to API account availability and validation tests.

Current official model guidance (checked 2026-12-13):
- GPT-6 Luna is OpenAI's efficient model for focused, high-volume tasks.
- Published standard text token rates: USD $0.10 / 1M input tokens and $0.50 / 1M output tokens.
- GPT-5 nano is deprecated; OpenAI's deprecation page lists GPT-6 Luna as its replacement. Do not start a new integration on GPT-5 nano.
- Do not confuse GPT-6 Luna with the legacy GPT-4.1 nano model.

Use GPT-6 Luna for routine extraction, classification, concise summaries, report drafting and low-cost background analysis after structured source data has been prepared. Use deterministic code—not an LLM—for arithmetic, unit conversions, reference-range comparisons, trend calculations, cost totals and date-window logic.

For complex, ambiguous or high-impact clinical synthesis, optionally route a narrowly scoped task to a more capable configurable model (for example GPT-6.1 Terra or GPT-6.2 Sol) only when needed, within budget and after validating model availability. The system must label model-generated interpretation, cite source records, expose uncertainty and never diagnose or change medication. Model output is decision support for the user and clinician, not medical authority.

Before production:
- Verify model IDs and access in the user's API account.
- Run a synthetic, clinician-reviewed evaluation set for extraction accuracy, hallucination rate, source attribution, Finnish-language quality and consistency.
- Compare Luna with a stronger model on representative synthetic cases.
- Set hard monthly/daily spend limits, per-job token ceilings, caching where appropriate, retry limits and a circuit breaker.
- Record model ID, prompt/template version, token usage, estimated cost and output validation result for each AI job.
- Do not send real health data until consent, provider data-processing terms, retention configuration and privacy/security review are complete.

## Acceptance criteria

1. Background services continue when all user browsers are closed.
2. Scheduled jobs survive reboot and VPS restart, recover missed schedules and do not duplicate outputs.
3. New approved data triggers only affected analyses automatically.
4. Daily, weekly and monthly PDF reports are generated and archived without manual initiation.
5. User receives configurable, privacy-preserving notifications when reports complete and for configured operational/data events.
6. Jobs, failures, retries, model usage and costs are visible in the UI.
7. AI API outage or budget exhaustion does not stop deterministic analytics, local reports or data capture.
8. Desktop and Android PWA use the same backend and data; notification limitations are clearly shown.
9. Synthetic integration tests cover scheduling, idempotency, catch-up, queue recovery, PDF generation, notification permission denial, offline device and API failure.
10. No real health data or secrets are committed to GitHub or CI.

## Related documents

- docs/AI_AUTOMATION.md
- docs/AI_CAPABILITIES.md
- docs/CLINICAL_INTELLIGENCE.md
- docs/OMAKANTA_AI_SPEC.md
- docs/ARCHITECTURE.md
- docs/SECURITY.md
- ROADMAP.md
