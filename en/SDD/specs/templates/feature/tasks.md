# Tasks — {{TITLE}}

Complete this list before Gate 3. Check requirement references and task order. Add `(resources: kind:name)` after `deps` if a task needs only a subset of the plan’s resources. A human names the assignee in `journal.md` and checks off the task here after acceptance.

- [ ] T-01 [P0] Prepare data and examples for US-01 → REQ-01 (deps: —)
- [ ] T-02 [P0] Implement the main scenario and verify the result → REQ-01 (deps: T-01)
- [ ] T-03 [P0] Handle the error and the edge case → REQ-01 (deps: T-02)
- [ ] T-04 [P1] Measure NFR-01 and verify observability → REQ-01 (deps: T-03)
- [ ] T-05 [P1] Check the interface documentation and attach the check results → REQ-01 (deps: T-04)
