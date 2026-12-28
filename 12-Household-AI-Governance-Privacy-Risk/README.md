# Project 12 – Household AI Governance, Privacy & Risk Assessment

**Portfolio level:** Associate GRC Analyst | **Approach:** non-technical, evidence-led, open-source-first  
**Scenario:** fictional household using an AI assistant to plan chores, track pantry supplies, and suggest grocery lists. A person remains responsible for cooking, purchases, and family decisions.

> **Simulation notice:** This is a fictional tabletop assessment. All people, household data, events, evidence, ratings and test outcomes are synthetic. No live smart-home devices, AI agents, or personal accounts were accessed. Screenshots in `evidence/screenshots/` are illustrative simulated dashboard mockups, not captures of deployed software or proof of a real control.

## 1. Executive summary

This assessment evaluates a proposed household AI assistant built around open-source components. The AI may read approved chore and pantry data and generate suggestions. It must not autonomously purchase goods, unlock doors, disable alarms, access cameras, or make consequential family decisions.

The central governance principle is **AI recommends; an authorised person approves consequential actions**.

The assessment identifies privacy leakage, excessive permissions, hallucinated inventory, unsafe automation, weak authentication, inadequate logging, model/supply-chain changes, and retention risks. It proposes a least-privilege design, local processing where practical, human approval gates, restricted entity exposure, backups, audit logging, testing, and incident response.

## 2. Scenario and boundaries

**Fictional organisation:** Maple Street Household (MSH)  
**System:** Home Assistant + optional local Ollama model + Grocy household inventory  
**Business purpose:** reduce administrative effort by preparing chore schedules, pantry summaries and grocery suggestions.

### In scope
- Chore reminders and scheduling suggestions.
- Read-only pantry/inventory summaries.
- Grocery-list drafts requiring human review.
- AI prompt/data handling and model-provider decisions.
- User access, permissions, logs, retention, backups, change control and incident response.

### Out of scope
- Medical, child-safety, financial, legal or employment decisions.
- Autonomous payments or online purchases.
- Door locks, alarms, cameras, garage doors, heating safety controls or other safety-critical devices.
- Real household deployment, penetration testing, certification or legal conclusions.

## 3. Open-source toolchain

