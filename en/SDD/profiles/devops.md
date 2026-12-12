---
class: devops
resource_kinds: [env, pipeline, secret, system, service, db, cmp]
gates: [gate2, gate3, gate4]
dod: [infra]
---

# Infrastructure

Use `infra` for changes to environments, builds, delivery, configuration, quotas, observability and infrastructure as code. For an active incident, use the [operations profile](ops.md).

## Preparing a change

1. Identify the environment `env:name`, dependent systems, maintenance window and availability target. Include only the names of secrets. Keep their values in the project's approved secure store.
2. In the plan, distinguish read-only inspection, dry runs and actions that change state. For each change, specify the precondition, expected outcome, verification method, compensating action and person responsible.
3. Trial the change in an authorized test environment. Rehearse rollback and verify recovery. Record the results and any differences between the test and production environments.
4. Before applying the change in production, obtain separate, explicit human approval for the specific revision, environment and maintenance window. If conditions change, stop and get approval for the new conditions.
5. Monitor metrics at each step. Give the on-call engineer instructions for monitoring, stopping the change, recovery and escalation.

## What to submit for acceptance

For Gate 4, prepare the journal, change plan and instructions for the on-call engineer. Apply the [general and profile-specific completion criteria](../specs/definition-of-done.md). A human records the [decision](../approvals/README.md) for the verified revision.
