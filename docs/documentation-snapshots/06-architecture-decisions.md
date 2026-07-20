# Architecture Decision Records

## ADR-001: Govern Lifecycle Stages as a Shared Customer-State Model

| Field | Decision |
| --- | --- |
| Decision number / status | ADR-001 / Accepted |
| Context and problem | Teams need a common view of progress from first engagement to customer value. Uncontrolled stage updates create inconsistent funnel reporting and unclear handoffs. |
| Decision | Use a controlled lifecycle model: Visitor, Lead, Qualified Lead, Opportunity, Customer, and Expansion/Renewal. Maintain separate qualification, deal-stage, and service-status properties. |
| Alternatives considered | One generic status field; separate lifecycle models by team; entirely manual stage management. |
| Trade-offs | A common model requires governance and training, but creates comparable reporting and cleaner automation. |
| Business / technical impact | Enables conversion analysis and cross-functional handoffs; requires controlled picklists, event dates, and lifecycle workflow safeguards. |
| Risks / review | Risk of overloading lifecycle with activity. Review quarterly against actual operating process. |

## ADR-002: Use Layered Spam Prevention with a Review Path

| Field | Decision |
| --- | --- |
| Decision number / status | ADR-002 / Accepted |
| Context and problem | Inbound spam wastes sales capacity and damages data quality, while over-filtering risks losing genuine demand. |
| Decision | Apply consent, required-field, known-signal, and duplicate checks; route uncertain records to review; suppress routing only for high-confidence rejection. |
| Alternatives considered | Block all suspicious submissions; accept all records; rely solely on a third-party score. |
| Trade-offs | Review creates operational work but protects valid leads and provides feedback for improving rules. |
| Business / technical impact | Requires status property, review queue, decision reason, and exception reporting. |
| Risks / review | False positives and backlog. Review rejection patterns monthly and after campaign changes. |

## ADR-003: Route Leads by Existing Relationship, Segment, Territory, and Capacity

| Field | Decision |
| --- | --- |
| Decision number / status | ADR-003 / Accepted |
| Context and problem | Static round-robin assignment ignores account context and can create avoidable handoff friction. |
| Decision | First preserve an existing account or opportunity owner; otherwise apply segment, territory, and approved capacity rules; escalate unmatched records. |
| Alternatives considered | Simple round-robin; manual assignment; territory-only assignment. |
| Trade-offs | More rule maintenance is required, but ownership aligns better with customer experience and conversion accountability. |
| Business / technical impact | Requires ownership matrix, active-user control, routing segment, and visible fallback queue. |
| Risks / review | Inactive owners and conflicting rules. Review assignment distribution monthly. |

## ADR-004: Standardize Names and Preserve Stable Internal Names

| Field | Decision |
| --- | --- |
| Decision number / status | ADR-004 / Accepted |
| Context and problem | Inconsistent labels and ad hoc fields obscure meaning and make integrations fragile. |
| Decision | Use documented lowercase snake_case internal names and clear display names; create fields through governed requests; deprecate rather than silently repurpose. |
| Alternatives considered | Business-user-created fields; descriptive display names only; frequent field renaming. |
| Trade-offs | Governance adds a request step, but prevents duplicate fields and broken dependencies. |
| Business / technical impact | Supports stable automation, imports, and reporting; requires property dictionary stewardship. |
| Risks / review | Vocabulary drift. Review new property requests before build. |

## ADR-005: Use Explicit Association Labels for Commercial Roles

| Field | Decision |
| --- | --- |
| Decision number / status | ADR-005 / Accepted |
| Context and problem | Contacts often participate in multiple deals and roles. Unlabeled associations create ambiguous attribution. |
| Decision | Use explicit labels such as Primary Contact, Economic Buyer, and Implementation Sponsor where relationship role changes reporting or workflow behavior. |
| Alternatives considered | Unlabeled associations; duplicate contact fields on deals; one-contact-only policy. |
| Trade-offs | Labels require governance, but retain a realistic account model and improve handoffs. |
| Business / technical impact | Requires association validation in deal and onboarding workflows. |
| Risks / review | Over-labeling. Review label taxonomy as products and motions expand. |

## ADR-006: Build Reporting from Governed Measures, Not Dashboard Requests

| Field | Decision |
| --- | --- |
| Decision number / status | ADR-006 / Accepted |
| Context and problem | Dashboards built directly from requests often disagree because definitions and source rules differ. |
| Decision | Establish metric definitions, source fields, inclusion rules, owner, and refresh expectations before publishing a dashboard. |
| Alternatives considered | Dashboard-first delivery; independent team reports; spreadsheet reconciliation. |
| Trade-offs | Initial definition work is slower, but reduces recurring debate and rework. |
| Business / technical impact | Requires metric catalog, property governance, and report QA. |
| Risks / review | Metrics become stale as process changes. Review key definitions quarterly. |

## ADR-007: Treat Automations as Versioned Business Processes

| Field | Decision |
| --- | --- |
| Decision number / status | ADR-007 / Accepted |
| Context and problem | Unowned workflows are difficult to test, debug, or safely modify. |
| Decision | Every material automation receives an owner, documented trigger and dependencies, test evidence, monitoring, and rollback plan. |
| Alternatives considered | Admin-only configuration; undocumented incremental changes; workflow exports as documentation. |
| Trade-offs | Release discipline takes time, but reduces operational risk and makes ownership durable. |
| Business / technical impact | Requires registry, release notes, exception monitoring, and change approval. |
| Risks / review | Documentation drift. Review after every material workflow change. |

**Notes and references:** ADRs are approved by the relevant business owner and technical owner. Implementation details belong in [Workflow Catalog](02-workflow-catalog.md); releases belong in [Change Log](07-change-log.md).