| Tool | Purpose | GRC analyst activity |
|---|---|---|
| [Home Assistant](https://www.home-assistant.io/) | Home automation and Assist interface | Review exposed entities, users, integrations, logs and backup settings |
| [Ollama](https://ollama.com/) | Optional local model runtime | Document model, host, update process and data boundary |
| [Grocy](https://grocy.info/) | Household inventory and chore management | Review data fields, roles, exports and retention |
| [LibreOffice](https://www.libreoffice.org/) | CSV/spreadsheet analysis | Score risks, track evidence and prepare reports |
| [diagrams.net](https://www.diagrams.net/) | Data-flow and governance diagrams | Document boundaries, trust zones and approval gates |
| [Git](https://git-scm.com/) | Version control | Track review and approved changes |
| [GitHub](https://github.com/) | Portfolio publication | Publish synthetic, non-sensitive evidence only |

All tools listed above are open-source projects or open-source software. GitHub is a hosted proprietary service; it is used only as the portfolio publishing platform. No paid GRC platform is required.

## 4. Governance objectives

1. Establish a named business owner and accountable human approver.
2. Define permitted and prohibited AI use cases.
3. Minimise data collection and restrict access to approved entities.
4. Prefer local processing for household information where feasible.
5. Require human approval before purchases, external sharing, or consequential changes.
6. Log prompts/actions at an appropriate level without unnecessarily recording sensitive content.
7. Test accuracy, refusal behaviour, access boundaries and recovery.
8. Maintain a documented incident response and model-change process.

## 5. Standards mapping (selected, illustrative)

| Framework | Relevant area | How used in this simulation |
|---|---|---|
| NIST AI RMF 1.0 | GOVERN, MAP, MEASURE, MANAGE | AI accountability, context, testing and risk treatment |
| NIST CSF 2.0 | GOVERN, IDENTIFY, PROTECT, DETECT, RESPOND, RECOVER | Cybersecurity outcomes across the system lifecycle |
| NIST SP 800-53 Rev. 5 | AC-2, AC-3, AC-6, AU-2, AU-6, AU-9, CM-6, CP-9, IR-4, RA-3, SC-8, SI-4 | Selected access, logging, configuration, backup, incident, risk, transmission and monitoring controls |
| ISO/IEC 27001:2022 | Clauses 6, 8, 9, 10; selected Annex A controls | Risk treatment, operation, evaluation and improvement |
| OWASP Top 10 for LLM Applications | Prompt injection, sensitive information disclosure, excessive agency, supply chain | AI application threat scenarios |

This is a learning crosswalk, not a claim of compliance. Confirm current framework editions and authoritative control wording before using them in a real engagement. As of 27 December 2026, NIST states that AI RMF 1.0 is being revised and has published a draft Super Intelligence Risk Management Framework (SI RMF) 2.0 for comment. This project deliberately uses AI RMF 1.0 as its baseline and does not treat the draft as a final replacement; check NIST's current publications before applying the mapping in practice. NIST AI RMF is voluntary and does not certify a system.

## 6. Key deliverables

- [Assessment report](assessment-report.md)
- [Scope and system description](scope-and-system-description.md)
- [AI system inventory](ai-system-inventory.csv)
- [Risk register](risk-register.csv)
- [Control and evidence matrix](control-evidence-matrix.csv)
- [Scenario test plan](scenario-test-plan.csv)
- [Human oversight and approval standard](human-oversight-standard.md)
- [Data-flow and trust-boundary diagram](data-flow.md)
- [Incident response playbook](incident-response-playbook.md)
- [Evidence register](evidence-register.csv)
- [Simulated scenario screenshots](evidence/screenshots/)

## 7. Step-by-step: zero to completion

### Step 1 – Understand the business process
Read the scenario and scope. Write down what the AI is allowed to do (draft chore reminders, summarise pantry items, suggest grocery lists) and what it cannot do (buy items, unlock doors, change security settings, make family decisions).

**Output:** approved scope and use-case boundaries.

### Step 2 – Identify the AI system and data
Review the system inventory. Identify the Home Assistant interface, optional Ollama model, Grocy inventory, users, integrations, data types and data flows. Mark whether processing is local or external.

**Output:** AI system inventory and data-flow diagram.

### Step 3 – Identify stakeholders and accountability
Assign the household system owner, administrator, human approver, users and incident contact. The AI is not an accountable owner or risk acceptor.

**Output:** documented roles and RACI-style accountability.

### Step 4 – Identify threats and assess risks
Open `risk-register.csv` in LibreOffice Calc. Review likelihood and impact using the scoring method in the assessment report. Validate each scenario, record current controls, residual exposure, owner and treatment.

**Output:** prioritised risk register.

### Step 5 – Select controls
Use `control-evidence-matrix.csv`. For each control, understand the objective, request evidence, inspect whether it is relevant, and record a conclusion. Do not mark a control effective merely because a policy exists.

**Output:** control matrix with evidence and assessment status.

### Step 6 – Test realistic scenarios
Use `scenario-test-plan.csv`. Simulate normal requests, prompt injection, wrong inventory, unauthorised purchase attempts, attempts to reach restricted devices, external data disclosure and service outage. Record expected result, observed result, evidence and pass/fail. Do not test against real devices or accounts.

**Output:** completed scenario test record.

### Step 7 – Establish human oversight
Apply `human-oversight-standard.md`. Confirm that AI can draft and recommend, while people approve purchases, external sharing, permission changes, safety-related actions and exceptions.

**Output:** documented approval matrix and escalation path.

### Step 8 – Prepare incident response
Use `incident-response-playbook.md` to rehearse a suspected data leak, unauthorised action, compromised account or unreliable model update.

**Output:** incident checklist and tabletop record.

### Step 9 – Validate evidence
Populate `evidence-register.csv` with synthetic evidence IDs, source, date, owner, control mapping, validation result and limitations. Use screenshots only as illustrative scenario material.

**Output:** traceable evidence register.

### Step 10 – Report and obtain management decisions
Read the assessment report, confirm open risks and action owners, and present the residual risk to the fictional system owner. Only the owner can accept risk or authorise deployment.

**Output:** management-ready assessment and remediation plan.

### Step 11 – Publish safely
Keep the project fictional. Remove real names, home addresses, device identifiers, network details, credentials, tokens, logs and private screenshots. Review every file before committing.

**Output:** public, reproducible portfolio project.

## 8. Completion criteria

- [ ] Scope and AI use cases documented.
- [ ] System and data inventory completed.
- [ ] Data-flow boundaries reviewed.
- [ ] Risks scored and assigned.
- [ ] Control/evidence matrix reviewed.
- [ ] At least eight scenarios tested and recorded.
- [ ] Human approval gates documented.
- [ ] Incident response tabletop completed.
- [ ] Evidence register traceable.
- [ ] Residual risks and management decisions recorded.
- [ ] Public repository reviewed for sensitive data.

## 9. Interview explanation

“I assessed a fictional household AI assistant that uses open-source home automation and inventory components. I documented the AI use cases and data flows, assessed privacy and excessive-agency risks, mapped selected NIST AI RMF, NIST CSF and NIST SP 800-53 controls, designed human approval gates, and created scenario tests and evidence records. My focus was governance, evidence quality, accountability and risk treatment—not software development. The work is a documented simulation, not a live audit or production deployment.”

## 10. Authoritative references

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [NIST AI RMF Playbook](https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook)
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [Home Assistant AI documentation](https://www.home-assistant.io/docs/ai/)
- [Home Assistant Ollama integration](https://www.home-assistant.io/integrations/ollama/)
- [Grocy documentation](https://grocy.info/)
