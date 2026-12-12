# Preparing a core PRD amendment

Read `SDD/prd/core.md` and the proposal to change goals, personas, scope or constraints. Prepare the smallest set of edits for the owner. Keep the proposal separate from the approved text until the changes are agreed.

## ID rules

1. List the highest number used for each prefix, including deprecated entries. Continue each sequence when adding entries. KPI-05 follows KPI-04.
2. Keep existing IDs and rows. Mark obsolete entries `deprecated`.
3. If an entry referenced by specifications changes meaning, mark the old row `deprecated` and propose a new row with its own ID. This preserves the link between previously accepted work and the original wording.
4. When a question is answered, keep its ID and record the status `resolved`, the answer and its source.

## What to check

- Compare the proposal with current goals, deliberate exclusions, principles and risks. List conflicts and options for resolving them.
- Find references to each affected ID in `SDD/specs/` and `SDD/prd/initiatives/`. Check `requirements.md`, quick specifications in `spec.md` and `origin` fields. For tracked files, use `git grep -n -w KPI-04 -- SDD/specs SDD/prd/initiatives` with the relevant ID in place of the example.
- Identify who needs to decide and which work needs renewed approval.

## Proposal format

### Additions

| Section | Full new row, including ID | Rationale |
|---|---|---|

### Status changes

| ID | Before | After | Reason and related ID |
|---|---|---|---|

### Conflicts

| PRD statement | New proposal | How to resolve it |
|---|---|---|

### Affected work

| Initiative or specification | Referenced ID | Owner | Action required |
|---|---|---|---|

After review, apply the agreed edits to `SDD/prd/core.md` and return it to `in-review`. Repeat the PRD approval process for the updated commit under the [decision rules](../../approvals/README.md). Only a human can restore `approved` status. Agree with the owners of the affected documents on which references and requirements to update.
