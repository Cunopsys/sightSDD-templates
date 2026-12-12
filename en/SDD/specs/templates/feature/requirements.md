---
id: "{{ID}}"
type: feat
status: draft
origin: none
owner: "{{OWNER}}"
created: "{{DATE}}"
---

# New feature — {{TITLE}}

> The ID matches the directory name in `SDD/specs/feat-<slug>/`. Set `origin` to an ID from the PRD, the path to an initiative, a reference in the form `incident:<id>` or `none`.
> Before Gate 2, remove unused template rows and resolve any questions that block the decision.

## Problem

{{PROBLEM}}

## User story US-01

As {{ROLE}}, I want {{CAPABILITY}} so that {{BENEFIT}}.

- Given {{PRECONDITION}}, when {{ACTION}}, then {{RESULT}}.
- Given {{ERROR_PRECONDITION}}, when {{ACTION}}, then {{ERROR_RESULT}}.

## Requirements

Keep requirement numbers unchanged when editing. To reference a requirement from another specification, use `<type>-<slug>#REQ-01`.

| ID | Requirement | Priority | User story |
|---|---|---|---|
| REQ-01 | {{REQUIREMENT}} | P0 | US-01 |

## Measurable constraints

| ID | Metric | Workload and window | Target with unit |
|---|---|---|---|
| NFR-01 | {{METRIC}} | {{WORKLOAD}} | {{TARGET}} |

## Edge cases

| Case | Expected behavior | Priority |
|---|---|---|
| {{EDGE_CASE}} | {{BEHAVIOR}} | P1 |

## Out of scope

{{OUT_OF_SCOPE_1}}

## Open questions

| ID | Question | Owner | Due date | Status |
|---|---|---|---|---|
| OQ-01 | {{QUESTION}} | {{OWNER}} | {{DEADLINE}} | open |

## DONE

- [ ] Both the success and failure scenarios for US-01 have been verified. The edge case has been tested.
- [ ] The measured value for NFR-01 is within the agreed limit.
- [ ] `journal.md` records the check results and full commit hash. The `feat` criteria in `SDD/specs/definition-of-done.md` are met.
