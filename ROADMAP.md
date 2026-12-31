# Roadmap
- [ ] F0: verify GitHub write access, documentation, develop branch, CI plan.
- [ ] F1: verify Oracle account eligibility and quotas, provision dedicated VPS, SSH/firewall/VPN, Docker, synthetic staging.
- [ ] F2: inspect actual XLSM, map columns, schema/migrations, import preview and reconciliation.
- [ ] F3: responsive PWA for desktop and Android, symptom/treatment entry, history and editing audit.
- [ ] F4: deterministic analytics, all interactive charts, costs and goals.
- [ ] F5: AI tools, configurable OpenAI model router (GPT-6 Luna default, GPT-6.2 Sol advanced, GPT-6.3 Astra exceptional escalation), consent, budget, structured findings and chat.
- [ ] F6: 24/7 durable scheduler/queue, automatic processing after approved data changes, automatic daily/weekly/monthly and other scheduled PDF reports, report archive, Android/browser notifications, backup/restore.
- [ ] F6a: required Clinical Intelligence import, lab charts, clinical timeline, medication/referral/care-plan tracking and unified automatic AI Health Overview (daily/weekly/monthly and on approved new data); design schema in F2 and UI in F3. Direct Kanta API feasibility separate.
- [ ] F7: ARM64/AMD64, mobile, integration, security and recovery tests; production approval.
Estimates from discussion: prototype 3–6 active hours, broad system 25–45, polished tested 40–70; rough only, cloud/PWA scope may require more. No delivery promise.
AI-first scope update (2026-12-13): docs/AI_CAPABILITIES.md defines required comprehensive AI functions, software automation, retrieval, reporting, technical monitoring and acceptance criteria. Preserve prior requirements; wearable integrations optional and provider availability unverified. Implementation pending.

- [ ] Kanta integration independence workstream: review Kanta/Kela and Sensotrend replies; focus on the Sensotrend partnership and lawful companion-app, outsourced integration and official export routes without Atostek per docs/KANTA_CERTIFICATION_INDEPENDENCE_STRATEGY.md. Targeted follow-up questions drafted on 2026-12-31; avoid duplicate inquiries. Do not use scraping or credential automation.

- [ ] Autonomous operations acceptance: backend works with browser closed; durable jobs survive reboot and catch up safely; new approved data triggers processing; PDFs generated/archived automatically; privacy-preserving Android/browser notifications and job/cost dashboard; API outage/budget exhaustion does not stop deterministic reports. See docs/AUTONOMOUS_OPERATIONS.md.
- [ ] Autonomous model-routing acceptance: AI selects GPT-6 Luna, escalates to GPT-6.2 Sol and exceptionally GPT-6.3 Astra without manual model selection, using validated task complexity, objective quality gates, source checks, cost ceilings and an audit trail. Verify account model availability and run synthetic evaluation before production.

## Kanta integration approval gate (2026-12-18)
- [x] Record Kela's written response confirming personal/non-commercial use and direct or intermediary models in principle.
- [ ] Review THL Regulations 4/2024 and 5/2024 (Annex 1 and profile 3h), eligibility, certification and security assessment scope; confirm test-service access.
- [ ] Verify Sensotrend coverage, historical and recurring machine-readable export, authorization/revocation, onward transfer, cloud/AI permissions and full costs; evaluate direct connection too.
- [ ] Obtain written approval and select a compliant route (production BLOCKED until gate is fulfilled).
- [ ] Validate comprehensive historical import and automatic incremental synchronization with synthetic fixtures; complete required testing, security assessment and registration before production.
Manual PDF or XLSM import does not satisfy the automatic Kanta integration requirement. See docs/integrations/kanta-regulatory-requirements.md.

## Integration workstream update — 2026-12-31
- [x] Record Kanta's clarification: historical retrieval and justified autonomous synchronization are possible in principle; required business ID and consent/processing conditions documented; Prescription Centre retrieval is currently unavailable.
- [x] Record Sensotrend's 2026-12-13 response: planned restricted one-time file export; third-party automated API only planned.
- [ ] Obtain Kanta clarification on business-ID registration status, test access, approved alternatives and Prescription Centre expansion timeline/pilot opportunities; review detailed certification requirements with THL and obtain security assessment estimates.
- [x] Record owner decision to exclude Atostek from active consideration and fallback plans; prioritize Sensotrend.
- [x] Prepare the [proposed Sensotrend interface](docs/architecture/sensotrend-api-proposal.md) for requirements discussion.
- [ ] Arrange provider discussion; confirm participation, machine-readable export format, automated API scope/timing, medication coverage, responsibilities and costs.
- [ ] Explore HL7 Finland Personal Health SIG participation and submit interoperability requirements for authoritative medication coverage via approved channels.
- [ ] Establish lawful, authoritative automatic medication/prescription integration with source identifiers, effective dates, status and reconciliation; distinguish documented medication mentions from structured prescription records. Explicitly flag missing/partial/stale coverage. Manual imports do not substitute for the full automation requirement.
- [ ] Choose compliant route and prepare detailed technical development plan; verify using synthetic fixtures and complete applicable approval before actual sensitive data processing.

Indicative 2027 plan (not a commitment): January–February feasibility and development plan; March–May implementation of approved scope; June–August integration/security testing; September–December potential production release if all mandatory gates are met. Full medication automation may depend on external roadmap; if unavailable, label any limited release explicitly and keep full release blocked.
