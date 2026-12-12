---
id: "{{ID}}"
doc: plan
status: draft
resources: []
---

# Plan — {{TITLE}}

> In `resources`, list the affected `kind:name` IDs from `SDD/specs/resources.md`. Explain why if the list is empty. Prepare `tasks.md` before Gate 3.

## Method

Describe the data collection and comparison method, sample size and stopping condition for the study.

{{METHOD}}

## Hypotheses

| Hypothesis | Test | What result would disprove it |
|---|---|---|
| {{HYPOTHESIS}} | {{CHECK}} | {{CRITERION}} |

## Data and access

| Resource | Data needed | Permission, anonymization and retention period |
|---|---|---|
| {{RESOURCE}} | {{WHAT}} | {{LIMITS}} |

## Handoff

- Verifiable sources and how to reproduce the analysis — {{REPRODUCTION}}.
- Report recipient and next steps — {{NEXT_DECISION}}.
- Dependency on other work — {{DEPENDENCY_1}}.

Propose any PRD change separately following `SDD/prd/prompts/amend.md`. If needed, prepare an initiative charter or an answer to an open question.
