# SOC 2 Audit Evidence Readiness

**Scenario:** BrightPath SaaS, fictional cloud software provider. **Role:** Associate GRC Analyst / Audit Coordinator (simulation). **Tools:** LibreOffice Calc, OpenProject CE, Git, Markdown/CSV. **Timebox:** 5–7 working days.

## Objective
Prepare a SOC 2 readiness evidence pack demonstrating evidence coordination, completeness checks, sample tracking, exception logging and auditor handover.

This is **not** a SOC 2 audit, report, attestation or opinion. AICPA Trust Services Criteria are copyrighted; use authorised current materials. These files use high-level evidence themes and do not reproduce the criteria.

## Zero-to-completion guide
1. Confirm readiness, Type I or Type II objective, system description, audit period and proposed Trust Services Categories. Confirm category applicability with management and the independent auditor. Security is foundational; other categories depend on commitments and scope.
2. Define boundary: services, infrastructure, software, people, data, locations, suppliers, customer responsibilities, inclusions and exclusions.
3. Assign owners for access, change, operations, incident response, vendor management, privacy and continuity. GRC coordinates; control owners supply evidence.
4. Build requests in `soc2-evidence-checklist.csv`. Specify theme, evidence, owner, period, due date, format and secure submission route. Never request passwords, tokens or unredacted customer data.
5. Track receipt, review and follow-up. Use fictional filenames/metadata only in this public portfolio.
6. Review evidence quality: relevance, scope, period, source, owner, approval, completeness, operating evidence, exceptions and redaction.
7. Coordinate samples with auditor/control owner. Record population source, period, rationale, item IDs and outcome. Do not invent sample results; auditor determines testing methodology.
8. Log exceptions with condition, expected control theme, period, impact, owner and corrective action. Missing evidence is not automatically a control failure.
9. Prepare a dashboard of requested, received, accepted, insufficient and overdue items; report blockers and owners.
10. Handover an evidence index, open-item list, system boundary summary and readiness memo. The independent auditor determines procedures and conclusions.

## Deliverables
`soc2-evidence-checklist.csv`, `sample-testing-log.csv`, `exception-log.csv`, `readiness-summary.md`.

## Completion criteria
Objective and boundary documented; requests have owners and periods; statuses and review notes traceable; samples and exceptions logged; limitations explicit.

## Interview narrative
“I built a simulated SOC 2 evidence readiness tracker for a SaaS provider. I documented the system boundary, assigned evidence owners, tracked requests and receipts, applied evidence quality checks, coordinated sample support and logged exceptions. Readiness support is not an independent SOC 2 examination.”

Reference: https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services
