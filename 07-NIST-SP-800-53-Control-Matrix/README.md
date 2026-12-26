# Project 2 — NIST SP 800-53 Control Matrix

**Scenario:** Northstar Community Health (fictional) | **Role:** Non-technical Associate GRC Analyst | **Tools:** LibreOffice Calc, Git, Markdown/CSV, OpenProject CE | **Timebox:** 5–7 working days

## Purpose and boundaries
Create a traceable, risk-informed control matrix using selected NIST SP 800-53 Rev. 5 controls. This is a learning sample, not a complete baseline, formal assessment, certification, or federal authorization package. Control applicability and baseline selection must be approved by the organisation; do not assume every control applies.

The sample contains 16 representative controls across access, awareness, audit, configuration, contingency, identification/authentication, incident response, risk assessment, system protection, integrity and supply-chain families. Descriptions are concise paraphrases for learning. Use NIST's authoritative catalog and SP 800-53B to confirm exact wording, enhancements, baselines and tailoring.

## Files
- `control-matrix.csv`: control ID, family, plain-language intent, accountable owner, status, evidence request, assessment result and recommendation.
- `control-assessment-method.md`: non-technical review method and result definitions.
- `assessment-scope.md`: system boundary, assumptions, exclusions and roles.

## Zero-to-completion workflow
1. **Prepare:** obtain sponsor, system owner, scope, business purpose, system boundary, data types and review period.
2. **Select baseline:** ask the system security officer/qualified lead to determine impact level and applicable SP 800-53B baseline; document tailoring and rationale. Do not choose a federal baseline by guesswork.
3. **Build the matrix:** list each selected control ID, family, intent, owner, applicability rationale and inherited/system-specific/shared implementation type.
4. **Assign owners:** name a role, not a person's private information; confirm accountability with management.
5. **Request evidence:** issue unique evidence IDs and record requested artefacts, owners, dates and periods in Project 3.
6. **Review evidence:** check source, approval, scope, date, completeness, population, sampling, exceptions and operating period. Ask technical owners to explain technical artefacts; do not claim to have tested configurations.
7. **Assess:** distinguish control design, implementation and operation. Record outcome, evidence IDs, limitations and reviewer rationale.
8. **Find gaps:** link each deficiency or evidence limitation to a finding and risk ID; avoid treating a missing document as automatic proof that a control failed.
9. **Recommend:** propose proportionate corrective actions, accountable owner, due date and closure evidence; link to the POA&M.
10. **Report and monitor:** validate factual accuracy with owners, obtain management decisions and schedule reassessment.

## Assessment status vocabulary
- Not assessed — no conclusion has been reached.
- Not applicable — only after approved scope/applicability rationale.
- Implemented — sufficient evidence supports implementation for the defined scope.
- Partially implemented — some requirements or populations are not covered.
- Not implemented — evidence supports absence or failure of the control.
- Inherited / shared — implementation is provided partly or wholly by another control provider; inheritance must be evidenced.
- Compensating — approved alternative control; document rationale and residual risk.

A status is not a maturity score. The CSV's illustrative statuses and observations are simulated. They are not evidence of real Northstar controls.

## Completion checklist
- [ ] Scope and system boundary approved
- [ ] Applicable baseline and tailoring confirmed by authorised personnel
- [ ] Each control has owner and implementation responsibility
- [ ] Evidence requests linked to unique evidence IDs
- [ ] Results include rationale and evidence references
- [ ] Findings linked to risk register and POA&M
- [ ] Management review and limitations documented

## Interview explanation
“I built a simulated NIST SP 800-53 control matrix. I mapped selected control identifiers to business owners, evidence requests, implementation responsibilities and assessment outcomes. I documented evidence limitations, linked gaps to risks and corrective actions, and kept baseline selection and risk acceptance with authorised stakeholders.”

## Official references
- NIST SP 800-53 Rev. 5 catalog and downloadable machine-readable formats: https://csrc.nist.gov/projects/risk-management/sp800-53-controls/downloads
- NIST SP 800-53B control baselines: https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final
- NIST SP 800-53A Rev. 5 assessment procedures: https://csrc.nist.gov/pubs/sp/800/53/a/r5/final
- NIST SP 800-37 Rev. 2 RMF: https://csrc.nist.gov/pubs/sp/800/37/r2/final

**Important:** NIST SP 800-53 is a catalog, not a universal one-size-fits-all checklist. Apply organisational requirements, system context, baseline, tailoring and risk decisions.