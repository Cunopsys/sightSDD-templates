---
id: "{{ID}}"
doc: plan
status: draft
resources: []
---

# Plan — {{TITLE}}

> In `resources`, list the affected `kind:name` IDs from `SDD/specs/resources.md`. Explain why if the list is empty. Prepare `tasks.md` before Gate 3.

## Strategy

Explain why you chose a phased replacement or a single cutover. Link to an ADR for any significant decision.

{{STRATEGY}}

## Steps

| Step | Change | Invariant check | How to restore the previous state |
|---|---|---|---|
| 1 | {{STEP_1}} | {{CHECK_1}} | {{ROLLBACK_1}} |
| 2 | {{STEP_2}} | {{CHECK_2}} | {{ROLLBACK_2}} |

## Checks

Extend the checks for current behavior before changing the code. After each step, rerun the original tests with the same expectations. Stop if a step breaks an invariant.

Specify the same workload, environment, number of runs and comparison method for measurements before and after the change.

{{BENCHMARK_METHOD}}
