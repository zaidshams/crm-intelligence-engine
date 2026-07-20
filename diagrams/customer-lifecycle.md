# Customer Lifecycle

The lifecycle diagram emphasizes the business handoffs that make a CRM useful across the full customer relationship.

```mermaid
flowchart LR
    A[Visitor] --> B[Lead]
    B --> C[Qualified Lead]
    C --> D[Opportunity]
    D -->|Closed-won| E[Customer]
    D -->|Closed-lost| F[Re-engagement]
    F --> B
    E --> G[Onboarding]
    G --> H[Adoption and Support]
    H --> I[Renewal or Expansion]
    I --> E
```

Each transition should have defined entry criteria, an accountable owner, and enough record context for the receiving team to act without recreating discovery work.
