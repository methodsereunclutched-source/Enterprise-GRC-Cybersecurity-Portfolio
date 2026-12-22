# Threat Research – Agentic Offensive Capabilities

## Purpose

Summarise the defensive risk themes relevant to AI-enabled systems that can plan, select tools and coordinate multi-step actions. This document is not an operational guide.

## What makes an agentic capability different?

A conventional software tool generally performs a defined operation when invoked. An agentic system may interpret a goal, plan steps, select tools, maintain context and take actions across connected services. Risk increases when the agent has broad permissions, weak human oversight, untrusted inputs, persistent credentials or access to production environments.

Not every AI agent is an offensive framework. This assessment focuses on the subset of capabilities that could be used for offensive security actions or abused by an attacker.

## Defensive threat themes

| Theme | GRC concern | Business consequence |
|---|---|---|
| Excessive autonomy | Actions occur without sufficient approval | Unintended changes or service disruption |
| Excessive privilege | Agent identity has permissions beyond its task | Unauthorised access or impact |
| Tool misuse | Agent can invoke tools outside approved scope | Unapproved activity |
| Prompt/instruction manipulation | Untrusted content influences agent behaviour | Policy bypass or unsafe action |
| Secret exposure | Tokens or credentials are accessible to agent context | Account compromise |
| Weak observability | Actions cannot be attributed or reconstructed | Delayed investigation |
| Persistent memory/context | Sensitive data is retained or reused improperly | Privacy or confidentiality exposure |
| Supplier dependency | External model, plugin or tool changes behaviour | Supply-chain and availability risk |
| Unsafe change process | Agent or tool updates bypass approval | Configuration drift |
| Weak response readiness | Incident procedures do not address agent activity | Slow containment and recovery |

## Threat intelligence approach

Use public, reputable sources:
1. MITRE ATLAS for AI-related adversary tactics, techniques and mitigations.
2. NIST AI RMF for AI governance and risk-management outcomes.
3. NIST AI 600-1 for generative AI risk considerations.
4. NIST CSF 2.0 for organisation-wide cybersecurity outcomes.
5. OWASP resources for application and agentic AI security risks, where relevant.

Record source title, publisher, publication/update date, access date, relevant section and how it informs the assessment.

## Safe boundaries

This portfolio does not install or run offensive frameworks; generate exploit chains, payloads or attack scripts; scan or probe public or third-party systems; collect credentials or access tokens; test real healthcare environments; or provide instructions for evading detection or persistence.

A technical validation exercise, if ever required in a real engagement, must be separately scoped, formally authorised, conducted by qualified personnel in a controlled environment and governed by rules of engagement.

## Research questions for interviews

- Is there an approved inventory of AI agents and connected tools?
- Who owns each agent and approves its use case?
- Are agent identities separate from human identities?
- Are permissions limited to the minimum required?
- Are high-impact actions subject to human approval?
- Are secrets stored and rotated through approved mechanisms?
- Are agent prompts, tool calls, outputs and administrative changes logged?
- Can the organisation disable an agent and revoke its credentials quickly?
- Are external models, plugins and suppliers assessed?
- Are incidents involving AI-enabled agents covered by response and recovery plans?
