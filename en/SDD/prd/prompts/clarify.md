# Clarifying questions

Read the initial notes before drafting the PRD, or review the draft core PRD, initiative or specification. For initial notes, prepare a discussion agenda. For a draft, list gaps in the document. Save the result alongside the source, for example in `SDD/prd/clarify-YYYYMMDD.md`.

Ask only questions that affect a decision and remain unanswered in the supplied material. Explain which choice depends on each answer.

## Areas to check

1. Users and value. Who needs the result and what happens without it?
2. Scope. What must be in the first release and what is deliberately excluded?
3. Failures. How should the product handle unavailable dependencies, invalid or empty data and concurrent changes?
4. Scale. What data volume, request rate and acceptable latency should we plan for? What units apply?
5. Data and permissions. Who has access, what personal data is needed, how long is it kept and what restrictions apply?
6. Dependencies. Which decisions by other teams, external systems and deadlines does the work depend on?

## Output format

| ID | Question | Area | When the answer is needed | What depends on the answer | Owner |
|---|---|---|---|---|---|

Use one of three deadlines for each answer.

- **Before approval** — the document cannot be approved without the answer.
- **Before planning** — the answer affects the Gate 3 decision. For `quick`, obtain it before Gate 2.
- **During implementation** — the decision can wait without putting the agreed scope at risk.

Propose entries for the open questions section. Continue the source document's `OQ-NN` sequence. Give each question a deadline and indicate whether it blocks approval.
