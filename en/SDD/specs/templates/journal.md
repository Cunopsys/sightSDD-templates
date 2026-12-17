# Work journal for {{ID}}

Copy this file to `SDD/specs/<type>-<slug>/journal.md`. For `quick`, use the specification ID in place of a task number. Append new rows at the end. To correct an earlier entry, add a new row that references it.

| Date and time with time zone | Task | Event | Assignee | Revision | Result or next step |
|---|---|---|---|---|---|

## Keeping the journal

- **Assignment.** A human records the assignee, scope, resources and agreed order of work. If the starting commit has yet to be chosen, the Revision column may contain “—”.
- **Verification.** The assignee records the full SHA of the tested commit, the step or command, and the expected and observed results. Link to a report if the row gets too long. Keep failed attempts as well.
- **Handoff.** Identify the next assignee, latest commit, unfinished actions and known obstacles. The new assignee must confirm where they will resume work. See `SDD/skills/handoff.md` for the procedure.
- **Work across sessions.** Keep the assignee in the Assignee column. In the last column, identify the writer, recipient and next step. Record review requests and responses, pauses with reasons, resumptions and completion of your part. Use the time of the event. See `SDD/skills/handoff.md` for pending replies and changes of assignee.
- **Acceptance.** A human records which work they accepted or returned and why. Include the full SHA of the commit under review and, at an approval gate, a link to the decision. For `quick`, a human checks the DONE items in `spec.md`. For other types, that person checks off accepted tasks in `tasks.md`.

Run `git rev-parse HEAD` to see the full SHA of the current commit. It excludes uncommitted changes. Substantive changes after verification require fresh results on the current revision. Record approvals according to `SDD/approvals/README.md`. In the journal, say where to find the decision with the full SHA, either in `SDD/approvals/decisions.md` or in the MR/PR discussion. If you are the only human on the project, mark your own decision `self-approved`. A journal entry alone does not constitute approval.

Sample entry before work begins

```text
| 2026-03-05 10:00 +03:00 | T-01 | assignment | Irina | — | Oleg assigned the catalog export check. Resource cmp:catalog. First reproduce the error with an empty list. |
```

Sample review exchange. Replace the illustrative SHAs with the full identifiers of your commits.

```text
| 2026-03-05 10:40 +03:00 | T-01 | review requested | Irina | 30b9cab1ad22b3df2e547b8bf47b06fcf72120d9 | Irina asks Anton to check the empty catalog export on branch work/export. |
| 2026-03-05 10:55 +03:00 | T-01 | new review requested | Irina | e17eab4948030a867204ecaf2c9b20e699e7fcda | Irina changed the file header and sent Anton the new revision. |
| 2026-03-05 11:00 +03:00 | T-01 | earlier revision reviewed | Irina | 30b9cab1ad22b3df2e547b8bf47b06fcf72120d9 | Anton confirmed the header in the earlier version. The new revision still needs review. |
```

For production actions, record the time, the person who approved the action, the step performed and the verification result. Keep secrets, personal data and raw output containing either out of the journal and its attachments.
