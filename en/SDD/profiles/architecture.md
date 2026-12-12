---
class: architecture
resource_kinds: [cmp, contract, db, service, system, doc]
gates: [gate2, gate3, gate4]
dod: [arch]
---

# Architectural decision

Use `arch` for changes to component boundaries, interfaces, data stores or principles. The outcome is an agreed decision and a transition plan. Create separate development or infrastructure specifications for implementation.

## Preparing a decision

1. Trace dependencies in both directions in the [registry](../specs/resources.md). Use the [index](../specs/INDEX.md) and journals to find ongoing work that the choice will affect.
2. Compare the options, including keeping the current design. Prepare an [ADR](../adr/TEMPLATE.md) for each significant decision. Include links, migration stages, stopping points and rollback points in the plan.
3. Propose registry changes alongside the decision. Obtain separate confirmation from the owners and approval of the registry. If approved project foundations change, repeat Gate 1 for the affected documents.
4. Once the ADR is accepted, send the owners of related work a link, the list of affected resources and the actions expected of them. Record the handoff in the journal.
5. Preserve the original rationale in an accepted ADR. If the decision changes, create a new record and link it to the old one. A human updates both indexes after approval.

## What to submit for acceptance

For Gate 4, prepare the journal, ADR and registry. Apply the [general and profile-specific completion criteria](../specs/definition-of-done.md). A human records the [decision](../approvals/README.md) for the verified revision.
