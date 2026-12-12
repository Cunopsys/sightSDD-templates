# Definition of done

Before Gate 4, check the common criteria, the section for your type and the DONE checklist in the specification’s main document. The `feat` criteria also apply to `ai`. Keep checkmarks and links to results in the specification directory. This file is shared by all tasks.

## All types

- [ ] The actual changes match the approved requirements and scope. Each `REQ-NN` has a verifiable outcome.
- [ ] Checks cover the normal scenario, boundary cases and failures. Code changes include the necessary tests and pass the project checks in `SDD/AGENTS.md`, including formatting and linting.
- [ ] For documentation or research, the conclusions, examples and sources have been verified. For each check that does not apply, the team has recorded and agreed on the reason.
- [ ] Changes and evidence contain no secrets or personal data. External data is validated before use.
- [ ] Changes to rules or state have undergone [independent review](../skills/independent-review.md). The reviewer checked the limits of each rule and whether the test detects a fault, following the [mutation testing guide](../skills/probe-with-mutation.md). For each undetected change, there is a fix or a human decision with a recorded reason.
- [ ] If the result depends on several components, they have been tested together. If end-to-end testing was omitted, the record explains why and what the remaining checks cover. The list still includes all affected resources.
- [ ] `journal.md` records the revision, verification method, observed result and conclusion. All affected checks were repeated after any substantive change.
- [ ] For `quick`, a human verified the DONE items in `spec.md`. For all other types, a human accepted the completed tasks and checked them off in `tasks.md`. The approved requirements reflect any deferred work and link to its new specification.
- [ ] No blocking issues remain open. Entries covering updates to indexes, documentation and related decisions are ready.

## feat and ai

- [ ] Checks cover the success scenario and significant failure cases for each requirement.
- [ ] The record for each `NFR-NN` includes the measurement conditions, a value with its unit and a comparison with the threshold.
- [ ] Public interfaces are documented. The plan links to ADRs for significant decisions.

## ai

- [ ] All `AIQ-NN` metrics have been measured on the dataset specified in the plan. The recorded model, prompt and dataset versions make the comparison reproducible.
- [ ] Tests cover model unavailability, invalid responses, context window overflow and the fallback scenario.
- [ ] Actual costs are within budget. Data transfers comply with the agreed restrictions.

## fix

- [ ] The same test reproduces the defect before the fix and passes afterward. Related scenarios have been tested.
- [ ] The specification records the root cause and how to prevent recurrence. `SDD/memory/lessons.md` captures the lesson for future tasks.

## refactor

- [ ] Observable behavior and public interfaces remain unchanged. Existing tests pass with their original expected results.
- [ ] Measurements before and after the change used the same conditions. The results meet the agreed performance limits.

## infra

- [ ] The change, expected availability and rollback have been tested in a suitable environment. The rehearsal results are on file.
- [ ] All required approvals are in place. The on-call runbook, metrics, alerts and recovery procedure are up to date.

## arch

- [ ] Each significant decision has an ADR. The plan and index link to the decision, the alternatives and the history of superseding decisions.
- [ ] Registry changes were prepared alongside the decision and approved separately. The owners of affected specifications have been informed of the impact.
- [ ] The migration stages and rollback points are documented. Child specifications cover implementation, or the record explains why none are needed.

## analysis

- [ ] `report.md` includes the answer, method, verifiable sources, limitations and recommendations. The sufficiency criterion has been applied.
- [ ] The record identifies the access and personal data processing restrictions observed during the work.
- [ ] The impact on the PRD, initiatives, specifications and open questions is documented.

## ops

- [ ] For every state change, the journal records prior approval, time, assignee, action, result and a compensating action.
- [ ] Measurements taken according to the plan confirm recovery or achievement of the operational goal. Those responsible have been notified that the work is complete.
- [ ] For an incident, the team has completed a review, opened a separate `fix` for the root cause and recorded a lesson in `SDD/memory/lessons.md`.

## quick

- [ ] The change stayed within the agreed scope. It required no new dependencies, architectural decisions or work in production.

## Acceptance decision

A human checks the evidence against the commit under review and records the decision under the [approval rules](../approvals/README.md). On acceptance, that person sets the main document to `done` and updates the [index](INDEX.md). The approved plan retains its `approved` status.
