# Tasks — {{TITLE}}

Complete this list before Gate 3. Check requirement references and task order. Add `(resources: kind:name)` after `deps` if a task needs only a subset of the plan’s resources. A human names the assignee in `journal.md` and checks off the task here after acceptance.

- [ ] T-01 [P0] Configure the model client, timeouts and retries → REQ-01 (deps: —)
- [ ] T-02 [P0] Prepare a versioned prompt and sample responses → REQ-01 (deps: —)
- [ ] T-03 [P0] Validate response format and completeness → REQ-01, REQ-02 (deps: T-01, T-02)
- [ ] T-04 [P0] Implement the main user scenario → REQ-01 (deps: T-03)
- [ ] T-05 [P0] Provide a fallback on failure → REQ-02 (deps: T-04)
- [ ] T-06 [P0] Evaluate AIQ-01 and AIQ-02 on the fixed dataset → REQ-01, REQ-02 (deps: T-05)
- [ ] T-07 [P1] Measure latency, fallback rate and cost → REQ-01, REQ-02 (deps: T-05)
- [ ] T-08 [P1] Compare results with thresholds and record the conclusion → REQ-01, REQ-02 (deps: T-06, T-07)
