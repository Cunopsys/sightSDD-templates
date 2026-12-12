# Recording a decision

Choose one primary method for the project. You can record decisions in Git even for a local project. If the team reviews changes on a hosting service, use [decisions in an MR or PR](../skills/gate-in-mr.md). Record the method and the person responsible in `SDD/AGENTS.md`.

## Recording decisions in Git

1. The author commits the documents and changes to be reviewed. Check `git status --short` and `git show --stat HEAD`. Get the full commit ID with `git rev-parse HEAD`.
2. A human reads the documents at that exact revision. For acceptance, they also check the result and the journal. If changes are requested, state why and what needs fixing.
3. The human adds a row to [decisions.md](decisions.md) and commits it separately along with the status change. Use the SHA of the commit already reviewed. The new decision record will have its own commit. For self-approval, use `self-approved`. An agent must never sign a decision on a human's behalf.
4. After a substantive change, keep the previous decision in the history. Set the affected document to `in-review` and obtain a new decision. Recheck any items that depend on the change.

Here is an example entry for `feat-favorites`. Replace the sample ID with the actual Git output.

~~~markdown
| 2026-04-15 | feat-favorites/requirements.md | Gate 2 | 0123456789abcdef0123456789abcdef01234567 | Irina | approved | Favorites are saved only in the current browser |
~~~

| Decision | What the human reviews |
| --- | --- |
| PRD | Product goal and constraints in `SDD/prd/core.md` |
| Gate 1 | Agent instructions, constitution and architecture |
| registry | Registry entries, dependencies and boundaries of responsibility |
| Gate 2 | Requirements or a quick specification |
| Gate 3 | Plan and tasks for a standard specification |
| Gate 4 | Completed work, checks, resolution of review comments and remaining risks |

Approval before Gate 4 sets the document to `approved`. At Gate 4 the main specification document moves to `done`. If changes are required, record `changes-requested` in the decision log. This is a review outcome. There is no separate document status with that name.
