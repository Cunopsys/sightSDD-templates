---
id: "{{ID}}"
type: infra
status: draft
origin: none
owner: "{{OWNER}}"
created: "{{DATE}}"
---

# Infrastructure change — {{TITLE}}

> The ID matches the directory name in `SDD/specs/infra-<slug>/`. Set `origin` to an ID from the PRD, the path to an initiative, a reference in the form `incident:<id>` or `none`.
> Before Gate 2, remove unused template rows and resolve any questions that block the decision.

## Goal

{{GOAL}}

## Requirements

| ID | Outcome | Priority |
|---|---|---|
| REQ-01 | {{REQUIREMENT}} | P0 |
| REQ-02 | Recovery to the original state within the agreed time has been verified | P0 |

## Targets and commitments

| Availability or quality metric | Current value | Target | Measurement window |
|---|---|---|---|
| {{SLO_METRIC}} | {{CURRENT}} | {{TARGET}} | {{MEASUREMENT_WINDOW}} |

## Affected systems

| System | Environment | Impact | Permitted downtime and maintenance window |
|---|---|---|---|
| {{SYSTEM}} | {{ENV}} | {{IMPACT}} | {{WINDOW}} |

## Out of scope

{{OUT_OF_SCOPE_1}}

## Open questions

| ID | Question | Owner | Due date | Status |
|---|---|---|---|---|
| OQ-01 | {{QUESTION}} | {{OWNER}} | {{DEADLINE}} | open |

## DONE

- [ ] The results of the trial deployment and rollback rehearsal are on file.
- [ ] The change meets the agreed targets. Alerts and the on-call runbook have been checked.
- [ ] `journal.md` records the check results and full commit hash. The `infra` criteria in `SDD/specs/definition-of-done.md` are met.
