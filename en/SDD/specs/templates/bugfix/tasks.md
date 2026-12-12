# Tasks — {{TITLE}}

Complete this list before Gate 3. Check requirement references and task order. Add `(resources: kind:name)` after `deps` if a task needs only a subset of the plan’s resources. A human names the assignee in `journal.md` and checks off the task here after acceptance.

- [ ] T-01 [P0] Reproduce the original defect and record the regression test result → REQ-02 (deps: —)
- [ ] T-02 [P0] Fix the root cause and verify the expected behavior → REQ-01 (deps: T-01)
- [ ] T-03 [P0] Repeat the T-01 test and the checks for related scenarios → REQ-01, REQ-02 (deps: T-02)
- [ ] T-04 [P1] Record the preventive measures and lesson in `SDD/memory/lessons.md` → REQ-02 (deps: T-03)
