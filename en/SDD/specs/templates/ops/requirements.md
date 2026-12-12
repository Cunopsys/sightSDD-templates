---
id: "{{ID}}"
type: ops
status: draft
origin: "incident:{{INCIDENT}}"
owner: "{{OWNER}}"
created: "{{DATE}}"
---

# Operation on a live system — {{TITLE}}

> The ID matches the directory name in `SDD/specs/ops-<slug>/`. For a planned operation unrelated to an incident, use `origin: none`.
> Before Gate 2, remove unused template rows and resolve any questions that block the decision.

## Reason for the operation

{{TRIGGER}}

Identify who made the request and when. For an incident, record its severity and the observed symptoms.

## Requirements

| ID | Outcome | Priority |
|---|---|---|
| REQ-01 | {{REQUIREMENT}} | P0 |

## Affected systems

| System | Environment | Impact |
|---|---|---|
| {{SYSTEM}} | {{ENV}} | {{IMPACT}} |

## Scope and safety

- Maximum permitted impact — {{BLAST_RADIUS}}.
- Stop and escalation conditions — {{STOP_CONDITIONS}}.
- Measurable evidence of recovery or achievement of the goal — {{RECOVERY_CHECK}}.
- Actions outside the agreed scope — {{OUT_OF_SCOPE_1}}.

## Open questions

| ID | Question | Owner | Due date | Status |
|---|---|---|---|---|
| OQ-01 | {{QUESTION}} | {{OWNER}} | {{DEADLINE}} | open |

## DONE

- [ ] Verification confirms recovery or the planned result.
- [ ] The journal records the steps and approvals. For an incident, the postmortem and follow-up actions are documented.
- [ ] `journal.md` records the check results and full commit hash. The `ops` criteria in `SDD/specs/definition-of-done.md` are met.
