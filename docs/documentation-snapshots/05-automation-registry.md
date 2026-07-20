# Automation Registry and Governance

## Governance Context

Automations are controlled business processes implemented in CRM. Every automation needs a business owner, a technical owner, test evidence, monitoring, and a rollback path. The workflow catalog describes the operating behavior; this registry defines the administration controls required to run that behavior safely.

| Automation | Purpose / Trigger | Conditions and Actions | Dependencies / Fallback | Owner / Status |
| --- | --- | --- | --- | --- |
| AUT-01 Spam Screening | Protect queues on form submission | Evaluate consent, required fields, spam signals; clear, review, or reject | Form metadata and suppression lists; review queue if uncertain | Marketing Ops / Baseline |
| AUT-02 Qualification Update | Make qualification reportable | Evaluate rubric; set status, reason, and route eligibility | Approved rubric; manual review if evidence is incomplete | Sales Development / Baseline |
| AUT-03 Assignment | Meet response-time commitment | Apply account, territory, segment, and capacity routing; create task | Ownership table; escalation queue if no match | RevOps / Baseline |
| AUT-04 Lifecycle Progression | Maintain credible lifecycle state | Advance only on approved event; stamp event date | Valid association; correction request if evidence conflicts | RevOps / Baseline |
| AUT-05 Closed-Won Handoff | Start onboarding with context | Validate deal; create ticket; notify Customer Success | Product taxonomy; remediation task for missing fields | Sales Ops / Baseline |
| AUT-06 Deal Quality Gate | Protect pipeline reporting | Validate context; associate records; record creation source | Duplicate check; request completion if blocked | Sales Ops / Baseline |
| AUT-07 Re-engagement | Revisit inactive eligible demand | Verify consent/exclusions; enroll; return engagement to qualification | Subscription and deal status; suppress if ineligible | Marketing Ops / Baseline |

## Required Automation Record

Each automation record must include purpose, business context, trigger, conditions, actions, dependencies, fallback behavior, error handling, testing, monitoring, version history, owner, status, and future improvements. The registry table supplies the current operating summary; the [Workflow Catalog](02-workflow-catalog.md) holds each process’s detailed logic.

## Testing Checklist

- Test positive, negative, and boundary conditions with representative records.
- Confirm required associations, ownership, timestamps, and notifications.
- Verify re-enrollment and duplicate-prevention behavior.
- Confirm that a missing dependency fails safely and creates a visible exception.
- Validate reporting outputs after the automation acts.
- Capture test date, tester, result, and approved release decision.

## Rollback and Error Handling

Rollback is designed before release. Low-risk changes may be disabled and reverted to a prior version; high-impact changes require an exception queue, a data remediation plan, and stakeholder communication. Errors should create a traceable task or alert—not silently fail or repeatedly retry against a bad record. Automated updates must preserve source information where a human review may later be required.

## Monitoring and Version History

| Review item | Cadence | Evidence | Escalation |
| --- | --- | --- | --- |
| Enrollment and completion | Weekly | workflow activity and KPI trend | Technical owner |
| Exceptions and errors | Daily for new releases; weekly thereafter | exception queue | Business owner |
| Conversion and SLA impact | Monthly | governed dashboard | RevOps leader |
| Version review | At every material change | change log and test record | Change approver |

Common failures include automations with no owner, hidden loops, hard-coded user assignments, and notifications without a response expectation. Future improvements include a release register, automated regression tests, and dependency mapping. See [Documentation Standards](08-documentation-standards.md) and [Change Log](07-change-log.md).
