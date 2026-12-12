---
id: "{{ID}}"
doc: plan
status: draft
resources: []
---

# Plan — {{TITLE}}

> In `resources`, list the affected `kind:name` IDs from `SDD/specs/resources.md`. Explain why if the list is empty. Prepare `tasks.md` before Gate 3.

## Approach and model selection

{{APPROACH}}

| Parameter | Value |
|---|---|
| Primary model, version and hosting | {{MODEL}}, {{VERSION}}, {{HOSTING}} |
| Fallback model or reduced functionality | {{FALLBACK_MODE}} |
| Context limits, timeouts and retry limits | {{LIMITS}} |
| Comparison of alternatives | `SDD/adr/{{YYYYMMDD}}-{{SLUG}}.md` |

## Prompts and responses

- Prompt structure and location under version control — {{PROMPT_STRUCTURE}}, {{PROMPT_LOCATION}}.
- Response format, validation and error handling — {{OUTPUT_FORMAT}}.
- External dependencies — {{DEPENDENCY_1}}.

## Quality checks

- Dataset, version, number of examples and storage location — {{DATASET}}, {{VERSION_DATA}}, {{SIZE}}, {{DATASET_LOCATION}}.
- How to repeat the evaluation of AIQ-01 and AIQ-02 — {{EVAL_METHOD}}.
- Baseline metrics and comparison rules — {{BASELINE}}.
- Budget and usage profile — {{COST_BUDGET}}.

## Data and privacy

Specify what data the model receives, how you exclude unnecessary information and how long you retain the result.

{{DATA_SENT}}

{{PII_HANDLING}}

## Verification and rollback

Test the handling of recorded responses offline, the fallback scenario and the integration with {{INTEGRATION_SCOPE}}. After changing the model or prompt, repeat the evaluation on the agreed dataset.

- When to disable the feature or switch to fallback mode — {{ROLLBACK_TRIGGER}}.
- How to switch modes and verify the result — {{ROLLBACK_STEPS}}.

## Observability

| Metric | Alert threshold |
|---|---|
| p95 latency | {{LATENCY_LIMIT}} |
| Fallback response rate | {{FALLBACK_LIMIT}} |
| Cost per hour | {{HOURLY_LIMIT}} |
