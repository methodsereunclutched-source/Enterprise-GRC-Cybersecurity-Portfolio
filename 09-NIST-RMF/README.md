# Project 09 – NIST Risk Management Framework (RMF)

**Scenario:** Northstar Community Health Patient Scheduling System (fictional) | **Role:** Associate GRC Analyst | **Tools:** LibreOffice Calc, OpenProject CE, Git, Markdown/CSV | **Timebox:** 7–10 working days

## Objective
Demonstrate the NIST RMF lifecycle: Prepare, Categorize, Select, Implement, Assess, Authorize and Monitor. The Associate GRC Analyst coordinates documentation, stakeholders, evidence and traceability; system owners, control implementers, assessors and authorising officials retain their defined responsibilities.

> Important: this is an educational RMF walkthrough. No real system is categorised, no controls are tested, and no Authority to Operate (ATO) is granted. The fictional impact categorisation is provisional pending business-owner and information-owner validation.

## Scenario
A fictional patient scheduling system supports appointment requests at two clinics. It stores limited patient identity/contact and appointment data, integrates with a hosted notification provider, and is supported by a small IT team. The scenario assumes availability and confidentiality are important; actual categorisation must follow FIPS 199, applicable policy and authorised impact decisions.

## Step-by-step: seven RMF steps
1. **Prepare:** establish roles, system boundary, stakeholders, risk strategy, asset/service context, dependencies and review scope. Capture assumptions and decision authority.
2. **Categorize:** identify information types and system boundary; assess potential impact to confidentiality, integrity and availability using FIPS 199; document rationale and obtain authorised approval.
3. **Select:** use the approved categorisation to choose the applicable control baseline; tailor controls for scope, risk, overlays, common controls and compensating measures; document the rationale.
4. **Implement:** coordinate control owners; record implementation statements, procedures, inheritance, evidence pointers and deviations in the SSP/control matrix.
5. **Assess:** plan and document assessment procedures; gather evidence; evaluate design, implementation and operation; record findings and assessor limitations.
6. **Authorize:** assemble decision package (SSP, SAR, POA&M and risk information); present residual risk to the Authorizing Official; only that official can authorise operation.
7. **Monitor:** track changes, incidents, vulnerabilities, control assessments, POA&M status and risk; update artefacts and escalate material changes.

## Files
- `rmf-lifecycle.csv`: seven-step workflow, outputs, roles and gates.
- `system-categorization.csv`: fictional information types and provisional impact rationale.
- `rmf-artifact-register.csv`: key documents, owners and status.
- `rmf-scenario-walkthrough.md`: worked decision scenario.

## Completion criteria
Each step has inputs, actions, outputs, responsible roles and approval gate; categorisation is justified; selected controls trace to a baseline; findings flow to POA&M; authorisation decision is reserved for the Authorizing Official; monitoring is planned.

## Official references
- NIST SP 800-37 Rev. 2: https://csrc.nist.gov/pubs/sp/800/37/r2/final
- FIPS 199: https://csrc.nist.gov/pubs/fips/199/final
- NIST SP 800-60 Vol. 1 Rev. 1: https://csrc.nist.gov/pubs/sp/800/60/v1/r1/final
