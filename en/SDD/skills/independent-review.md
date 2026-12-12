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
