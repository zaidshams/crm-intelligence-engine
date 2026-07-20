# System Architecture

This flow represents the minimum operating path from inbound interest to a reportable commercial outcome. The review path protects the CRM from low-quality or unwanted records; the valid path creates a timely, accountable next step.

```mermaid
flowchart TD
    A[Visitor] --> B[HubSpot Form]
    B --> C[Workflow]
    C --> D{Validation and qualification}
    D -->|Spam or incomplete| E[Spam]
    D -->|Valid submission| F[Valid Lead]
    F --> G[Deal]
    G --> H[Reporting]
```

## Implementation Notes

- The form captures consent, source, and the minimum qualification data required for routing.
- The workflow validates format, suppression rules, duplicate risk, and known spam signals.
- Valid leads are routed to an accountable owner or queue before deal creation.
- Reporting measures both the conversion path and the exception path so quality issues can be improved.
