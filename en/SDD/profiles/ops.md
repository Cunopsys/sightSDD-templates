---
class: ops
resource_kinds: [system, env, secret, service]
gates: [gate2, gate3, gate4]
dod: [ops]
---

# Operations and incidents

Use `ops` for system recovery, a planned operation or incident response. For an incident, specify `origin: incident:<id>`. A human names one person responsible for the operation in the journal and agrees on a maintenance window with the owners of overlapping work.

## Performing an operation

1. Before making changes, establish the initial state using available read-only checks. Clarify the consequences, maximum acceptable impact and measurable sign of recovery.
2. Specify a check and a compensating action for every step in the plan. Record who can stop the work and who should take over the incident. Gate 3 approves the plan. Before taking an action that changes state, also obtain explicit approval from the on-call engineer or system owner.
3. For each such step, record the approval, time, person performing the step, action, sanitized output and verification result in the journal. Keep secrets and personal data out of the record.
4. If a stopping condition is met, stop work and refer the decision to the person responsible. Perform only the agreed recovery actions.
5. After the operation, verify the result against the plan and record the end of the maintenance window. For an incident, document the timeline, cause and measures to prevent recurrence. Create a separate `fix` specification for any code correction.

## What to submit for acceptance

For Gate 4, prepare the action log and evidence of recovery. Apply the [general and profile-specific completion criteria](../specs/definition-of-done.md). A human records the [decision](../approvals/README.md) for the verified revision.
