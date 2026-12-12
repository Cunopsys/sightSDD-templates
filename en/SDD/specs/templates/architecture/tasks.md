# Tasks — {{TITLE}}

Complete this list before Gate 3. Check requirement references and task order. Add `(resources: kind:name)` after `deps` if a task needs only a subset of the plan’s resources. A human names the assignee in `journal.md` and checks off the task here after acceptance.

- [ ] T-01 [P0] Document the alternatives and selection criteria in an ADR and obtain a human decision → REQ-01 (deps: —)
- [ ] T-02 [P0] Obtain approval for changes to `SDD/specs/resources.md` and `SDD/specs/architecture.md` → REQ-01 (deps: T-01)
- [ ] T-03 [P0] Confirm which work is affected and send the decision to its owners → REQ-01 (deps: T-02)
- [ ] T-04 [P1] Create child specifications for the migration steps or explain why none are needed → REQ-01 (deps: T-03)
- [ ] T-05 [P1] Check the ADR links and record a lesson in `SDD/memory/lessons.md` → REQ-01 (deps: T-04)
