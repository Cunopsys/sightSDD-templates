---
class: dev
resource_kinds: [cmp, db, contract, service, doc, pipeline]
gates: [gate2, gate3, gate4]
dod: [feat, ai, fix, refactor]
---

# Development

Use `feat` for a new capability, `ai` for a feature that uses a model, `fix` for a bug fix and `refactor` for a structural change that preserves behavior. If the work will change the environment, consult the [infrastructure profile](devops.md). To restore a live system, use the [operations profile](ops.md).

## Making a change

1. Describe observable outcomes and failure conditions in the requirements. For a defect, show how to reproduce it. For refactoring, state which properties must remain unchanged. For a model, define measurable quality criteria.
2. List modules, data stores and contracts in the plan by their registry IDs. Link requirements to tasks and tests. Submit new dependencies and changes to public contracts for approval before implementation.
3. After Gate 3, work on your own branch within the agreed scope. Obtain a separate human decision before modifying a shared database, making an external call with side effects or affecting the production environment.
4. Record any unrelated defect in a separate specification. For changes to rules or state, include a [boundary test](../skills/probe-with-mutation.md) and an [independent review](../skills/independent-review.md). Use an end-to-end scenario whenever the result depends on several components.
5. Check the result against the requirements and attach test results, measurements and the ID of the verified commit. A human decides whether to merge.

## What to submit for acceptance

For Gate 4, prepare the journal and verification results. Apply the [general and profile-specific completion criteria](../specs/definition-of-done.md). A human records the [decision](../approvals/README.md) for the verified revision.
