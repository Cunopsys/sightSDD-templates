---
id: "{{ID}}"
doc: plan
status: draft
resources: []
---

# Plan — {{TITLE}}

> In `resources`, list the affected `kind:name` IDs from `SDD/specs/resources.md`. Explain why if the list is empty. Prepare `tasks.md` before Gate 3.

## Approach

Include `env:name` in the resources. Describe the configuration, deployment method and migration sequence. Add an ADR for any significant choice.

{{APPROACH}}

## Migration stages

| Step | Environment | Action | Expected result and check | Rollback |
|---|---|---|---|---|
| 1 | {{ENV}} | {{ACTION}} | {{CHECK}} | {{ROLLBACK_POINT}} |

Before applying the change in production, obtain separate human approval for the agreed revision and maintenance window. Record the approval link and the results of each step in `journal.md`.

## Recovery

- When to stop — {{ROLLBACK_TRIGGER}}.
- Actions and person responsible — {{ROLLBACK_FULL}}.
- Post-rollback check and time limit — {{ROLLBACK_VERIFY}}.
- How and where to rehearse the rollback — {{REHEARSAL}}.

## Observability

| Metric | Alert threshold | Where to monitor it | Who responds |
|---|---|---|---|
| {{METRIC}} | {{THRESHOLD}} | {{DASHBOARD}} | {{RESPONDER}} |

## On-call runbook

Explain where to find logs, when to restart, how to verify the result and whom to contact for escalation. Omit secret values.

{{RUNBOOK}}
