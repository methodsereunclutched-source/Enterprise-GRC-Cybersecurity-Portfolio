# Agentic Offensive Frameworks (AOF) – Defensive GRC Assessment

**Portfolio project | Associate GRC Analyst | Version 1.0 | 21 December 2026**

> **Project status:** Educational simulation. All organisation details, control states, ratings, evidence descriptions and findings are fictional assumptions created for this portfolio. No real organisation was assessed and no offensive testing was performed.

## Executive summary

This project demonstrates how an Associate Governance, Risk and Compliance (GRC) Analyst can assess the organisational risks created by agentic offensive-security capabilities. It focuses on governance, authorisation, identity and access management, logging, monitoring, change control, supplier oversight, incident response and risk treatment.

The assessment translates a developing technology risk into business-focused risks, control expectations, evidence requests, gaps and management actions. It is deliberately **defensive and non-operational**: it does not build, configure, deploy or execute an offensive agent, exploit, scanner or autonomous attack workflow.

### Important terminology

“AOF” is used here as shorthand for **agentic offensive frameworks/capabilities**: AI-enabled systems that may plan and coordinate multi-step security actions, interact with tools and operate with varying degrees of autonomy. This is a risk-assessment topic, not a claim that AOF is one universally standardised product or framework.

## Scenario

ABC Healthcare Services is a fictional healthcare provider with approximately 1,500 employees, hybrid on-premises/cloud services, patient information and a small central security team. Management is considering the use of AI-enabled security tools and is concerned that unauthorised or poorly governed agentic capabilities could cause disruption, expose sensitive data or perform actions beyond approved scope.

### Assessment objective

Determine whether the hypothetical organisation has adequate governance and control arrangements to:
1. Authorise and inventory AI-enabled security agents.
2. Restrict agent identities, permissions, tools and operating scope.
3. Monitor agent actions and preserve attributable logs.
4. Approve changes and manage agent configurations.
5. Assess suppliers and connected services.
6. Detect, contain, investigate and recover from agent-related incidents.

## Scope and exclusions

**In scope:** policy and accountability; use-case approval; inventory; identity and access; secrets; network boundaries; logging and monitoring; change management; vulnerability and configuration management; vendor risk; incident response; business continuity; evidence retention.

**Out of scope:** penetration testing; exploitation; malware; credential attacks; live scanning; payload development; offensive tool installation; interaction with third-party systems; validation of actual technical configurations.

## Frameworks and references

- NIST Cybersecurity Framework (CSF) 2.0 – organisational cybersecurity outcomes.
- NIST AI Risk Management Framework (AI RMF 1.0) – Govern, Map, Measure, Manage.
- NIST AI 600-1 – Generative AI Profile, used as a supporting AI-risk reference where relevant.
- MITRE ATLAS – adversarial tactics and techniques involving AI systems.
- NIST SP 800-53 Rev. 5 – candidate security and privacy controls.
- ISO/IEC 27001:2022 Annex A – candidate information security controls.

Mappings in this portfolio are **analyst-selected reference points**, not official equivalence statements. Confirm current framework versions, organisational scope and licensing before professional use.

## Assessment method

1. Define the fictional scenario, business objectives and scope.
2. Identify assets, stakeholders, threat events and vulnerable conditions.
3. Form risk statements using cause–event–impact language.
4. Score inherent risk using likelihood × impact on a 1–5 scale.
5. Identify candidate controls and request evidence.
6. Assess evidence quality and control design/operation separately.
7. Record gaps and proposed treatment.
8. Assign accountable owners and target dates.
9. Report assumptions, limitations and decisions required.

### Risk scoring

- Likelihood: 1 Rare, 2 Unlikely, 3 Possible, 4 Likely, 5 Almost certain.
- Impact: 1 Insignificant, 2 Minor, 3 Moderate, 4 Major, 5 Severe.
- Score = Likelihood × Impact.
- 1–4 Low; 5–9 Moderate; 10–16 High; 17–25 Critical.

These thresholds are illustrative. A real organisation must approve its own risk appetite, scales and escalation thresholds. The example residual ratings are provisional estimates, not measured results.

## Repository contents

| File | Purpose |
|---|---|
| `project-charter.md` | Objectives, scope, stakeholders and governance |
| `threat-research.md` | Non-operational threat research approach |
| `risk-assessment.csv` | Initial risk scenarios and scoring |
| `control-mapping.csv` | Candidate framework control mapping |
| `evidence-checklist.csv` | Evidence requests and validation tests |
| `gap-assessment.csv` | Simulated control gaps |
| `risk-register.csv` | Risk ownership and treatment |
| `remediation-plan.csv` | Corrective actions and tracking |
| `management-report.md` | Executive-facing assessment report |
| `assessment-methodology.md` | Repeatable assessment instructions |
| `source-register.md` | Primary references and source notes |

## How to use this project

1. Read `project-charter.md` and `assessment-methodology.md`.
2. Review `threat-research.md` and confirm the scope remains defensive.
3. Open the CSV files in LibreOffice Calc or another spreadsheet application.
4. Replace fictional assumptions with evidence only when conducting an authorised assessment.
5. Record evidence IDs and reviewer notes; do not mark a control effective solely because a policy exists.
6. Review the risk scores with the risk owner and document approval.
7. Update `management-report.md` to reflect verified results.

## Evidence assessment principles

For each evidence item, check relevance to the control and period under review; source, owner, date and approval; completeness and authenticity; whether it demonstrates design, implementation and operation; whether exceptions or compensating controls exist; and whether sensitive data must be redacted.

A policy is evidence of documented intent; it is not, by itself, proof that a control operates effectively.

## Professional disclaimer

This is an independently developed educational portfolio exercise using a fictional organisation, simulated control states and publicly available references. It is not a real audit, certification assessment, penetration test, legal opinion or client engagement. It must not be represented as work performed for an actual healthcare provider.

## Suggested interview explanation

“I developed a defensive GRC assessment of agentic offensive-security capabilities for a fictional healthcare organisation. I translated the technology risks into business risk statements, selected candidate NIST CSF, NIST SP 800-53 and ISO 27001 controls, designed an evidence request checklist, documented simulated gaps and prioritised remediation. My role in the scenario was governance and assurance: defining what evidence was needed, evaluating whether it supported the control objective, documenting limitations and escalating decisions to accountable owners. I did not perform offensive testing.”

## Sources

See [`source-register.md`](source-register.md) for primary references.
