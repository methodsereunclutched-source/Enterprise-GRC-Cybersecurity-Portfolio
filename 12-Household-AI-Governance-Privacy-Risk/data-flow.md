# Data Flow and Trust Boundaries

## Proposed logical flow

```mermaid
flowchart LR
  U[Household user] --> HA[Home Assistant Assist]
  HA -->|Read approved chore fields| G[Grocy inventory and chores]
  HA -->|Minimised prompt| O[Optional local Ollama model]
  O -->|Draft suggestion only| HA
  HA --> H[Human review and approval]
  H -->|Manual decision| P[Separate trusted purchase process]
  X[Untrusted imported note] -.->|Treat as data, not instructions| HA
  R[Restricted devices: locks, alarms, cameras]:::restricted
  HA -.->|No access permitted| R
  C[External model provider]:::restricted
  HA -.->|Disabled unless approved| C
  classDef restricted fill:#ffe2e2,stroke:#b42318,color:#7a271a
```

## Trust boundaries
- **TB-1 User boundary:** authenticate users and distinguish normal users from administrators.
- **TB-2 Application boundary:** Home Assistant may access only explicitly approved entities.
- **TB-3 Model boundary:** send only minimised prompt context to a local model where feasible; local processing does not eliminate host, model or access risks.
- **TB-4 External provider boundary:** cloud inference is disabled in baseline. Any future transfer requires a documented purpose, data minimisation, provider review, retention review and explicit approval.
- **TB-5 Human decision boundary:** AI output is advisory. A human performs purchases and consequential actions separately.

## Data flow review questions
1. What exact fields are passed to the model?
2. Are names, schedules, occupancy, device states or logs included?
3. Which integrations and entities can the assistant reach?
4. Can untrusted notes influence instructions or tool calls?
5. Are prompts or outputs retained, and who can read them?
6. Is there an unapproved fallback to a cloud provider?
7. Can a user reconstruct why a recommendation was made?
