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
