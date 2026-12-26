# Enterprise GRC Portfolio – Master Implementation Guide

## Purpose
A defensive, non-technical Associate GRC Analyst practice environment using fictional data. It demonstrates assessment coordination, control mapping, evidence validation, risk analysis, remediation, supplier due diligence and executive reporting.

## Open-source toolchain
- LibreOffice Calc: CSV/ODS trackers, filters, pivot tables and formulas.
- OpenProject Community Edition: work packages, owners, due dates, dependencies and boards.
- Git: local version control.
- Markdown/CSV: portable documentation.
- diagrams.net / draw.io: scope, process and data-flow diagrams.
- GitHub is the public host (hosted proprietary service); Git itself is open source.

No paid GRC platform is required. Jira, ServiceNow GRC, Archer, AuditBoard and OneTrust are proprietary and not used as project dependencies.

## Fictional organisation
Northstar Community Health is a fictional 450-person healthcare provider with two clinics, a hosted patient scheduling service, Microsoft 365, managed endpoints, payroll and support suppliers. No real organisation, employee, patient, vendor or system is represented.

## Recommended sequence
1. NIST CSF 2.0 – scope, organisation profile, Current/Target Profiles and gaps.
2. NIST SP 800-53 – select sample controls and assess status.
3. Evidence Register – track provenance, scope, period, validation and conclusions.
4. Cybersecurity Risk Register – assess inherent/residual risk and treatments.
5. NIST RMF – Prepare, Categorize, Select, Implement, Assess, Authorize, Monitor.
6. POA&M – turn validated findings into corrective actions and closure evidence.
7. Third-Party Risk – assess suppliers, due diligence, SOC 2 report scope and remediation.
8. Executive Dashboard – reconcile and communicate metrics.

## Before starting
1. Install LibreOffice: https://www.libreoffice.org/download/download-libreoffice/
2. Install Git: https://git-scm.com/downloads
3. Install OpenProject Community Edition: https://www.openproject.org/docs/installation-and-operations/installation/docker-compose/
4. Use diagrams.net: https://www.diagrams.net/
5. Clone or download this portfolio repository.
6. Keep real source evidence in approved restricted storage; public GitHub contains synthetic data only.

## OpenProject setup
Create a project named `Northstar Community Health – Enterprise GRC Simulation`, identifier `NORTHSTAR-GRC`. Enable Work packages and Boards. Add each work package from `PROJECT-DELIVERY-BOARD.csv`; statuses: New, In progress, Waiting for evidence, Under review, Blocked, Completed. Assign role-based owners, due dates, priorities and dependencies.

## Zero-to-completion workflow
1. Read scenario, scope, assumptions and exclusions.
2. Identify sponsor, stakeholders, owners and decision authority.
3. Tailor framework outcomes and controls to business context.
4. Define evidence requests before assessing sample data.
5. Track every item with unique IDs and traceability links.
6. Assess control design, implementation and operation separately.
7. Distinguish “not received” from “control failed.”
8. Link gaps to business risks and accountable owners.
9. Agree treatment, milestones, due dates and closure evidence.
10. Validate records and reconcile dashboard metrics to source registers.
11. Prepare management summary with decisions, limitations and next steps.
12. Version-control updates and maintain a clear history.

## Suggested 30-day schedule
| Days | Work |
|---|---|
| 1–4 | Install tools, set up OpenProject, read scenario and confirm scope |
| 5–8 | NIST CSF profile, questionnaire and evidence requests |
| 9–12 | 800-53 control matrix and evidence validation |
| 13–16 | Risk register and treatment decisions |
| 17–20 | RMF lifecycle and categorisation rationale |
| 21–23 | POA&M milestones and closure criteria |
| 24–26 | Supplier due diligence and SOC 2 report review exercise |
| 27–29 | Dashboard, quality review and management report |
| 30 | Publish portfolio and rehearse interview walkthrough |

## Quality gate
- [ ] Fictional data and simulation labels are visible.
- [ ] No confidential evidence, credentials or personal data are published.
- [ ] Framework references are accurate and sourced.
- [ ] Control descriptions are not represented as verbatim copyrighted standards text.
- [ ] Findings link to evidence, criteria, owners and recommendations.
- [ ] Missing evidence is not automatically labelled a failed control.
- [ ] Risk acceptance and RMF authorisation remain management decisions.
- [ ] Dashboard metrics reconcile to source registers.
- [ ] Each project has a README, templates, completion criteria and interview narrative.
- [ ] Visuals are labelled illustrative unless genuinely captured from the software.

## Interview positioning
“I completed an end-to-end fictional enterprise GRC simulation using open-source tools. I scoped NIST CSF 2.0 outcomes, mapped selected NIST SP 800-53 controls, maintained evidence traceability, documented risk, followed the RMF lifecycle, tracked POA&M actions, assessed a supplier and prepared an executive dashboard. I can explain evidence limitations and management decision boundaries. These are portfolio simulations, not client audit engagements.”


## Additional scenario walkthroughs
- NIST CSF: [organisation profile](02-NIST-CSF-2.0-Assessment/organisation-profile.md), [questionnaire](02-NIST-CSF-2.0-Assessment/assessment-questionnaire.csv), [gap analysis](02-NIST-CSF-2.0-Assessment/gap-analysis.csv).
- 800-53: [control matrix](07-NIST-800-53-Control-Matrix/control-matrix.csv), [assessment procedures](07-NIST-800-53-Control-Matrix/assessment-procedures.csv), [sample findings](07-NIST-800-53-Control-Matrix/control-findings.csv).
- Evidence: [evidence register](08-Evidence-Register/evidence-register.csv), [review log](08-Evidence-Register/evidence-review-log.csv).
- RMF: [lifecycle](09-NIST-RMF/rmf-lifecycle.csv), [categorisation](09-NIST-RMF/system-categorization.csv), [artifact register](09-NIST-RMF/rmf-artifact-register.csv).
- POA&M: [action register](10-POAM/poam-register.csv), [milestones](10-POAM/poam-milestones.csv).
- Vendor: [SOC 2 report review checklist](06-Third-Party-Vendor-Risk/soc2-report-review-checklist.csv) and [review guide](06-Third-Party-Vendor-Risk/soc2-report-review-guide.md).
- Dashboard: [metric definitions](11-Executive-Dashboard/dashboard-metrics.csv), [source data](11-Executive-Dashboard/dashboard-source-data.csv), [trend history](11-Executive-Dashboard/risk-trend-history.csv).
