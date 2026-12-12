---
id: "{{ID}}"
doc: plan
status: draft
resources: []
---

# Plan — {{TITLE}}

> In `resources`, list the affected `kind:name` IDs from `SDD/specs/resources.md`. Explain why if the list is empty. Prepare `tasks.md` before Gate 3.

## Target architecture

{{TARGET_ARCHITECTURE}}

Show components, contracts and data flows. Identify where backward compatibility is required.

## Decisions

| Decision | Record of alternatives and consequences | How to assess NFR-01 |
|---|---|---|
| {{DECISION}} | `SDD/adr/{{ADR_FILE}}.md` | {{CHECK}} |

## Registry changes

Propose changes to `SDD/specs/resources.md` alongside the decision. Obtain approval under the registry rules before using any new IDs.

| Resource | What to add, change or mark as deprecated | Depends on |
|---|---|---|
| {{RESOURCE}} | {{CHANGE}} | {{DEPS}} |

## Impact

Use the registry to trace dependencies in both directions. Check the result against `SDD/specs/INDEX.md`, active tasks and journals. List the owners, who needs to receive the decision and the step by which each person needs it.

{{IMPACT}}

## Migration

| Step | Affected specifications | Dependencies | Check | Rollback point |
|---|---|---|---|---|
| {{STEP}} | {{SPECS}} | {{DEPENDENCY_1}} | {{CHECK}} | {{ROLLBACK_POINT}} |
