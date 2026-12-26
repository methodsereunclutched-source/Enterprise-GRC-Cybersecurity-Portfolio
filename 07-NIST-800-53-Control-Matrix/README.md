# Project 07 – NIST SP 800-53 Control Matrix (Rev. 5, current release 5.2.0)

**Scenario:** Northstar Community Health (fictional) | **Role:** Non-technical Associate GRC Analyst | **Tools:** LibreOffice Calc, OpenProject CE, Git, Markdown/CSV | **Timebox:** 4–6 working days

## Objective
Create a traceable, risk-informed sample control matrix that maps selected NIST SP 800-53 Rev. 5 controls to owners, implementation status, evidence, assessment results, findings and recommendations.

> Scope note: this is a curated learning sample, not the complete NIST control catalog, a compliance certification, or a formal assessment. Control statements are paraphrased. Consult the authorised NIST publication and organisation-specific tailoring decisions for actual work.

## Scenario
Northstar Community Health operates two clinics, a patient scheduling service, Microsoft 365, managed endpoints and a payroll/SaaS supplier. The assessment focuses on governance, access, audit logging, configuration, contingency, incident response, risk assessment and supplier controls. No system access, technical testing or real evidence is used.

## Step-by-step: zero to completion
1. **Prepare the review:** confirm sponsor, system boundary, assessment objective, review period, applicable requirements and decision authority.
2. **Understand the system:** document mission services, data types, users, interfaces, hosting, suppliers and dependencies.
3. **Select controls:** use the authorised current NIST SP 800-53 catalog and applicable baseline/tailoring and the system's approved baseline/tailoring. Do not copy every control indiscriminately.
4. **Assign ownership:** map each control to a responsible business or technical owner; analyst coordinates, documents and challenges evidence, not implement the control.
5. **Define evidence:** specify artefact, source, owner, period, population/sample, expected attributes and secure handling method.
6. **Assess design:** determine whether a documented control is suitably designed for the stated risk and scope.
7. **Assess implementation:** confirm the control has been put in place, using implementation records or owner walkthrough.
8. **Assess operation:** sample dated records over a defined period where appropriate; record sample basis and exceptions.
9. **Conclude:** use Implemented / Partially Implemented / Not Implemented / Not Assessed / Not Applicable, with rationale. Do not infer failure from missing evidence.
10. **Record findings:** link condition, criteria, cause, effect/risk, recommendation, owner and due date.
11. **Quality review:** check IDs, scope, evidence links, dates, owner agreement and approval status.
12. **Report:** summarise control coverage, significant findings, limitations and management decisions.

## Files
- `control-matrix.csv`: selected control identifiers, paraphrased intent, owners, status and results.
- `assessment-procedures.csv`: example review steps and sample expectations.
- `control-findings.csv`: findings linked to controls and evidence.
- `control-matrix-walkthrough.md`: worked scenario and judgment guide.

## Completion test
Every selected control has a scope decision, owner, evidence request, implementation status, assessment result, rationale and next step. Every finding has an evidence reference and accountable action owner.

## Interview narrative
“I created a risk-informed sample NIST SP 800-53 control matrix, mapped selected controls to owners and evidence, distinguished design, implementation and operating effectiveness, documented exceptions and proposed remediation. The work was a fictional learning simulation, not a formal audit or authorisation.”

## Official reference
NIST SP 800-53 control downloads and current release notes: https://csrc.nist.gov/projects/risk-management/sp800-53-controls/downloads
- NIST RMF current resources and release notes: https://csrc.nist.gov/projects/risk-management


## Scenario visual
![Illustrative control matrix review mockup](scenario-visuals/02-control-matrix-review.svg)

This is a synthetic scenario mockup, not a screenshot from an actual organisation or audit platform.


**Version note (checked 25 December 2026):** NIST announced SP 800-53 Release 5.2.0 in August 2025. The control matrix is a curated learning sample; check the current NIST catalog and applicable baseline before using control references in a real assessment. The sample is not a verbatim reproduction of the catalog.
