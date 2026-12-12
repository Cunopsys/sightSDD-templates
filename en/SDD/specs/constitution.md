---
id: constitution
status: draft
owner: "{{OWNER}}"
---

# Project constitution

Document the technical principles the team uses to evaluate plans and results. A human approves them at Gate 1. For subsequent changes, give the reason, identify the affected decisions and the owner, return the document to `in-review` and seek approval again. Record significant decisions in `SDD/adr/`.

## Technologies and versions

| Area | Technology and version |
|---|---|
| Language | {{LANGUAGE_AND_VERSION}} |
| Framework | {{FRAMEWORK_AND_VERSION}} |
| Database | {{DATABASE_AND_VERSION}} |
| Dependency management | {{PACKAGE_MANAGER}} |

## Architectural principles

- {{ARCH_PRINCIPLE_1}}
- {{ARCH_PRINCIPLE_2}}

Reference related product principles by their `AP-NN` IDs from `SDD/prd/core.md`.

## Quality checks

- Testing approach — {{TESTING_APPROACH}}.
- Minimum coverage and measurement method — {{COVERAGE_PERCENT}}%, {{COVERAGE_METHOD}}.
- Scenarios to test before acceptance — {{TESTING_STRATEGY}}.

Keep the build, test and lint commands in the project rules in `SDD/AGENTS.md`.

## Coding standards

- Formatting — {{FORMATTER}}.
- Linting — {{LINTER}}.
- {{CODE_STANDARD_1}}
- {{CODE_STANDARD_2}}

## Security

- {{SECURITY_RULE_1}}
- Keep secret values out of code, documents, logs and Git history.
- For web applications, identify the OWASP Top 10 risks that apply to the project and explain how the team addresses them.

## Performance limits

| Metric | Workload and measurement window | Acceptable limit |
|---|---|---|
| {{METRIC}} | {{WORKLOAD}} | {{PERF_BUDGET_1}} |
