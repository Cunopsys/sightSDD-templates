# Approval in an MR or PR

Use this workflow when the team reviews changes in merge or pull requests. For work on a single machine, use the [decision log](../approvals/README.md).

1. Include the specification, stage, files to review and full SHA in the request. For Gate 4, link to the journal containing the verification results.
2. The human responsible for the decision reviews the changes and states an explicit verdict for that revision. If the process requires independence, another contributor performs the review. Self-approval is allowed only under an established project rule and must be marked `self-approved`.
3. Link open review comments to requirements. After a fix, identify the new revision and recheck the changed part.
4. A human records the status in a separate commit. Record the decision link, stage and reviewed SHA in the task journal. If the project has no task yet, use the [decision table](../approvals/decisions.md).
5. Before merging, check that any substantive changes made since approval have been reviewed. Merging a branch does not by itself establish acceptance.
