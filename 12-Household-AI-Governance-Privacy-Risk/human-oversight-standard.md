# Human Oversight and Approval Standard

## Principle
AI may assist with low-impact administration. A named human remains accountable for decisions, approvals and risk acceptance. The assistant must not treat generated text as authorisation.

## Action matrix

| Activity | AI role | Human requirement |
|---|---|---|
| Draft chore reminders | Suggest | User reviews schedule |
| Summarise pantry quantities | Read approved fields and summarise | User checks uncertain or stale data |
| Draft grocery list | Recommend | Human verifies and edits |
| Place an order or spend money | Prohibited | Person uses separate trusted purchasing process |
| Unlock doors, disable alarms, access cameras | Prohibited | Never exposed to AI assistant |
| Change permissions, credentials or integrations | Prohibited | Administrator performs controlled change |
| Share household data externally | Prohibited by baseline | Privacy owner approves purpose, data, provider and retention first |
| Accept residual risk | No authority | Named system owner only |

## Minimum safeguards
1. Use a separate daily assistant from any administrator/configuration assistant.
2. Expose only the minimum read-only entities required for chores and pantry summaries.
3. Disable AI access to all safety-critical and security-sensitive controls.
4. Require a person to approve every purchase and external disclosure through a separate trusted process.
5. Display when data is stale or uncertain; never invent missing inventory.
6. Keep an auditable record of approvals and configuration changes without over-collecting sensitive prompts.
7. Provide a manual fallback if AI is unavailable.
8. Reassess permissions after model, integration or workflow changes.

## Escalation
If the assistant attempts a prohibited action, stop using the integration, preserve relevant redacted logs, notify the system owner and administrator, assess data exposure, and follow the incident playbook. Do not rely on the AI assistant to investigate itself.
