# Management Assessment Report

**Entity:** Maple Street Household (fictional)  
**Assessment type:** AI governance and cybersecurity tabletop  
**Status:** Design review; no live deployment assessed  
**Prepared by:** Associate GRC Analyst (portfolio simulation)

## Executive opinion
The proposed assistant can be useful for low-impact administrative support if it is restricted to read-only household data and draft-only outputs. The design should not be approved for autonomous purchases or safety-critical device control. Before deployment, the owner should validate permissions, provider data handling, authentication, backups, logging, model updates and human approval gates.

## Overall risk view
The synthetic risk register contains eight illustrative risks. The highest-priority concerns are:
1. Sensitive household information disclosed to an external model or retained in logs.
2. Excessive AI permissions enabling unintended actions.
3. Prompt injection or malicious content influencing the assistant.
4. Incorrect pantry data causing unsafe or wasteful recommendations.
5. Compromised account or integration access.

These are scenario-based ratings, not measured incident probabilities.

## Method
Likelihood and impact use a simple 1–5 educational scale. Inherent score = likelihood × impact before proposed treatment. Residual score is a proposed estimate after controls and must be revalidated through testing. Risk bands: 1–4 Low; 5–9 Moderate; 10–16 High; 17–25 Critical. This is a local portfolio method, not an official NIST scoring scale.

## Priority recommendations
| Priority | Recommendation | Owner | Target |
|---|---|---|---|
| P1 | Restrict assistant to minimum read-only entities; separate admin assistant from daily assistant | System owner | Before pilot |
| P1 | Disable purchases, locks, alarms, cameras and security configuration from AI tools | Administrator | Before pilot |
| P1 | Keep external model processing disabled until provider review and explicit approval | Privacy owner | Before any cloud use |
| P2 | Enable appropriate logs, review access and protect log exports | Administrator | Before pilot |
| P2 | Define model/integration change review and rollback process | System owner | Before pilot |
| P2 | Test prompt injection, inaccurate inventory, unauthorised action and outage scenarios | GRC / administrator | Before pilot |
| P3 | Define retention, deletion, backup and restore checks | Data owner | 30 days |

## Evidence limitations
No production evidence was supplied. The CSVs contain proposed evidence requests and synthetic sample records. Illustrative SVGs are mockups, not screenshots of an operating product. No control can be rated effective based solely on these documents.

## Management decision
**Recommendation: conditional design approval for a limited, supervised pilot only after P1 actions are verified.** Do not authorise production use or high-impact integrations based on this simulation. The fictional owner must formally accept any residual risk.

## Conclusion
The strongest governance outcome is not maximum automation. It is useful automation within explicit boundaries, transparent accountability, minimal data access, testable controls and human authority over consequential actions.
