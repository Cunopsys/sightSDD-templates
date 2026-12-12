---
id: "{{ID}}"
doc: plan
status: draft
resources: []
---

# Plan — {{TITLE}}

> In `resources`, list the affected `kind:name` IDs from `SDD/specs/resources.md`. Explain why if the list is empty. Prepare `tasks.md` before Gate 3.

## Procedure

Include the `system:name` and `env:name` IDs in the resources. Assign each step one risk class. Use `read` for read-only access, `side_effect` for state changes and `side_effect_prod` for changes in production.

| Step | Action | Check | Risk class | Compensation or rollback |
|---|---|---|---|---|
| 1 | {{READ_ACTION}} | {{CHECK}} | read | No state change |
| 2 | {{CHANGE_ACTION}} | {{CHECK_2}} | side_effect_prod | {{COMPENSATION}} |

## Approvals and stop conditions

- Who approves the state change before the step begins — {{APPROVER}}.
- When the metrics require a stop and who decides how to proceed — {{STOP_AND_ESCALATE}}.

In `journal.md`, record the time, assignee, approval link, command or action performed and verification result. Remove sensitive information from attachments before saving them.

## Communication

Who to notify before work begins, when conditions change and after completion — {{STAKEHOLDERS}}.

## After the operation

Specify the recovery check, monitoring period and person responsible. For an incident, write a postmortem, open a separate specification for the root cause fix and record the lesson.

{{POST_ACTION}}
