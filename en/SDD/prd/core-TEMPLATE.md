---
id: prd-core
status: draft
owner: "{{OWNER}}"
created: "{{DATE}}"
---

# Core PRD — {{PRODUCT_NAME}}

Copy this template to `SDD/prd/core.md`. Use it to explain the problem, the value of the product and its scope. Keep detailed requirements in specifications and link them to the core PRD by ID.

Keep entry numbers stable. Mark obsolete entries `deprecated`. Follow the [amendment procedure](prompts/amend.md) to revise an approved core PRD.

## 1. Problem

{{PROBLEM_STATEMENT}}

Include observations, dates and sources. If no data is available yet, add a question about how to obtain it.

## 2. Solution

In one paragraph, explain what changes for the user and why it matters.

{{SOLUTION_SUMMARY}}

## 3. Measurable goals

| ID | Metric | Baseline | Target | Deadline or time window | Measurement method and source | Status |
|---|---|---|---|---|---|---|
| KPI-01 | {{KPI_NAME}} | {{BASELINE}} | {{TARGET}} | {{WINDOW}} | {{METHOD}} | active |

## 4. Users and their needs

| ID | Persona | Who they are | Key need | Status |
|---|---|---|---|---|
| PS-01 | {{PERSONA}} | {{WHO}} | {{NEED}} | active |

People outside the target audience — {{NON_TARGET_USERS}}.

## 5. Product non-goals

| ID | What we deliberately exclude | Reason | Status |
|---|---|---|---|
| NG-01 | {{NON_GOAL_1}} | {{REASON_1}} | active |
| NG-02 | {{NON_GOAL_2}} | {{REASON_2}} | active |
| NG-03 | {{NON_GOAL_3}} | {{REASON_3}} | active |

## 6. Product principles

| ID | Principle | Rationale | Status |
|---|---|---|---|
| AP-01 | {{PRINCIPLE}} | {{RATIONALE}} | active |

Keep technical standards in `SDD/specs/constitution.md`.

## 7. Constraints

| ID | Constraint | Source | Status |
|---|---|---|---|
| CON-01 | {{CONSTRAINT}} | {{SOURCE}} | active |

## 8. Glossary

| Term | Definition |
|---|---|
| {{TERM}} | {{DEFINITION}} |

## 9. Risks

| ID | Risk | Probability | Impact | Mitigation | Status |
|---|---|---|---|---|---|
| RISK-01 | {{RISK}} | {{PROBABILITY}} | {{IMPACT}} | {{MITIGATION}} | open |

## 10. Open questions

| ID | Question | Owner | Deadline | Blocks approval | Status and answer |
|---|---|---|---|---|---|
| OQ-01 | {{QUESTION}} | {{OWNER}} | {{DEADLINE}} | {{BLOCKING}} | open |

Mark each answered question `resolved` and link to the answer. Resolve all blocking questions before PRD approval.
