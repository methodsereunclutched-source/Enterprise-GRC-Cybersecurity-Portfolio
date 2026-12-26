# Project 02 – NIST CSF 2.0 Assessment

**Role:** Associate GRC Analyst (simulation) | **Organisation:** Northstar Community Health (fictional) | **Tools:** LibreOffice Calc, GitHub, Markdown/CSV, OpenProject Community Edition | **Timebox:** 5–7 working days

## Objective
Assess selected cybersecurity outcomes using NIST CSF 2.0. Deliver scope, evidence tracker, Current Profile, Target Profile, gap analysis, improvement plan and management summary.

NIST CSF 2.0 is an outcomes-based framework. Organisational Profiles describe the current and/or target cybersecurity posture in terms of CSF Core outcomes. Profiles should be tailored to mission objectives, stakeholder expectations, threats, requirements and available resources. This exercise begins at category level; refine relevant categories to exact subcategory outcomes using the official Core. Our local evidence labels are not official NIST maturity ratings.

## Scenario
Northstar Community Health is fictional: 450 staff, two clinics, cloud patient scheduling, Microsoft 365, managed laptops, a payroll supplier and a small IT team. Scope includes governance, assets/suppliers, identity/access, awareness, data protection, monitoring oversight, incident response and recovery. Excludes penetration testing, scanning, configuration testing and legal opinions.

## Start here
1. Follow `openproject-board-setup.md` to create the project and Kanban board in your OpenProject Community Edition instance. I cannot create a live board without access to your instance.
2. Import or manually enter `openproject-work-packages.csv` as work packages.
3. Use `evidence-checklist.csv` to issue requests and record actual receipt/review status.
4. Use `current-profile.csv` to document what the evidence shows today. Current statuses in this starter file are simulated assumptions—not verified findings.
5. Use `target-profile.csv` to propose desired outcomes, then validate and agree these with the sponsor and owners.
6. Compare profiles and update `improvement-plan.csv`; use `management-summary.md` for reporting.

## Step-by-step: zero to completion
1. Initiate: confirm sponsor, decision authority, scope, stakeholders and reporting expectations.
2. Understand context: identify critical services, information, users, suppliers and dependencies.
3. Select outcomes: use official CSF 2.0 Core; document applicability rationale.
4. Request evidence: request approved policies, asset inventory, risk register, access review, training, incident plan/exercise, restore summary and supplier reviews.
5. Review evidence: check source, owner, approval, date, period, completeness and relevance. Distinguish design, implementation and operating evidence.
6. Build Current Profile: record what outcomes are currently achieved and how, supported by evidence references and confidence.
7. Build Target Profile: agree desired outcomes based on risk, business priorities, resources and anticipated change.
8. Analyse gaps: compare current/target, identify risk impact, dependencies and quick wins.
9. Plan improvements: assign action, accountable owner, priority, due date and closure evidence.
10. Report: validate factual accuracy with owners; present limitations, decisions and next steps.

## Local evidence quality labels
- Not received: no artefact supplied.
- Insufficient: artefact supplied but does not answer the request or lacks scope/period/approval.
- Design evidence: policy/process describes intended control.
- Implementation evidence: shows control was put in place.
- Operating evidence: records demonstrate it operated over a relevant period.
- Verified: reviewer checked provenance, scope, period and completeness. Only use after actual review.

Do not treat missing evidence as proof of control failure. Record it as an evidence gap pending clarification.

## Deliverables
- `current-profile.csv`
- `target-profile.csv`
- `evidence-checklist.csv`
- `improvement-plan.csv`
- `openproject-work-packages.csv`
- `openproject-board-setup.md`
- `management-summary.md`

## Interview explanation
“I built a simulated NIST CSF 2.0 assessment. I scoped the review, selected relevant outcomes, coordinated evidence requests, assessed evidence quality, documented a Current Profile and facilitated a Target Profile discussion. I compared the profiles and created a prioritised improvement plan with owners and closure evidence. The scenario is a learning simulation, not a client assessment.”

## Official references
- NIST CSF 2.0: https://www.nist.gov/cyberframework
- NIST SP 1301, Creating and Using Organizational Profiles: https://csrc.nist.gov/pubs/sp/1301/final
- NIST CSF 2.0 Organizational Profile resources: https://www.nist.gov/cyberframework/profiles
- OpenProject board documentation: https://www.openproject.org/docs/getting-started/boards-introduction/


## Scenario visual
![Illustrative Current and Target Profile mockup](scenario-visuals/01-current-target-profile.svg)

The image is an illustrative scenario mockup, not a screenshot of a live system. The category bars are visual cues only, not official NIST scores.


## Additional assessment artefacts
- [Organisation profile and scope](organisation-profile.md)
- [Assessment questionnaire](assessment-questionnaire.csv)
- [Gap analysis](gap-analysis.csv)
- [Current Profile](current-profile.csv)
- [Target Profile](target-profile.csv)
- [Evidence request checklist](evidence-checklist.csv)
- [Prioritised improvement plan](improvement-plan.csv)
