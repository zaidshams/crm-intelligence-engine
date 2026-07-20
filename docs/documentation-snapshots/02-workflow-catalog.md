# Workflow Catalog

## Registry Context

This catalog records the production workflow patterns that protect data quality and coordinate the customer lifecycle. Each workflow has a named business owner, a technical owner, measurable outcome, and review path. Workflows operate on controlled properties defined in the [Property Dictionary](03-property-dictionary.md) and association rules in [Object Relationships](04-object-relationships.md).

| ID | Workflow | Business goal | Primary objects | KPI | Status |
| --- | --- | --- | --- | --- | --- |
| WF-01 | Spam Prevention | Keep harmful or low-quality submissions out of active queues | Contact | False-positive rate | Planned baseline |
| WF-02 | Lead Qualification | Establish actionable qualification outcomes | Contact, Company | Qualification rate | Planned baseline |
| WF-03 | Lead Assignment | Assign valid leads within SLA | Contact, Company | Time to assignment | Planned baseline |
| WF-04 | Lifecycle Progression | Keep lifecycle state credible | Contact, Company, Deal | Stage conversion | Planned baseline |
| WF-05 | Customer Onboarding | Create a complete closed-won handoff | Deal, Company, Ticket | Handoff completeness | Planned baseline |
| WF-06 | Deal Creation | Standardize opportunity creation and context | Deal, Contact, Company | Deal completeness | Planned baseline |
| WF-07 | Re-engagement | Revisit qualified but inactive demand responsibly | Contact, Company | Re-engagement conversion | Planned baseline |

## WF-01: Spam Prevention

**Business goal and problem:** Protect sales capacity and reporting quality from bot submissions, suspicious domains, and incomplete records without silently discarding potentially valid demand. **Trigger:** approved inbound form submission. **Entry criteria:** a new or updated contact has a submission event. **Connected objects and properties:** Contact; `spam_review_status`, `lead_source_detail`, consent fields, email domain, and form metadata.

```mermaid
flowchart TD
    A[Form submission] --> B{Consent, required fields, spam signals}
    B -->|Clear| C[Set status Cleared]
    B -->|Uncertain| D[Create review task]
    B -->|High risk| E[Set status Rejected and suppress routing]
    D --> F[Administrator decision]
    F --> C
```

**Logic and exit:** Validate consent and required fields, apply known spam and duplicate checks, then clear, review, or reject. Cleared contacts continue to qualification; reviewed contacts require an accountable decision. **Dependencies and notifications:** form governance, suppression list, administrator review queue; notify Marketing Operations only for review exceptions. **Risks and failure scenarios:** overly aggressive rules suppress real demand; vendor signals become stale; reviewers do not respond. **Monitoring and KPIs:** review volume, time to decision, rejection reasons, and false positives. **Best practices:** retain the decision reason and test rules against a representative sample. **Future improvement:** use explainable scoring with human approval for borderline cases. See [Automation Registry](05-automation-registry.md).

## WF-02: Lead Qualification

**Business goal and problem:** Convert raw inbound interest into a consistent, reportable qualification outcome. **Trigger:** spam status becomes Cleared or a sales development representative completes review. **Entry:** contact has consent, a contact method, and a valid source. **Properties:** `lead_qualification_status`, `lifecycle_stage`, `routing_segment`, qualification reason.

```mermaid
flowchart LR
    A[Cleared lead] --> B[Evaluate fit and intent]
    B --> C{Outcome}
    C -->|Qualified| D[Set Qualified Lead]
    C -->|Nurture| E[Set Nurture path]
    C -->|Disqualified| F[Record reason]
```

**Logic and exit:** Evaluate explicit business rules such as segment, role, geography, stated need, and engagement. A Qualified Lead is ready for assignment; Nurture retains consented contacts for an appropriate program; Disqualified requires a reason. **Dependencies:** approved qualification rubric and source data. **Risk:** teams use status as a subjective opinion. **Monitoring/KPIs:** qualification rate, reason distribution, time to qualification, and later opportunity conversion. **Common mistake:** using lifecycle stage instead of qualification status. **Future:** introduce score recommendations but retain reviewer accountability.

## WF-03: Lead Assignment

**Business goal and problem:** Ensure a valid lead reaches an accountable owner promptly and fairly. **Trigger:** qualification becomes Qualified. **Entry:** a contact has `routing_segment`, region, and no conflicting owner or open opportunity. **Automation:** select owner or queue by territory, segment, capacity, and account relationship.

