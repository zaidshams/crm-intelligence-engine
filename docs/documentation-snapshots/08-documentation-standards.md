# Documentation Standards

## Writing and Formatting Standards

Write for an operator who must make a correct decision, not for a reader who only needs a description. Begin with context and business purpose, then explain technical behavior, owner, dependencies, risks, monitoring, and related pages. Use short paragraphs, descriptive headings, controlled terms, tables for comparison, and Mermaid diagrams when a relationship or sequence is easier to understand visually.

| Area | Standard | Good example | Poor example |
| --- | --- | --- | --- |
| Title | Name the business capability | `Lead Assignment Workflow` | `Workflow Stuff` |
| Property reference | Use display and internal name on first reference | Lead Qualification Status (`lead_qualification_status`) | `qualification field` |
| Ownership | Identify business and technical accountability | RevOps owner; CRM admin maintainer | `Team owns it` |
| Diagram | State intent and show exception path | routing with escalation queue | a diagram with unlabeled arrows |
| Version note | Describe the change and impact | v1.0 adds closed-won handoff | `updated docs` |

## Naming, Markdown, and Diagram Conventions

- Use title case for page and workflow names; use lowercase hyphenated filenames with a numeric prefix for ordered documentation.
- Use `##` for major sections and `###` for supporting sections; do not skip heading levels.
- Use fenced `mermaid` blocks only for diagrams that add clarity; label decisions and exception paths.
- Link related documents using relative Markdown links.
- Use tables for property definitions, decision alternatives, ownership, and release history.
- Do not use marketing language, unexplained acronyms, screenshots as the only source of truth, or generic “TBD” placeholders.

## Review Process and Ownership

| Change type | Reviewer | Required evidence | Cadence |
| --- | --- | --- | --- |
| Workflow logic | Business owner and CRM administrator | test cases and exception path | before release |
| Property change | Data owner and integration owner | dependency assessment | before build |
| Reporting metric | Metric owner and RevOps | definition and sample validation | before publish |
| Documentation-only update | Page owner | link and accuracy check | monthly or as changed |

## Quality Checklist

- [ ] The page states business context, objective, and accountable owner.
- [ ] Technical behavior, dependencies, and affected objects/properties are explicit.
- [ ] Risks, failure scenarios, monitoring, and future considerations are recorded.
- [ ] Examples are realistic and do not expose customer data.
- [ ] Related workflows, ADRs, properties, and reports are linked.
- [ ] The page is accurate to the current release and has an appropriate review date.

## Common Mistakes and Notes

Poor documentation repeats configuration labels without explaining the decision, omits fallback behavior, relies on one person’s memory, or leaves an outdated diagram attached to a changed process. Good documentation lets a new administrator understand what must not change and why. See [Overview](01-overview.md) and use the [Documentation Snapshot](09-documentation-snapshots.md) when documenting a new capability.
