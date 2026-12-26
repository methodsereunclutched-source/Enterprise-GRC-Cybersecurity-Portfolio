# Third-Party Vendor Risk Assessment

**Scenario:** SummitCare Services, fictional organisation. **Vendor:** CloudDesk Support, fictional SaaS supplier. **Role:** Associate GRC Analyst / Vendor Risk Analyst (simulation). **Tools:** LibreOffice Calc, OpenProject CE, Git, Markdown/CSV. **Timebox:** 5–7 working days.

## Objective
Assess a fictional SaaS supplier using vendor inventory, criticality tiering, due diligence, evidence review, risk scoring, contract considerations, remediation and onboarding/renewal recommendation.

## Zero-to-completion guide
1. Register vendor, service, business owner, data types, integrations, locations, contract/renewal dates, subprocessors and dependencies.
2. Tier supplier by data sensitivity, service criticality, access, connectivity, volume, substitutability and obligations. Apply approved organisational criteria.
3. Define scope: service boundary, data flows, hosting, support access, subprocessors, incident roles, availability, retention/deletion and exit requirements.
4. Issue questionnaire in `vendor-questionnaire.csv`. Request policy summaries, assurance reports, incident terms, continuity evidence, access governance, data handling, vulnerability management and subprocessor information. Never request credentials.
5. Review evidence date, service scope, period, exceptions, qualifications, subservice organisations and complementary customer controls. A SOC 2 report/certificate does not automatically cover every service or control.
6. Score risk in `vendor-risk-assessment.csv`. Separate inherent exposure from evidence-supported residual exposure. Unknown controls are not assumed effective.
7. Coordinate with procurement/legal on security obligations, privacy terms, breach notification, audit rights, subcontractors, data location, retention/deletion, continuity and exit. GRC does not provide legal advice.
8. Recommend approve, approve with conditions, defer pending remediation or reject/escalate. An authorised business/risk owner decides.
9. Set review frequency based on tier and triggers such as incidents, service changes, assurance renewals, new subprocessors, findings and contract renewal.
10. Prepare decision memo with service, tier, findings, evidence limitations, open actions and recommendation.

## Deliverables
`vendor-inventory.csv`, `vendor-questionnaire.csv`, `vendor-risk-assessment.csv`, `vendor-remediation-plan.csv`, `vendor-decision-memo.md`.

## Completion criteria
Vendor and owner registered; tier justified; questionnaire/evidence tracked; evidence quality reviewed; risks/actions assigned; decision and monitoring documented.

## Interview narrative
“I completed a simulated third-party risk assessment for a SaaS supplier. I registered the service, assessed criticality and data sensitivity, issued due diligence questions, reviewed assurance evidence for scope and exceptions, recorded residual risks and proposed remediation conditions. Procurement/legal review contract terms and an authorised business owner makes the acceptance decision.”

References: https://csrc.nist.gov/projects/cyber-supply-chain-risk-management and https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final


## SOC 2 report review
- [SOC 2 report review checklist](soc2-report-review-checklist.csv)
- [SOC 2 report review guide](soc2-report-review-guide.md)

The fictional CloudDesk supplier has not supplied a SOC 2 report in this exercise. The correct conclusion is “not provided / unable to conclude,” not a fabricated report opinion or failed control.
