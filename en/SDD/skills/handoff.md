# Handing off unfinished work

Before taking a break, save your work on your branch. If you cannot commit yet, describe the uncommitted files and agree with a human on where to leave the local copy. Keep secrets and personal settings out of the handoff.

Record five things in the specification's `journal.md`.

1. Task name, assignee, branch and last verified SHA.
2. What changed, which files remain uncommitted and what is not ready to merge.
3. Which checks ran, their results and the revision checked.
4. Open review comments, dependencies and overlaps with other tasks.
5. The next step and how to tell whether it succeeds.

A human confirms the handoff, names the new assignee and records when the change took effect. The new assignee checks the branch and revision against their local copy, reads the assignment decision and repeats a minimal check of the starting state. If anything differs, they contact the task owner.

A lack of response from the previous assignee does not by itself mean the task is available.

## Resuming work in another session

Open the task journal and compare the last confirmed step with the files and branch. Read all subsequent entries. If you only need a review, [request one](independent-review.md). A human must confirm a change of assignee.

Record changes of state as they happen. When work stops, give the reason and name the person responsible for the next step. Use “waiting for a human decision” only after sending that person a specific question. When work resumes, record what allowed it to continue. If records conflict or are out of date, mark the state as unknown and check with the assignee. A window status or the time of the last entry alone cannot establish completion.
