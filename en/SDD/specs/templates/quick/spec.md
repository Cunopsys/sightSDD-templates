---
id: "{{ID}}"
type: quick
status: draft
origin: none
resources: []
owner: "{{OWNER}}"
created: "{{DATE}}"
---

# Quick change — {{TITLE}}

> The ID matches the directory name in `SDD/specs/quick-<slug>/`. Set `origin` to an ID from the PRD, the path to an initiative, a reference in the form `incident:<id>` or `none`.
> List active IDs from `SDD/specs/resources.md` in `resources`. No separate plan or task list is needed.

## Goal and context

{{GOAL}}

{{CONTEXT}}

## Requirements

| ID | Outcome | Priority |
|---|---|---|
| REQ-01 | {{REQUIREMENT_1}} | P0 |

## Scope and errors

- What to leave unchanged — {{DO_NOT_1}}.
- Error case and expected response — {{ERROR_CASE}}, {{BEHAVIOR}}.

## Verification

Given {{PRECONDITION}}, when {{ACTION}}, then {{RESULT}}.

After Gate 2, a human names the assignee in `journal.md`. For changes to rules or state, attach an independent review and the mutation test result. If the change introduces new dependencies, requires an architecture decision or affects a live system, stop and obtain approval for a full specification.

## DONE

- [ ] The observed result confirms REQ-01.
- [ ] Error handling has been tested. The change stayed within scope.
- [ ] `journal.md` records the verification method, actual result and full SHA of the tested commit.
