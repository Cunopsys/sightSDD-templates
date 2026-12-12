---
id: "{{ID}}"
type: refactor
status: draft
origin: none
owner: "{{OWNER}}"
created: "{{DATE}}"
---

# Refactoring — {{TITLE}}

> The ID matches the directory name in `SDD/specs/refactor-<slug>/`. Set `origin` to an ID from the PRD, the path to an initiative, a reference in the form `incident:<id>` or `none`.
> Before Gate 2, remove unused template rows and resolve any questions that block the decision.

## Current and target states

- Observed problem and baseline metric — {{CURRENT_STATE}}.
- Goal and measurable sign of improvement — {{TARGET_STATE}}.

## Invariants

Preserve the public interface, observable behavior and {{INVARIANT_3}}. If behavior needs to change, submit that change for separate approval.

## Requirements

| ID | Outcome | Priority |
|---|---|---|
| REQ-01 | {{REQUIREMENT}} | P0 |
| REQ-02 | The invariants hold at every step and performance stays within the agreed limits | P0 |

## Baseline metrics

- Coverage of the code being changed — {{COVERAGE_BEFORE}}%. Target coverage — {{COVERAGE_TARGET}}%.
- Baseline measurement with workload and units — {{BENCHMARK_BASELINE}}.
- Tolerance for the comparison — {{TOLERANCE}}.

## Out of scope

{{OUT_OF_SCOPE_1}}

## Open questions

| ID | Question | Owner | Due date | Status |
|---|---|---|---|---|
| OQ-01 | {{QUESTION}} | {{OWNER}} | {{DEADLINE}} | open |

## DONE

- [ ] The original tests pass after each step with their expected results unchanged.
- [ ] The final measurement is comparable to the baseline and meets the REQ-02 limit.
- [ ] `journal.md` records the check results and full commit hash. The `refactor` criteria in `SDD/specs/definition-of-done.md` are met.
