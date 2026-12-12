# Working with branches

Record the name of the main branch and agree on the revision to start from. The examples use `main`. Run commands from the project root. Before switching branches, check `git status --short --branch`. Save unfinished work first and leave other contributors' files untouched.

## Local project

If the main branch already has an initial commit, create a working branch with `git switch -c work/feat-favorites main`. Replace the example names with your own. Review the changes with `git diff`, stage only the intended paths, review `git diff --cached` and commit.

Use `git diff main...HEAD` to compare the branches. If the main branch has changed, bring its latest changes into your working branch with `git merge main`. Resolve conflicts with the owners of the affected documents. Repeat the checks before acceptance.

Once the work is approved and merging is authorized, a human switches to `main` and runs `git merge --ff-only work/feat-favorites`. If the command fails, stop and investigate how the branches diverged. After merging, a human checks the indexes and saves any necessary updates.

## Team working with a remote repository

First, identify the shared repository and the project's main branch. Fetch the latest changes and compare your work against the current shared revision. Before pushing, verify assignments, requirements and dependencies. List the checks performed in the merge request and include the [decision](gate-in-mr.md). If the project requires linear history, rebase only your own unpublished commits under the agreed procedure. Never rewrite the history of a shared branch.
