---
status: draft
owner: "{{OWNER}}"
---

# Project rules

**Project** — {{PROJECT}}. {{ONE_LINE_DESCRIPTION}}

**Environment** — {{LANGUAGE}} {{VERSION}}, {{FRAMEWORK}}, {{PACKAGE_MANAGER}}.

| Check | How to run it |
| --- | --- |
| Build | {{BUILD_COMMAND}} |
| Tests | {{TEST_COMMAND}} |
| Style | {{LINT_COMMAND}} |

Fill in the fields in braces before Gate 1. If a check does not apply, explain why and describe an alternative you can use. The commands apply to the product. For a documentation project, you can walk through the instructions step by step and check the links.

## Starting a session

- Read the human's instructions. Check `git status --short --branch` and the current revision. In an empty repository, agree on the initial commit first.
- For a new project, start with the [product description](prd/core-TEMPLATE.md). Once it is approved, prepare the rules, architecture and [constitution](specs/constitution.md). Ask a human to approve them at Gate 1 and to approve the [resource registry](specs/resources.md).
- To resume work, find the task in the [index](specs/INDEX.md) and the journal in its directory. If they disagree, check the actual files and Git history. Preserve local changes.
- Check the owner, assignee, most recently approved revision and affected resources. If someone else is changing the same resource or any assignee has yet to receive the updated plan, agree on the order of work with a human.
- State what you will verify and what you will record in the journal. Start implementation only when you have an assignment and the documents for the current stage have been approved.

## Workflow

1. **Choose a workflow.** Read the [type table](README.md) and the relevant profile. If the work changes product goals or spans multiple specifications, start with an [initiative](prd/initiatives/TEMPLATE.md).
2. **Requirements.** Agree on a unique `<type>-<slug>`. Create a directory under `SDD/specs/` and copy the templates. Fill in `spec.md` for quick work or `requirements.md` for other types. Record the source in `origin`. Mark anything unclear with `[NEEDS CLARIFICATION: question]` and raise it for discussion. Give each requirement an ID and an observable outcome. After checking the document, set its status to `in-review` and submit it to a human for Gate 2.
3. **Plan.** After Gate 2, fill in `plan.md` and `tasks.md` for a standard task. Check the affected modules, dependencies and decisions in `SDD/adr/`. Adding a resource requires a separate decision on the registry. Describe the risks, rollback procedure and checks. Submit the plan and task list together for Gate 3. For quick work, include this information in `spec.md`.
4. **Implementation.** Work only on an assigned step whose dependencies are complete. Link it to `REQ-NN`. Use a separate branch. Review `git diff --cached` before committing. Identify the specification and the task number, if any, in the commit message. Record the revision, actual results and open questions in the [journal](specs/templates/journal.md).
5. **Acceptance.** Check the [definition of done](specs/definition-of-done.md) and the task's own criteria. Give the human reviewer the revision to check, the list of changes, the test results and any limitations. List unverified items separately. Following the Gate 4 decision, a human closes the specification and updates the indexes at merge time.

## Authority and responsibilities

- The agent drafts documents, sets their status to `in-review`, carries out assigned work and records verification results. Only a human may set `approved` or `done`, confirm that tasks are complete and record the [decision](approvals/README.md).
- Number requirements within each specification. Never reuse numbers or rewrite history. If a requirement is dropped, keep its ID, state the reason and mark it `dropped`. To revise an accepted architectural decision, create a new decision that links to the previous one.
- If approved content changes, pause the affected step. Explain the change and its consequences to a human, resubmit the document for review and wait for a new decision. Leave other people's assignments unchanged.
- Obtain consent before changing external interfaces, data structures or the production environment, installing dependencies, deleting files or merging. Existing consent remains valid as long as the scope stays the same.
- Record new problems separately. After three unsuccessful attempts, tell the human what you tried and what is blocking progress. If work pauses, prepare a [handoff](skills/handoff.md).
- Keep secrets and personal data out of examples, Git history and verification reports.
