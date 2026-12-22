# Assessment Methodology – Associate GRC Analyst Guide

## Step 1 – Understand the business context

Ask:
- What business service is supported?
- What data does it process?
- What is the impact if it is unavailable, altered or disclosed?
- Which systems and suppliers are involved?
- Who owns the AI-enabled use case?
- What level of autonomy and tool access is permitted?

Do not infer architecture or technical implementation. Request diagrams and system-owner explanations.

## Step 2 – Define the risk scenario

Use this format:

**Because [cause / vulnerable condition], [threat event] may occur, resulting in [business impact].**

Example: Because an AI security agent has broad delegated permissions and no documented approval boundary, it may execute an unintended action against a production service, resulting in service disruption and potential exposure of patient information.

## Step 3 – Score inherent risk

Rate likelihood and impact before considering controls. Use the organisation's approved methodology where one exists. In this educational example, score each from 1–5 and multiply.

## Step 4 – Identify candidate controls

Use the framework mapping as a starting point, not a checklist of universally mandatory controls. Confirm applicability based on system boundary, risk, contracts, regulation and organisational policy.

## Step 5 – Request evidence

Ask control owners for artefacts that demonstrate:
- design: the control is appropriately defined;
- implementation: it has been put in place;
- operation: it works consistently during the review period.

Examples: approved policy, system inventory, access review, change ticket, log-retention configuration, incident exercise report, supplier assessment.

## Step 6 – Validate evidence

Record evidence owner, source, date, period, completeness and reviewer. Redact personal information, credentials, tokens, patient information and confidential architecture before portfolio publication.

Evidence status:
- Not requested
- Requested
- Received
- Under review
- Accepted
- Rejected
- Insufficient

## Step 7 – Record a gap

A useful finding includes condition, criteria, cause (if confirmed), consequence, recommendation, owner and due date. Do not state an assumption as an observed fact. Use “not evidenced in the simulated scenario” where appropriate.

## Step 8 – Assess residual risk

Evaluate the effect of existing controls and their evidence. A control that is planned but not implemented should not reduce current residual risk. Document uncertainty and obtain risk-owner review.

## Step 9 – Agree treatment

Options:
- Mitigate: reduce likelihood or impact.
- Avoid: stop the activity or use case.
- Transfer/share: allocate contractual or insurance mechanisms, while retaining oversight.
- Accept: formal decision by an authorised risk owner within risk appetite.

## Step 10 – Report and follow up

Report top risks, evidence limitations, control gaps, decisions required, owners, target dates and overdue actions. Track remediation to closure and obtain evidence that the action was implemented and effective.
