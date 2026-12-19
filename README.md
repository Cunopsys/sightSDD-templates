# sightSDD

**Spec-Driven Development for developers and AI agents**

**English** · [Русский](README.ru.md)

[Get the templates](#set-up-your-project) · [Try the sign-in example](https://cunopsys.github.io/sightSDD/#demo) · [Compare editions](https://cunopsys.github.io/sightSDD/#choose)

## From idea to acceptance with Markdown and Git

sightSDD gives developers and AI agents a shared set of templates for planning a change and checking the result.

- Describe how a feature should behave and how to test it.
- Link tasks to requirements and identify which tasks depend on others.
- Record architectural decisions and the reasons behind them.
- Document what you tested, which commit you checked and who accepted it.
- Hand work to another developer or agent with a clear next step.

Start small. A short spec and a journal are enough for a small change. For a larger feature, use separate templates for requirements, planning and tasks.

**All you need is Git and a text editor.** For automated checks and coordination across branches, try the [sightSDD platform](https://github.com/Cunopsys/sightSDD).

## An example from an online store

Imagine you're building an online store. A shopper is deciding between two backpacks and wants to save both for later. The only button on each product card is “Add to cart.”

You ask a developer or an AI agent to add Favorites. What does “later” mean? Should shoppers see their favorites on a phone if they saved them on a laptop?

You agree on a first version.

> Shoppers can add and remove favorites without an account. Their list survives a page refresh in the same browser. Syncing across devices can wait.

| What the shopper does | What they should see |
| --- | --- |
| Adds the blue and green backpacks to Favorites | Both backpacks appear exactly once. The cart stays the same. |
| Refreshes the page and opens Favorites again | Both backpacks are still there. |
| Removes the blue backpack and refreshes the page | Only the green backpack remains. |

If the heart icon lights up but the list is empty after a refresh, you know exactly which scenario failed.

[Follow the example](#build-favorites-step-by-step) · [Set up your project](#set-up-your-project)

## Useful links

| Task | Where to start |
| --- | --- |
| Choose a template or review a change | [Guide](en/SDD/README.md) |
| Give an agent a task | [Starter prompt](en/SDD/PROMPT.md) and [agent instructions](en/AGENTS.md) |
| Pick up someone else's work | [Handoff guide](en/SDD/skills/handoff.md) |

## Set up your project

Download the [English kit](https://github.com/Cunopsys/sightSDD-templates/releases/latest/download/sightSDD-templates-en.zip) or open the `en/` directory in this repository. All project paths below are relative to your project root.

**Updating an existing project?** Compare your files with the kit in the language you use. Merge changes on a separate branch and keep your completed documents, decisions and journals.

1. Copy the `SDD/` directory, `AGENTS.md`, and `docs/future.md` into your project root. If those paths exist, compare them on a separate branch and merge the instructions while preserving existing constraints. Keep this README as a reference and keep your product's README in place.
2. Run `git init` if you don't have a repository yet. Decide who approves changes and who records the decisions. If you're working alone, mark your own approvals as `self-approved`. Changes to rules or state also need an [independent reviewer](en/SDD/skills/independent-review.md).
3. Copy the [product requirements template](en/SDD/prd/core-TEMPLATE.md) to `SDD/prd/core.md`. Describe the audience, goal, constraints, and signs of success. To draft it with an agent, use the [PRD prompt](en/SDD/prd/prompts/generate.md). Commit the draft, review that commit, and record the decision.
4. Fill in the [project rules](en/SDD/AGENTS.md), [constitution](en/SDD/specs/constitution.md), and [architecture](en/SDD/specs/architecture.md). Document the decisions already in force. Add the resources for your first task to the [registry](en/SDD/specs/resources.md). Commit the files. A human approves the project foundations at Gate 1 and the registry separately (`registry`).
5. Review a specific commit at each gate. Use `git rev-parse HEAD` to get its full ID. [Record the decision](en/SDD/approvals/README.md) and mark approved documents as `approved`.

## Build Favorites step by step

Once the project is set up, choose the `feat` type and the [development profile](en/SDD/profiles/dev.md). In this example the catalog component, `cmp:catalog` in the [resource registry](en/SDD/specs/resources.md), owns both the product cards and the list of favorites.

### 1. Create a specification

On a separate branch, create `SDD/specs/feat-favorites/`. Copy the [requirements](en/SDD/specs/templates/feature/requirements.md), [plan](en/SDD/specs/templates/feature/plan.md), [tasks](en/SDD/specs/templates/feature/tasks.md), and [journal](en/SDD/specs/templates/journal.md) templates into it. Add a `draft` entry to the [index](en/SDD/specs/INDEX.md) linking to `feat-favorites/requirements.md`. Update that entry whenever the status changes.

### 2. Agree on the behavior (Gate 2)

In `requirements.md`, enter the ID `feat-favorites`, the owner, and the shopper's story. Turn your decisions into testable requirements.

| ID | What to verify |
| --- | --- |
| REQ-01 | A shopper can save a product from its card without signing in. The product appears only once in Favorites. The cart stays the same. |
| REQ-02 | The list survives a page refresh. After the shopper removes one item and refreshes again, the other items remain. |
| REQ-03 | If the browser blocks storage, the shopper sees “Could not save favorites.” The card still shows the item as unsaved. |
| NFR-01 | Once the catalog has loaded, adding or removing a favorite makes 0 server requests to update Favorites. |

Set the requirements to `in-review` and commit them. The owner checks the scenarios, [records a decision](en/SDD/approvals/README.md) for that commit, and sets the status to `approved` if they agree.

### 3. Break the work into tasks (Gate 3)

In `plan.md`, describe how to store unique product IDs in the browser, handle a failed write, and roll back the change. Set `resources: [cmp:catalog]`. Link the tasks in `tasks.md` to their requirements.

```markdown
- [ ] T-01 [P0] Add the button and the Favorites list. Check for duplicates → REQ-01 (deps: —)
- [ ] T-02 [P0] Save the list and support removing an item. Check the result after a refresh → REQ-02 (deps: T-01)
- [ ] T-03 [P0] Handle a failed write and check the message on the product card → REQ-03 (deps: T-02)
- [ ] T-04 [P1] Count requests for NFR-01 when adding and removing an item → REQ-01, REQ-02 (deps: T-02)
```

A human approves the plan and tasks together and records assignments in `journal.md`.

### 4. Assign a task and verify the result

Once the first task has been accepted, you can give an AI agent the second task.

> Read `AGENTS.md` and the spec in `SDD/specs/feat-favorites/`. Complete your assigned task T-02. Add a test that removes one of two items and checks the list after a refresh. Record the revision you tested and the result in the journal.

When all tasks are complete, try the backpack scenarios above. Then block browser storage and try to save another item. For NFR-01, allow storage again and watch the network requests while adding and removing an item. Record the full commit ID (`git rev-parse HEAD`), steps, expected results, and actual results in the journal.

### 5. Review the finished feature (Gate 4)

If the blue backpack reappears after a refresh, [record a review comment](en/SDD/skills/remark-channel.md) against REQ-02. Test the fix on the new commit. Since the feature changes stored data, include an [independent review](en/SDD/skills/independent-review.md) and the results of a [mutation check](en/SDD/skills/probe-with-mutation.md).

A human checks the journal against the requirements and the [definition of done](en/SDD/specs/definition-of-done.md). On acceptance, they record the decision for the reviewed revision, set `requirements.md` to `done`, and update the index.

## Working with others

Agree on the scope of each change before starting. Check the shared branch and journals for assignments. Two contributors may have different versions of the plan. If either of you needs to change a shared file or contract, agree on the order of work and update both copies before starting the next task.

## License

[Apache License 2.0](LICENSE).
