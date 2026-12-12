# Tasks — {{TITLE}}

Complete this list before Gate 3. Check requirement references and task order. Add `(resources: kind:name)` after `deps` if a task needs only a subset of the plan’s resources. A human names the assignee in `journal.md` and checks off the task here after acceptance.

- [ ] T-01 [P0] Expand the checks for current behavior to reach the coverage target → REQ-02 (deps: —)
- [ ] T-02 [P0] Record the baseline measurement and the conditions for repeating it → REQ-02 (deps: —)
- [ ] T-03 [P0] Perform the first step and verify the invariants → REQ-01, REQ-02 (deps: T-01, T-02)
- [ ] T-04 [P0] Perform the second step, remove unnecessary code and repeat the checks → REQ-01, REQ-02 (deps: T-03)
- [ ] T-05 [P0] Compare the result with the T-02 measurement → REQ-02 (deps: T-04)
- [ ] T-06 [P1] Record the result and lesson in `SDD/memory/lessons.md` → REQ-01, REQ-02 (deps: T-05)
