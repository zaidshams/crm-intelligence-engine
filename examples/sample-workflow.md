# Sample Workflow: Inbound Lead Qualification and Routing

## Purpose

Convert qualified inbound interest into a timely, accountable sales follow-up while preserving a review path for incomplete, duplicate, or suspicious submissions.

## Trigger

A contact submits an approved inbound form.

## Required Inputs

- Contact name, business email, company, and country or region.
- Form source, campaign attribution, and consent status.
- Qualification inputs appropriate to the offer, such as company size, role, or stated need.

## Workflow Logic

1. Create or update the contact and associate the available company record.
2. Check consent, suppression status, required fields, duplicate indicators, and spam signals.
3. Route suspicious or incomplete records to a monitored review queue and record the reason.
4. For valid records, assign a segment and lifecycle stage based on the documented qualification model.
5. Use territory, segment, and capacity rules to assign an owner or team queue.
6. Create a follow-up task with a defined due time and notify the assignee.
7. Record the assignment timestamp and workflow outcome for reporting.

## Controls

- Re-enrollment occurs only when a new qualifying form submission is received.
- Existing customers and open opportunities follow a separate ownership path.
- Assignment failures generate an administrator alert rather than leaving the record unowned.
- A weekly review checks response time, exception volume, and downstream conversion.

## Success Measures

The workflow is successful when valid leads receive an owner within the agreed service level, exceptions are visible and resolved, and conversion reporting can explain outcomes by source, segment, and assignment path.
