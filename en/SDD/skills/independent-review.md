# Independent review

Ask a contributor who did not write the change to check it against the requirements. For significant risks, separate the review from the acceptance decision. If only self-review is possible, record it as such. It cannot satisfy a requirement for independent review.

First, describe the expected observable outcome independently. Then compare it with the implementation and test at least one exceptional case.

- The project is new and has no data or prior decisions.
- Saved state is stale or files are missing.
- A dependency starts late or becomes temporarily unavailable.
- An explicit parameter conflicts with a project setting.
- Two contributors change a shared resource at the same time.
- Work stops midway and resumes from the last recorded step.

Choose cases relevant to the task. For each one, record the expected outcome, actual outcome and reproduction steps in the journal. Include the SHA and note any limitations. Suggest a [deliberate change to the implementation](probe-with-mutation.md) in an isolated copy if the check could pass despite a defect. Link [review comments](remark-channel.md) to requirements. After a fix, check the new revision.

## Requesting a review in another session

Record the task, branch, full SHA and question in the journal. Send the reviewer a link to the entry and a revision they can access. Say who is waiting for which answer. The current assignee keeps the task.

The reviewer verifies the SHA and records their name, findings and a link to the check. If a new revision arrives, keep the earlier response and leave the new request open. The reviewer confirms which revision they will check next. A human gives formal approval under the project rules.
