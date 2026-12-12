---
id: "{{ID}}"
type: ai
status: draft
origin: none
owner: "{{OWNER}}"
created: "{{DATE}}"
---

# AI feature — {{TITLE}}

> The ID matches the directory name in `SDD/specs/ai-<slug>/`. Set `origin` to an ID from the PRD, the path to an initiative, a reference in the form `incident:<id>` or `none`.
> Before Gate 2, remove unused template rows and resolve any questions that block the decision.

## Problem

{{PROBLEM}}

## User story US-01

As {{ROLE}}, I want {{CAPABILITY}} so that {{BENEFIT}}.

- Given {{PRECONDITION}}, when {{ACTION}}, then {{RESULT}}.
- Given that the model is unavailable, when {{ACTION}}, then {{FALLBACK_RESULT}}.

## Requirements

| ID | Requirement | Priority | User story |
|---|---|---|---|
| REQ-01 | {{REQUIREMENT}} | P0 | US-01 |
| REQ-02 | The agreed fallback takes effect if the model is unavailable or its response is unusable | P0 | US-01 |

## Response quality

Explain how to compare responses with the reference and how to assess ambiguous cases.

| ID | Quality metric | Measurement method | Threshold |
|---|---|---|---|
| AIQ-01 | {{QUALITY_METRIC}} | {{EVAL_METHOD}} | {{QUALITY_TARGET}} |
| AIQ-02 | Proportion of responses containing unsupported claims | {{FACT_CHECK_METHOD}} | ≤ {{ERROR_LIMIT}} |

## Latency and cost

| ID | Metric | Measurement conditions | Target |
|---|---|---|---|
| NFR-01 | p95 latency | {{WORKLOAD}} | {{LATENCY_TARGET}} |
| NFR-02 | Cost per 1000 requests | {{USAGE_PROFILE}} | ≤ {{COST_TARGET}} |

## Edge cases

| Scenario | Expected behavior | Priority |
|---|---|---|
| Response is empty or malformed | {{INVALID_BEHAVIOR}} | P0 |
| Input exceeds the context window | {{OVERFLOW_BEHAVIOR}} | P1 |
| Data contains unrelated instructions | {{UNTRUSTED_INPUT_BEHAVIOR}} | P0 |

## Out of scope

{{OUT_OF_SCOPE_1}}

## Open questions

| ID | Question | Owner | Due date | Status |
|---|---|---|---|---|
| OQ-01 | {{QUESTION}} | {{OWNER}} | {{DEADLINE}} | open |

## DONE

- [ ] The results meet the AIQ-01 and AIQ-02 thresholds on the agreed dataset.
- [ ] Checks cover the NFR-01 and NFR-02 limits, handling of unusable responses and operation without the model.
- [ ] `journal.md` records the check results and full commit hash. The `ai` criteria in `SDD/specs/definition-of-done.md` are met.
