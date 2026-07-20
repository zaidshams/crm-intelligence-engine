# Object Relationships and Association Design

## Context

Objects represent the entities the business manages; associations make those entities meaningful together. A contact without its company, commercial activity, service history, and lifecycle context provides only a partial view. Deliberate association design supports complete handoffs, accurate reporting, and safe automation.

## Core Objects

| Object | Business purpose | Key relationship | Reporting and automation implication |
| --- | --- | --- | --- |
| Contact | Individual person and engagement record | Associated to company, deals, tickets, activities | Supports lead response, conversion, and stakeholder context. |
| Company | Account-level commercial and customer record | Associated to contacts, deals, tickets | Supports segmentation, account ownership, and customer health. |
| Deal | A defined commercial opportunity | Associated to company and buying contacts | Supports pipeline, forecast, and closed-won handoff. |
| Ticket | Service or onboarding work item | Associated to customer contact/company | Supports service performance and customer context. |
| Custom Object | Governed entity not represented by standard objects | Explicit association design required | Use only where standard objects cannot express a durable business concept. |
| Activity | Call, email, meeting, note, task, or event | Associated to relevant records | Provides execution history and next-step accountability. |

## Association Patterns

| Pattern | Meaning | CRM example | Design guidance |
| --- | --- | --- | --- |
| One-to-one | One record has one corresponding record | A company has one current account plan record | Use sparingly; confirm the relationship will remain singular. |
| One-to-many | One record relates to multiple records | A company has many contacts and deals | The default pattern for account-centric CRM design. |
| Many-to-many | Multiple records relate on both sides | Contacts participate in multiple deals; deals involve multiple contacts | Use association labels to preserve each relationship’s role. |

```mermaid
erDiagram
    COMPANY ||--o{ CONTACT : employs
    COMPANY ||--o{ DEAL : pursues
    COMPANY ||--o{ TICKET : receives
    CONTACT }o--o{ DEAL : participates_in
    CONTACT ||--o{ ACTIVITY : performs_or_receives
    DEAL ||--o{ ACTIVITY : advances
    COMPANY ||--o{ CUSTOM_OBJECT : may_track
```

## Practical Design Example: Closed-Won Handoff

When a deal is closed-won, the deal should be associated to the buying company, primary contact, relevant stakeholders, and the onboarding ticket or implementation record. The workflow reads deal value, product scope, owner, and close date; it creates a handoff package for Customer Success and preserves the relationship chain for retention and expansion reporting.

## Why Relationships Matter

Poor associations create false pipeline totals, orphaned activities, incomplete customer history, and automation that acts on the wrong record. Reporting should define which association label is used for attribution, especially where a contact is linked to multiple deals. Automations must state their association assumptions and stop safely when a required related record is missing.

## Best Practices, Risks, and Future Considerations

- Use association labels such as Primary Contact, Economic Buyer, or Implementation Sponsor when relationship roles affect decisions.
- Require a company association before a deal becomes forecastable, unless the business has an approved exception process.
- Do not infer associations from a matching email domain without a confidence threshold and review path.
- Test reports with multi-associated records to prevent double counting.

Future expansion may include a subscription, product entitlement, or implementation custom object. Such additions require an ADR, data owner, association rules, reporting design, and migration plan. See [Property Dictionary](03-property-dictionary.md) and [Architecture Decisions](06-architecture-decisions.md).
