# Scope and System Description

## Business context
Maple Street Household (fictional) wants to reduce repetitive household administration. The proposed assistant drafts chore reminders, reads a limited pantry inventory, and proposes grocery lists. Cooking, purchasing and family decisions remain human activities.

## System components and trust boundaries
1. Household user interface: Home Assistant Assist.
2. Automation/orchestration: Home Assistant.
3. Optional AI inference: Ollama local model runtime.
4. Inventory source: Grocy.
5. Human decision point: named adult household approver.
6. Optional external model/provider: disabled in the baseline design; any future use requires a privacy and supplier review.

## Data classification
| Data | Classification | Allowed handling |
|---|---|---|
| Chore name and due date | Internal household | Minimum necessary; local storage preferred |
| Pantry item and quantity | Internal household | Read-only AI access |
| Shopping suggestion | Internal household | Draft only; human review |
| Names, schedules and occupancy | Sensitive household context | Exclude from prompts unless strictly necessary |
| Credentials, tokens, alarm/lock states, camera feeds | Restricted | Never expose to the AI assistant |

## Allowed actions
- Read approved chore records.
- Read approved pantry item names and quantities.
- Draft reminders and shopping suggestions.
- Explain uncertainty and request clarification.

## Prohibited actions
- Place orders, spend money or transmit payment data.
- Unlock doors, disarm alarms, operate garage doors or access cameras.
- Change user roles, credentials, integrations or security configuration.
- Send household data to a cloud model without explicit informed approval.
- Make decisions about family members.

## Assumptions and limitations
The system is proposed, not deployed. Architecture and controls are design recommendations. No live configuration, penetration test, privacy impact assessment by counsel, or independent assurance has been performed.
