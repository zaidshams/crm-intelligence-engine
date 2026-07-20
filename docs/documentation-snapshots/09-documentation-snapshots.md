# Documentation Snapshots

## Reusable Snapshot Structure

Every material CRM capability should be captured using the following sections: **Workflow Name, Business Problem, Objective, Business Context, Trigger, Workflow Logic, Business Rules, Dependencies, Objects, Properties, Automation, Validation, Reporting, Success Metrics, Edge Cases, Known Limitations, Future Improvements, Owner, Version, and Last Updated.** The structure ensures that business and technical context remain connected through change.

## Completed Example: Qualified Lead Assignment

| Section | Documentation snapshot |
| --- | --- |
| Workflow Name | Qualified Lead Assignment |
| Business Problem | Valid inbound demand can remain unowned or be routed without account context, causing missed response commitments. |
| Objective | Assign a qualified lead to the appropriate accountable owner within the agreed service level. |
| Business Context | Sales needs speed; customers need continuity when they already have an account relationship. |
| Trigger / Logic | Qualification becomes Qualified; preserve existing account owner, otherwise apply routing segment, territory, and capacity rules; create task and timestamp. |
| Business Rules | Never overwrite an open-deal owner; unmatched leads go to escalation; inactive users cannot receive assignment. |
| Dependencies | Ownership matrix, active-user status, account associations, routing segment. |
| Objects / Properties | Contact, Company, Deal; `lead_qualification_status`, `routing_segment`, `owner_assignment_date`. |
| Automation / Validation | AUT-03; verify required routing data and record assignment outcome. |
| Reporting / Metrics | Time to assignment, unowned rate, reassignment rate, conversion by route. |
| Edge Cases | Existing customer, competing owners, missing region, duplicate contact. |
| Limitations / Future | Baseline rules do not model live capacity; future model will add controlled capacity signals. |
| Owner / Version / Last Updated | RevOps / v1.0.0 / 2026-07-21 |

## Completed Example: Closed-Won Customer Handoff

| Section | Documentation snapshot |
| --- | --- |
| Workflow Name | Closed-Won Customer Onboarding Handoff |
| Business Problem | Customer Success can inherit incomplete commercial context, slowing kickoff and weakening customer trust. |
| Objective | Create an accountable onboarding record with validated deal context immediately after a closed-won outcome. |
| Business Context | The commercial sale is complete, but the customer relationship now depends on a smooth delivery transition. |
| Trigger / Logic | Deal becomes Closed Won; validate associations and scope; create onboarding ticket and notify the Customer Success owner; otherwise create a Sales remediation task. |
| Business Rules | Company, primary contact, product scope, start date, and commercial owner are required; no duplicate onboarding ticket for the same deal. |
| Dependencies | Deal property quality, product taxonomy, Customer Success ownership and ticket configuration. |
| Objects / Properties | Deal, Company, Contact, Ticket; `onboarding_readiness`, deal source, close date, products. |
| Automation / Validation | AUT-05; block handoff when required commercial details are absent. |
| Reporting / Metrics | Handoff completeness, time to kickoff, onboarding duration, remediation volume. |
| Edge Cases | Multi-product deal, amended contract, reassigned account owner, closed-won reversal. |
| Limitations / Future | Does not yet include product telemetry or implementation milestones; connect these when data governance is ready. |
| Owner / Version / Last Updated | Sales Operations and Customer Success / v1.0.0 / 2026-07-21 |

**Notes:** For a new snapshot, copy the reusable section structure, complete every field with evidence from discovery and testing, and link it to the relevant [workflow](02-workflow-catalog.md), [property](03-property-dictionary.md), [ADR](06-architecture-decisions.md), and release entry.
