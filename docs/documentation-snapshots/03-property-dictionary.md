# Property Dictionary and Data Governance

## Context and Governance Model

Properties are business definitions implemented as CRM fields. A property should exist only when it supports a decision, workflow, handoff, compliance need, or governed report. The property owner approves its meaning; the CRM administrator controls its configuration; and the reporting owner confirms its analytical use.

### Naming Conventions

| Element | Standard | Example |
| --- | --- | --- |
| Internal name | lowercase snake_case; stable after release | `lead_qualification_status` |
| Display name | clear business language | Lead Qualification Status |
| Boolean | affirmative question or condition | `has_marketing_consent` |
| Date | describe the business event | `qualified_lead_date` |
| Source field | identify its origin when needed | `first_touch_source` |

Avoid abbreviations that new operators cannot interpret, duplicate fields with marginally different labels, and generic names such as `status` or `notes`. Changes to an internal name are avoided because integrations, reporting, and automation may depend on it.

## Core Property Registry

| Internal Name | Display Name | Object / Type | Purpose / Owner | Validation and Default | Required / Dependencies |
| --- | --- | --- | --- | --- | --- |
| `lifecycle_stage` | Lifecycle Stage | Contact, Company / controlled picklist | Shared relationship state; RevOps | Values follow approved lifecycle model; default Visitor | Required for reportable records; drives progression workflows |
| `lead_qualification_status` | Lead Qualification Status | Contact / controlled picklist | Records qualification outcome; Sales Development | New, Qualified, Nurture, Disqualified; default New | Required when inbound evaluation is complete; depends on form review |
| `lead_source_detail` | Lead Source Detail | Contact / picklist | Explains acquisition source; Marketing Operations | Approved campaign and source taxonomy only | Required for campaign-created contacts; used in attribution |
| `routing_segment` | Routing Segment | Contact, Company / picklist | Determines assignment rule; RevOps | Segment is calculated from region, size, and market | Required before assignment; used by routing workflow |
| `owner_assignment_date` | Owner Assignment Date | Contact / date-time | Measures time to assignment; RevOps | Written by workflow only | Required after a valid lead is routed |
| `spam_review_status` | Spam Review Status | Contact / picklist | Preserves spam or review decision; Marketing Operations | Pending, Cleared, Rejected; default Pending for flagged records | Used by spam prevention workflow |
| `deal_creation_source` | Deal Creation Source | Deal / picklist | Separates CRM-created, rep-created, and integration-created deals; Sales Operations | Controlled source values | Required at deal creation; reporting and audit dependency |
| `onboarding_readiness` | Onboarding Readiness | Company / picklist | Signals readiness for handoff; Customer Success | Not Started, Ready, Blocked, Complete | Required for closed-won handoff workflow |

## Usage, Reporting, and Workflow Controls

| Property | Reporting usage | Workflow usage | Best practice |
| --- | --- | --- | --- |
| `lifecycle_stage` | Funnel conversion and cohort movement | Lifecycle progression | Update only through governed process or approved operator action. |
| `lead_qualification_status` | Qualification rate and disqualification reasons | Lead qualification | Capture a reason when setting Disqualified or Nurture. |
| `routing_segment` | Workload distribution and conversion by segment | Lead assignment | Calculate from source attributes; do not rely on manual free text. |
| `owner_assignment_date` | SLA and response-time analysis | Lead assignment | Make workflow-owned and immutable to operators. |

## Property Lifecycle

1. **Request:** Define the decision, owner, object, and downstream use.
2. **Design:** Confirm data type, values, privacy classification, validation, and relationships.
3. **Build:** Create in a non-production or controlled environment; document internal name before use.
4. **Test:** Test forms, imports, APIs, workflows, and reports using the field.
5. **Operate:** Monitor completeness, invalid values, and usage adoption.
6. **Deprecate:** Remove it from forms and workflows, migrate reporting, mark it deprecated, then retain or archive according to policy.

## Common Mistakes and Future Considerations

Common mistakes include allowing uncontrolled free text where reporting needs a controlled picklist, making a field mandatory before there is a workable collection process, and deleting properties without tracing integrations. Future work should introduce property-level data classification, automated completeness scorecards, and a formal request workflow. Related documentation: [Workflow Catalog](02-workflow-catalog.md), [Object Relationships](04-object-relationships.md), and [Architecture Decisions](06-architecture-decisions.md).

**Notes:** Deprecated properties remain documented with a replacement field, migration date, and affected reports until no active dependency remains.
