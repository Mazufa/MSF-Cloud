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

## AI model strategy — autonomous model routing (OpenAI API)

The AI system must select, escalate, and switch models automatically per task. The user must not have to choose a model manually for routine operation. Model IDs are configuration values and must be checked against the live API account/model catalogue at deployment; never assume access from documentation alone.

### Approved model tiers

1. **Routine/default: GPT-6 Luna** — API model ID `gpt-6-luna`.
   Use for high-volume, cost-sensitive extraction, classification, structured summaries, routine trend commentary, report drafting and ordinary assistant tasks.
2. **Advanced reasoning: GPT-6.2 Sol** — API model ID `gpt-6.2-sol`.
   Use automatically for complex or ambiguous synthesis, cross-document conflicts, difficult multi-source reasoning, complex technical planning and tasks that fail Luna's deterministic quality gates.
3. **Exceptional escalation: GPT-6.3 Astra** — API model ID `gpt-6.3-astra`.
   Use only for rare, especially difficult tasks that remain unresolved after Sol, or when a task policy explicitly requires the highest-capability tier and the configured budget permits it.

Current official model selection guidance describes GPT-6 Luna as the cost-sensitive high-volume option, GPT-6.2 Sol as the balance of intelligence and cost, and GPT-6.2 Astra as the flagship for hardest tasks. GPT-6.3 Astra is also listed in the current pricing catalogue. Verify exact model IDs and account availability before implementation. Official references: https://developers.openai.com/api/docs/models and https://developers.openai.com/api/docs/pricing.

### Routing and escalation policy

- A task classifier evaluates task type, complexity, ambiguity, number of sources, conflict level, output requirements, risk tier and budget before choosing the initial model.
- Default to Luna unless the task's predefined complexity/risk policy requires Sol or Astra.
- Validate outputs using deterministic checks: schema validity, required source references, cited record existence, date/unit consistency, completeness, contradictions, missingness and task-specific tests.
- Escalate Luna → Sol when objective validation fails, sources conflict, important ambiguity remains, or the task meets a predefined complex-reasoning rule.
- Escalate Sol → Astra only when objective validation still fails or a predefined exceptional-complexity rule applies. Do not escalate repeatedly without a bounded reason.
- The router may retry with the same model for transient errors, but must not mistake transport/API errors for reasoning failure.
- Model self-reported confidence alone is never sufficient to accept a result or trigger escalation.
- Store the selected model, reason for selection/escalation, prompt/template version, data revision, token usage, estimated cost, validation results and final disposition for every AI job.
- Use deterministic code for arithmetic, unit conversions, reference-range comparisons, trend calculations, cost totals and date-window logic. LLMs explain validated calculations; they do not replace them.
- All clinical outputs remain informational decision support. No autonomous diagnosis, medication change, treatment selection, emergency monitoring or safety clearance.

### Cost controls and fallback

- Configure hard daily, monthly and per-job spending limits, token ceilings, bounded retries and a circuit breaker.
- The router must check estimated task cost and remaining budget before each escalation. If the next tier exceeds policy, stop escalation, retain the best validated lower-tier result with an explicit limitation, or mark the task unresolved.
- Prefer prompt caching and eligible background processing where supported and appropriate.
- If the API is unavailable, continue deterministic calculations, local reports, queueing and data capture; mark AI-dependent sections as pending/unavailable rather than inventing results.
- Model pricing changes. Load prices from maintained configuration and verify the current official pricing page before production; do not hardcode the figures below as permanent.
- Standard text pricing checked 2026-12-13: GPT-6 Luna $0.10 / $0.50, GPT-6.2 Sol $2.00 / $10.00, GPT-6.3 Astra $8.00 / $40.00 per 1M input/output tokens. Prices and model availability can change; verify before deployment.

### Production validation

- Verify all three model IDs and API access in the user's account.
- Evaluate the same synthetic task set across Luna, Sol and Astra for extraction accuracy, source attribution, hallucination rate, Finnish quality, reasoning quality and consistency.
- Establish objective escalation thresholds using test results; do not assume a model is correct merely because it is more expensive.
- Clinician-review synthetic clinical evaluation cases before real health data is processed.
- Apply consent, data minimization, provider data-processing terms, retention review and privacy/security approval before sending real health data to the API.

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
