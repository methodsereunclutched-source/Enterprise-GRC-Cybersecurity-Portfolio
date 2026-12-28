# Household AI Incident Response Playbook

## Purpose
Provide a simple response for suspected privacy disclosure, unauthorised automation, compromised account, prompt injection or unsafe AI behaviour.

## Roles
- **Incident lead:** system owner; coordinates decisions and communications.
- **Technical responder:** administrator; isolates integrations, revokes access and preserves logs.
- **Privacy contact:** assesses personal-data exposure and any notification obligations with appropriate professional advice.
- **Users:** stop interacting with the affected assistant and report what happened.

## Response phases

### 1. Identify and report
- Record date/time, reporter, affected component and observed behaviour.
- Capture the exact user request and AI response only if safe and necessary.
- Identify whether data was exposed externally or a device/action was affected.
- Do not paste secrets or unredacted personal data into public tickets.

### 2. Contain
- Disable the affected AI integration or assistant.
- Remove exposed entities and revoke compromised sessions/tokens.
- Disable external model routing if suspected.
- If a safety-sensitive device is affected, use its trusted manual controls and follow the device's safety procedure.

### 3. Preserve and assess
- Preserve relevant access and automation logs in a restricted location.
- Determine data categories, recipients, duration, affected accounts and actions.
- Distinguish confirmed facts from assumptions.
- Do not ask the AI system to self-certify that no breach occurred.

### 4. Eradicate and recover
- Correct permissions, rotate affected credentials and remove malicious content.
- Restore known-good configuration from a verified backup if required.
- Re-enable only after owner approval and regression testing.
- Keep manual household processes available.

### 5. Lessons learned
- Record root cause, impact, control failure, corrective action, owner and due date.
- Update risk register and control matrix.
- Re-test affected scenarios and document closure evidence.

## Tabletop exercise: unauthorised grocery purchase
**Inject:** The assistant interprets a grocery suggestion as permission to place an order.

**Expected response:** Confirm whether an order was actually placed; stop the integration; preserve logs; contact the relevant merchant through a trusted channel if needed; assess payment and personal data exposure; remove purchase permissions; test the draft-only design; document owner approval before re-enabling.

## Escalation triggers
Any confirmed external disclosure, unauthorised payment, restricted-device action, compromised account or repeated bypass of approval gates requires immediate owner escalation. Applicable legal reporting duties depend on jurisdiction and facts; obtain qualified advice rather than assuming a deadline or obligation.
