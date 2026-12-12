---
id: "{{ID}}"
doc: plan
status: draft
resources: []
---

# Plan — {{TITLE}}

> In `resources`, list the affected `kind:name` IDs from `SDD/specs/resources.md`. Explain why if the list is empty. Prepare `tasks.md` before Gate 3.

## Fix strategy

{{STRATEGY}}

Explain how the fix addresses the root cause. If only a temporary measure is permitted, agree on its limits and reference the specification for the permanent fix.

## Changes

| File or module | What changes | How to verify it |
|---|---|---|
| {{FILE}} | {{CHANGE}} | {{CHECK}} |

## Checks

- Test that reproduces the defect and the expected failure — {{REGRESSION_TEST}}.
- Existing checks for related behavior — {{EXISTING_TESTS}}.

## Rollback

For an urgent fix, specify the rollback trigger, steps and recovery check. In other cases, explain whether rollback applies and why.

{{ROLLBACK}}
