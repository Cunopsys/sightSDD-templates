# Tasks — {{TITLE}}

Complete this list before Gate 3. Check requirement references and task order. Add `(resources: kind:name)` after `deps` if a task needs only a subset of the plan’s resources. A human names the assignee in `journal.md` and checks off the task here after acceptance.

- [ ] T-01 [P0] Prepare the configuration and review the list of expected changes → REQ-01 (deps: —)
- [ ] T-02 [P0] Verify the deployment in the agreed test environment → REQ-01 (deps: T-01)
- [ ] T-03 [P0] Rehearse recovery and record the elapsed time → REQ-02 (deps: T-02)
- [ ] T-04 [P0] Prepare alerts and the on-call runbook → REQ-01, REQ-02 (deps: T-03)
- [ ] T-05 [P0] Obtain deployment approval, then perform and verify each step → REQ-01, REQ-02 (deps: T-04)
- [ ] T-06 [P1] Confirm the metrics after migration and update the runbook and `SDD/memory/lessons.md` → REQ-01, REQ-02 (deps: T-05)
