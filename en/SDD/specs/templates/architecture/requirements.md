---
id: "{{ID}}"
type: arch
status: draft
origin: none
owner: "{{OWNER}}"
created: "{{DATE}}"
---

# Architecture decision — {{TITLE}}

> The ID matches the directory name in `SDD/specs/arch-<slug>/`. Set `origin` to an ID from the PRD, the path to an initiative, a reference in the form `incident:<id>` or `none`.
> Before Gate 2, remove unused template rows and resolve any questions that block the decision.

## Reason for the change

{{DRIVER}}

Explain how the change relates to a project goal, increased load, a constraint or an incident.

## Requirements for the decision

| ID | Outcome | Priority |
|---|---|---|
| REQ-01 | {{REQUIREMENT}} | P0 |

## Quality criteria

| ID | Attribute | Metric and measurement conditions | Target |
|---|---|---|---|
| NFR-01 | {{ATTRIBUTE}} | {{METRIC}} | {{TARGET}} |

## Scope of changes

- Affected components, contracts and data stores — {{RESOURCE_SCOPE}}.
- What will remain unchanged — {{OUT_OF_SCOPE_1}}.

## Open questions

| ID | Question | Owner | Due date | Status |
|---|---|---|---|---|
| OQ-01 | {{QUESTION}} | {{OWNER}} | {{DEADLINE}} | open |

## DONE

- [ ] The alternatives have been compared against NFR-01 and the ADRs for key decisions have been accepted.
- [ ] The registry, dependencies and migration plan have been cross-checked. The owners of affected work have received the decisions.
- [ ] `journal.md` records the check results and full commit hash. The `arch` criteria in `SDD/specs/definition-of-done.md` are met.
