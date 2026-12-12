# Drafting the core PRD

Draft `SDD/prd/core.md` using the [core PRD template](../core-TEMPLATE.md). Use the product idea, available evidence and discussion outcomes. If the project already has an approved core PRD, prepare an [amendment](amend.md) and preserve the existing document.

## Workflow

1. Read all the material. Identify the problem, target audience, observations, desired effect and constraints.
2. If the problem or the intended users are unclear, ask up to five questions in a single list and wait for answers. For a deeper discussion, use the [clarification guide](clarify.md).
3. Complete all ten template sections. Start each ID sequence at 01. Use `KPI-01`, `PS-01`, `NG-01`, `AP-01`, `CON-01`, `RISK-01` and `OQ-01` for metrics, personas, non-goals, principles, constraints, risks and questions respectively.
4. Separate confirmed information from assumptions. Turn gaps into open questions with an owner, deadline and indication of whether the document can be approved before the answer is known.
5. Save the result as `draft`. Remove unfilled template fields. Submit the text for [independent review](validate.md). Once the blocking issues have been resolved, ask a human to approve the PRD.

## Quality criteria

- Support the problem statement with evidence and sources. Where data is missing, describe the gap and how to fill it.
- Each goal needs a numerical baseline, target, deadline, unit and measurement method. If the baseline is unknown, record an open question before the goal is approved.
- Name at least three specific capabilities that are outside the product's scope and explain why.
- Distinguish user tasks from implementation choices. Scenarios, requirements and acceptance criteria belong in specifications. Record technical decisions in `SDD/specs/architecture.md` and `SDD/specs/constitution.md`.
- Aim for 60–150 lines that take about five minutes to read.
