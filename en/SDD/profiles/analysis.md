---
class: analysis
resource_kinds: [doc, data, system, contract]
gates: [gate2, gate3, gate4]
dod: [analysis]
---

# Analysis and research

Use `analysis` when a product, technology or data decision depends on the answer to a question. Before gathering evidence, identify who needs the answer and how you will know that you have enough evidence.

## Conducting research

1. Formulate one main question. State your hypotheses, alternative explanations and observations that could disprove your conclusion.
2. List the documents and datasets in the plan. Agree on access limits, retention periods and anonymization. Follow the approved read policy when querying production data. Exclude identifying details from the report.
3. For each finding, record the source, date of collection and verification method. Separate observations from assumptions. Identify gaps that could change the answer.
4. Present the answer, evidence, limitations and recommendations in `SDD/specs/<type>-<slug>/report.md`. If the evidence is insufficient, document the uncertainty and propose a specific next check.
5. Recommend closing the relevant question, starting an initiative or creating a child specification. Prepare any changes to the core PRD using the [amendment procedure](../prd/prompts/amend.md) and submit them to the product owner.

## What to submit for acceptance

For Gate 4, prepare the journal and report. Apply the [general and profile-specific completion criteria](../specs/definition-of-done.md). A human records the [decision](../approvals/README.md) for the verified revision.
