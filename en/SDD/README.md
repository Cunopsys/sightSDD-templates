# From request to acceptance

All paths are relative to the project root. A human sets the goal, assigns the work and accepts the result. The assignee prepares the documents and makes the changes. The reviewer checks them against the criteria. In a small project, one person may fill several roles. If the author accepts their own work, a human marks the decision record `self-approved`.

## Setup

Copy the [PRD template](prd/core-TEMPLATE.md) to `SDD/prd/core.md`. Start with a user need and one verifiable outcome. You can use the prompts to [draft](prd/prompts/generate.md), [clarify](prd/prompts/clarify.md) and [validate](prd/prompts/validate.md) the PRD in that order. Commit the draft PRD. Discuss and approve the version in that commit. Use the [PRD amendment prompt](prd/prompts/amend.md) for revisions.

Next, complete [AGENTS.md](AGENTS.md), the [architecture](specs/architecture.md) and the [constitution](specs/constitution.md). Approve these documents at Gate 1. Agree on the [resource registry](specs/resources.md) separately. To start, you only need entries for the first task. Use the [starter prompt](PROMPT.md) to brief the agent.

## Choosing a template

| Work | Type | Template | Profile |
| --- | --- | --- | --- |
| Small change with a clear way to verify it | quick | [single document](specs/templates/quick/spec.md) | [quick task](profiles/quick.md) |
| New behavior | feat | [feature](specs/templates/feature/requirements.md) | [development](profiles/dev.md) |
| Model behavior or quality evaluation | ai | [AI feature](specs/templates/ai-feature/requirements.md) | [development](profiles/dev.md) |
| Reproducible defect | fix | [bug fix](specs/templates/bugfix/requirements.md) | [development](profiles/dev.md) |
| Restructuring that preserves behavior | refactor | [refactoring](specs/templates/refactor/requirements.md) | [development](profiles/dev.md) |
| Environment or delivery | infra | [infrastructure](specs/templates/infrastructure/requirements.md) | [infrastructure operations](profiles/devops.md) |
| Component boundaries or choice of approach | arch | [architecture](specs/templates/architecture/requirements.md) | [architecture](profiles/architecture.md) |
| Answer to a research question | analysis | [research](specs/templates/analysis/requirements.md) | [analysis](profiles/analysis.md) |
| Incident or operational task | ops | [operation](specs/templates/ops/requirements.md) | [operations](profiles/ops.md) |

A quick task must fit on one page and require no new dependencies or architectural decisions. If the product goal changes or several specifications need to be coordinated, start with an [initiative charter](prd/initiatives/TEMPLATE.md).

## Creating a specification

Agree on a short, unique name such as `feat-export-table`. Check the directory and the index. Copy the contents of the chosen template directory into `SDD/specs/feat-export-table/` and add [journal.md](specs/templates/journal.md). Add an entry with status `draft` to the [index](specs/INDEX.md). Keep the original templates intact. In the working documents, fill in the `{{…}}` fields and remove unused examples.

| Step | What to check | Decision maker |
| --- | --- | --- |
| Gate 2 | Each requirement specifies the starting conditions, action and expected result. The scope is clear | Product owner or designated person |
| Gate 3 | The plan, tasks, sequence, resources, tests and rollback procedure are agreed. Skip this step for quick tasks | Designated technical reviewer |
| Implementation | The journal records the assignment. Contributors have agreed on how to handle overlaps. Each step has a known dependency and completion criterion | Person responsible for assigning work |
| Gate 4 | A specific revision has been verified. All review comments have been addressed and the results are reproducible | Person accepting the work |

[Record the decisions](approvals/README.md). When the requirements are ready, the author changes `draft` to `in-review`. Human approval moves the document to `approved`. After acceptance, only the task's main document moves to `done`. The plan remains approved. A substantive change to an approved document requires a new review.

## Example plan

For `feat-export-table`, requirement `REQ-01` might read as follows. A user exports a table with two rows. The file contains the header and both rows in their original order.

~~~markdown
- [ ] T-01 [P1] Document the format and provide a sample file → REQ-01 (deps: —) (resources: doc:export)
- [ ] T-02 [P1] Implement the export and verify row order → REQ-01 (deps: T-01) (resources: cmp:export)
~~~

Add both resources to the registry in advance. For T-02, also test an empty table and values containing the delimiter. If the expected results for these cases are still open, clarify the requirements before implementation.

## Working with changes

- [Branches and merging](skills/rebase-mr.md) covers local and team workflows. Use [decisions in a merge request](skills/gate-in-mr.md) if your team uses a hosting service.
- [Independent review](skills/independent-review.md), [mutation testing](skills/probe-with-mutation.md) and [handling review comments](skills/remark-channel.md) help you check the [definition of done](specs/definition-of-done.md).
- If the assignee changes, prepare a [handoff](skills/handoff.md). Record architectural decisions in the [ADR index](adr/INDEX.md), recurring observations in [lessons learned](memory/lessons.md) and deferred proposals in the [backlog](../docs/future.md).
