---
class: quick
resource_kinds: [cmp, db, doc, pipeline, env, service]
gates: [gate2, gate4]
dod: [quick]
---

# Quick task

Use `quick` when the change fits on one page, has a verifiable outcome and requires no architectural decisions, new dependencies or changes to the production environment.

## Workflow

1. Use `SDD/specs/templates/quick/spec.md`. Include the goal, resources, constraints, errors and verification method in one document. Keep `journal.md` alongside it. No separate plan or task list is needed.
2. A human approves the specification at Gate 2 and records the assignment in the journal. Follow the constraints in the [development profile](dev.md) for code changes and the [infrastructure profile](devops.md) for configuration changes.
3. Test both a successful scenario and a failure scenario. For changes to rules or state, attach the results of [mutation testing](../skills/probe-with-mutation.md) and an [independent review](../skills/independent-review.md).
4. At Gate 4, present the result, journal and DONE items. Check the [definition of done](../specs/definition-of-done.md). A human records the [decision](../approvals/README.md) for the verified revision.

If the work requires an architectural change or splits into independent stages, stop. Agree on moving to a full specification with its own ID and link the two records. Never mark unfinished work as complete.
