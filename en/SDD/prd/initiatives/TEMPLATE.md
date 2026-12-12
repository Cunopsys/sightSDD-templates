---
id: "init-{{SLUG}}"
status: draft
owner: "{{OWNER}}"
created: "{{DATE}}"
---

# Initiative charter — {{TITLE}}

Create `SDD/prd/initiatives/<slug>.md` for work spanning multiple specifications or changing the product's goals, audience or scope. A single specification within the approved PRD needs no charter.

## Problem and rationale

{{WHY}}

Describe the evidence, who will benefit and why it is time to act.

## Links to the core PRD

Refer to active entries in `SDD/prd/core.md`. If new entries are needed, get approval for a [core PRD amendment](../prompts/amend.md) first.

| Area | PRD ID | Expected effect and time frame |
|---|---|---|
| Metric | {{KPI_ID}} | {{EFFECT}} |
| Users | {{PERSONA_ID}} | {{BENEFIT}} |

## Scope

| In scope | Out of scope |
|---|---|
| {{IN}} | {{OUT}} |

## Specifications and dependencies

| ID or working title | Coverage | Depends on |
|---|---|---|
| {{SPEC}} | {{WHAT}} | {{DEPS}} |

Set `origin` in each child specification to the path of this charter. Track current statuses in the [specification index](../../specs/INDEX.md).

## Initiative risks

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| {{RISK}} | {{PROBABILITY}} | {{IMPACT}} | {{MITIGATION}} |

## Open questions

| ID | Question | Owner | Deadline | Status |
|---|---|---|---|---|
| OQ-01 | {{QUESTION}} | {{OWNER}} | {{DEADLINE}} | open |
