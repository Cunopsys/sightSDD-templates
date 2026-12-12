# Tasks — {{TITLE}}

Complete this list before Gate 3. Check requirement references and task order. Add `(resources: kind:name)` after `deps` if a task needs only a subset of the plan’s resources. A human names the assignee in `journal.md` and checks off the task here after acceptance.

- [ ] T-01 [P0] Run read-only diagnostics and record the initial state → REQ-01 (deps: —)
- [ ] T-02 [P0] Obtain and record approval for steps that change state → REQ-01 (deps: T-01)
- [ ] T-03 [P0] Perform the agreed steps, checking results and stop conditions along the way → REQ-01 (deps: T-02)
- [ ] T-04 [P0] Confirm recovery or achievement of the operational goal and notify those responsible → REQ-01 (deps: T-03)
- [ ] T-05 [P1] For an incident, prepare a postmortem, a fix specification and an entry in `SDD/memory/lessons.md` → REQ-01 (deps: T-04)
