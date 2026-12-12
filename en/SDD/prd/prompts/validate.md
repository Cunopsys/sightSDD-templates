# Independent document review

Give the current text and its source material to a reviewer who did not draft it. The review can cover `SDD/prd/core.md`, an initiative charter, `requirements.md` or a quick specification in `spec.md`. Save the report alongside the document, for example in `SDD/prd/validation-YYYYMMDD.md`.

Record the reviewer, date, document path and full SHA of the commit under review. Support each comment with a quotation or identify the exact place where information is missing. If the evidence is insufficient, specify what remains unknown.

## What to check

1. **Completeness.** For the core PRD, check the evidence for the problem, metrics and baselines, personas, product scope, risks, and owners and deadlines for open questions. For an initiative, check its links to the PRD and the order of dependent work. For a specification, compare the requirements with the acceptance criteria.
2. **Conflicts.** Compare goals with product scope, principles with constraints and risks with the chosen solution. For a specification, check consistency with the project constitution and whether the stated metrics can be measured.
3. **Hidden assumptions.** Identify technical, business and organizational assumptions. For each, describe the consequences if it proves false and how to test it.
4. **Readiness.** Identify blocking questions and give an observable condition for closing each one. If you find no issues, state which areas you checked and the limits of the review.

## Report structure

| Section and quotation | Issue | Effect on the decision | What to change and how to verify it |
|---|---|---|---|

| Statement | Conflicting statement | Reason for the conflict |
|---|---|---|

| Assumption | Consequence if false | How to test it |
|---|---|---|

End the report with a list of required changes and one conclusion.

- **Ready for review** — no obstacles to a human decision were found.
- **Revision needed** — the listed changes can be verified without reconsidering the underlying idea.
- **Cannot be approved yet** — the decision depends on missing data or the resolution of a fundamental conflict.

The reviewer makes a recommendation. A human makes the final decision under the [approval rules](../../approvals/README.md).
