---
id: "{{ID}}"
type: analysis
status: draft
origin: none
owner: "{{OWNER}}"
created: "{{DATE}}"
---

# Research — {{TITLE}}

> The ID matches the directory name in `SDD/specs/analysis-<slug>/`. Set `origin` to an ID from the PRD, the path to an initiative, a reference in the form `incident:<id>` or `none`.
> Before Gate 2, remove unused template rows and resolve any questions that block the decision.

## Question

{{QUESTION}}

Who needs the answer and which decision it will inform — {{DECISION_AND_OWNER}}.

## Requirements for the result

| ID | Outcome | Priority |
|---|---|---|
| REQ-01 | {{REQUIREMENT}} | P0 |

## Source data

| Source and period | Resource | Permitted access |
|---|---|---|
| {{SOURCE}} | {{RESOURCE}} | {{ACCESS}} |

## Deliverables

Prepare `SDD/specs/{{ID}}/report.md` with the answer, evidence, limitations and recommendations. Next decision or document — {{DELIVERABLE}}.

## Acceptance scenario

Given {{PRECONDITION}}, when {{ACTION}}, then {{RESULT}}.

## Out of scope

{{OUT_OF_SCOPE_1}}

## Open questions

| ID | Question | Owner | Due date | Status |
|---|---|---|---|---|
| OQ-01 | {{QUESTION}} | {{OWNER}} | {{DEADLINE}} | open |

## DONE

- [ ] The report links conclusions to sources. The sufficiency criterion has been checked.
- [ ] The record includes data limitations, uncertainty and the next decision.
- [ ] `journal.md` records the check results and full commit hash. The `analysis` criteria in `SDD/specs/definition-of-done.md` are met.
