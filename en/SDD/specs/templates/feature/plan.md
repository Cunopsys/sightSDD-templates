---
id: "{{ID}}"
doc: plan
status: draft
resources: []
---

# Plan — {{TITLE}}

> In `resources`, list the affected `kind:name` IDs from `SDD/specs/resources.md`. Explain why if the list is empty. Prepare `tasks.md` before Gate 3.

## Implementation approach

{{APPROACH}}

| Significant decision | Rationale and alternatives |
|---|---|
| {{DECISION}} | `SDD/adr/{{YYYYMMDD}}-{{SLUG}}.md` |

## Data and interfaces

- Data model — {{DATA_MODEL}}.
- Public operations, errors and compatibility — {{API_DESIGN}}.
- Dependencies and conditions for their availability — {{DEPENDENCY_1}}.

## Checks

- Unit test scenarios — {{UNIT_SCOPE}}.
- Component interactions — {{INTEGRATION_SCOPE}}.
- For each REQ, specify at least one check and its expected result.

## Observability

| Metric | Type | Alert threshold |
|---|---|---|
| {{METRIC}} | {{METRIC_TYPE}} | {{THRESHOLD}} |

## Rollback

Describe what to do when the threshold is exceeded or explain why a separate rollback is unnecessary.

- Trigger — {{ROLLBACK_TRIGGER}}.
- Steps and recovery check — {{ROLLBACK_STEPS}}.
