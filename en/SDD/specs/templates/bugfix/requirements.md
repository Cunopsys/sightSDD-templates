---
id: "{{ID}}"
type: fix
status: draft
origin: none
owner: "{{OWNER}}"
created: "{{DATE}}"
---

# Bug fix — {{TITLE}}

> The ID matches the directory name in `SDD/specs/fix-<slug>/`. Set `origin` to an ID from the PRD, the path to an initiative, a reference in the form `incident:<id>` or `none`.
> Before Gate 2, remove unused template rows and resolve any questions that block the decision.

## Observed behavior

{{OBSERVED}}

Include sample input and a sanitized output excerpt or a link to the incident. Versions and environments — {{AFFECTED}}. Reproduction frequency — {{FREQUENCY}}.

## Expected behavior

{{EXPECTED}}

## Steps to reproduce

1. {{STEP_1}}
2. {{STEP_2}}

## Root cause

Before seeking approval for the fix, explain what causes the failure and how you verified it.

{{ROOT_CAUSE}}

## Requirements

| ID | Outcome | Priority |
|---|---|---|
| REQ-01 | {{FIX_REQUIREMENT}} | P0 |
| REQ-02 | The same test exposes the defect on the original revision and passes after the fix | P0 |

## Impact and prevention

- What else might change — {{AFFECTED_AREA}}.
- Why previous checks missed the defect — {{MISSED_BECAUSE}}.
- How to detect a recurrence — {{PREVENTION}}.

## Open questions

| ID | Question | Owner | Due date | Status |
|---|---|---|---|---|
| OQ-01 | {{QUESTION}} | {{OWNER}} | {{DEADLINE}} | open |

## DONE

- [ ] Both results of the REQ-02 test are on file with their inputs and revisions.
- [ ] The corrected scenario and related scenarios have been tested. The record explains how to prevent recurrence.
- [ ] `journal.md` records the check results and full commit hash. The `fix` criteria in `SDD/specs/definition-of-done.md` are met.
