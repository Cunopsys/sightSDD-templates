# Handling a review comment

Add an entry to the specification journal with the comment number, recipient, document path, reviewed revision and expected result. State whether the comment blocks acceptance. If you use a hosting service, link to the discussion.

**Example.** R-01 concerns REQ-02 in `feat-favorites/requirements.md`. Remove the blue backpack from favorites and refresh the page. The blue backpack reappears in the list, though only the green one should remain. The assignee for T-02 needs to fix how the list is saved. This comment blocks acceptance.

The assignee responds in one of two ways.

- **Fixed.** Identify the changed section and commit. Show how to repeat the check.
- **Unconfirmed.** Describe what you observed and the conditions under which the person who raised the issue can verify it.

The reviewer reproduces the result and either closes the comment in the journal or returns it with new evidence. If the disagreement concerns the requirement itself, its owner decides. Wait for that decision before accepting the affected work.