```mermaid
flowchart TD
    A[Qualified lead] --> B{Existing account or deal?}
    B -->|Yes| C[Route to account owner]
    B -->|No| D[Apply territory and capacity rules]
    D --> E[Assign owner and task]
    E --> F[Stamp assignment date]
    D -->|No match| G[Escalation queue]
```

**Exit and controls:** assignment, task, timestamp, and notification are created, or an escalation queue receives the record. **Dependencies:** ownership matrix and active-user availability. **Failure scenarios:** missing region, inactive owner, competing association, or queue backlog. **Monitoring/KPIs:** unowned leads, assignment SLA, reassignment rate, and conversion by route. **Best practice:** do not overwrite an active account owner without an explicit rule. **Future:** capacity-aware routing with manager-approved exceptions.

## WF-04: Lifecycle Progression

**Business goal and problem:** Make lifecycle reporting reflect real customer progress. **Trigger:** approved events including qualification, opportunity creation, closed-won deal, or customer activation. **Entry:** event has a related, valid record. **Logic:** progression is forward-only except for approved correction workflows.

```mermaid
flowchart LR
    A[Visitor] --> B[Lead]
    B --> C[Qualified Lead]
    C --> D[Opportunity]
    D --> E[Customer]
    E --> F[Expansion or Renewal]
```

**Dependencies:** governed definitions and associations. **Risk:** allowing disconnected teams to move stages manually without evidence. **Monitoring/KPIs:** stage movement, conversion, date completeness, and correction volume. **Best practice:** store event dates separately from the current lifecycle value. **Future:** lifecycle audit trail and exception dashboard.

## WF-05: Customer Onboarding

**Business goal and problem:** Provide Customer Success with a complete, timely commercial handoff after a closed-won deal. **Trigger:** deal becomes Closed Won. **Entry:** deal is associated to company and primary contact with owner, products, start date, and commercial scope.

```mermaid
flowchart TD
    A[Deal Closed Won] --> B{Handoff complete?}
    B -->|Yes| C[Create onboarding ticket]
    C --> D[Assign CS owner]
    D --> E[Notify stakeholders]
    B -->|No| F[Create remediation task for sales]
```

**Exit:** onboarding ticket and named owner exist, or Sales owns remediation. **Dependencies:** deal field validation, product taxonomy, customer-success capacity. **Failure scenarios:** missing scope, duplicate tickets, or premature lifecycle update. **Monitoring/KPIs:** handoff completeness, time to kickoff, onboarding duration. **Future:** connect product activation and implementation milestones to customer health.

## WF-06: Deal Creation

**Business goal and problem:** Create opportunities only when a commercial evaluation is defined and traceable. **Trigger:** sales-qualified action or accepted deal request. **Entry:** company, primary contact, owner, amount logic, close-date policy, and source are available.

```mermaid
flowchart LR
    A[Sales-qualified action] --> B{Minimum deal context present?}
    B -->|Yes| C[Create deal]
    C --> D[Associate company and contacts]
    D --> E[Set stage and source]
    B -->|No| F[Request missing information]
```

**Exit:** a complete deal is created and associated, or the requester resolves missing context. **Risks:** duplicate deals, pipeline inflation, and wrong association labels. **Monitoring/KPIs:** deal completeness, duplicate rate, time from qualification to pipeline. **Best practice:** do not auto-create a deal from every form fill. **Future:** guided deal creation with duplicate detection.

## WF-07: Re-engagement

**Business goal and problem:** Revisit qualified demand that became inactive without creating duplicate outreach or ignoring consent. **Trigger:** no meaningful activity for an approved interval. **Entry:** consent is valid, there is no open deal or active customer-support exclusion, and prior outcome is eligible.

```mermaid
flowchart TD
    A[Eligible inactive lead] --> B{Consent and exclusions valid?}
    B -->|Yes| C[Enroll in re-engagement]
    C --> D{New engagement?}
    D -->|Yes| E[Return to qualification]
    D -->|No| F[End sequence and record outcome]
    B -->|No| G[Do not contact]
```

**Monitoring/KPIs:** enrollment, reply, conversion, opt-out, and duplicate-enrollment rates. **Common mistake:** re-enrolling contacts without checking active opportunities. **Future:** adapt cadence by segment and verified engagement preference. Related documentation: [Property Dictionary](03-property-dictionary.md), [Architecture Decisions](06-architecture-decisions.md).
