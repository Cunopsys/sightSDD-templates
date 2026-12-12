---
id: architecture
status: draft
owner: "{{OWNER}}"
---

# System architecture

Prepare this description for Gate 1 along with the [constitution](constitution.md) and project rules. Create an [architecture decision record](../adr/TEMPLATE.md) for each decision with significant consequences.

## System boundaries

{{SYSTEM_DESCRIPTION}}

Identify the users and main components. Show how a sample request moves through the system. Explain where each component’s responsibility ends and where the system stores state.

## Resources

The [resource registry](resources.md) lists IDs, owners and relationships. It requires separate approval. List the key components here by ID and explain how they interact.

{{COMPONENTS_AND_FLOWS}}

## Data

{{DATA_OVERVIEW}}

Describe the main entities, where the system stores them and when it deletes them. Include detailed data models for individual changes in the corresponding specification plans.

## External integrations

| System | Protocol | Direction | Purpose | Behavior on failure |
|---|---|---|---|---|
| {{SYSTEM}} | {{PROTOCOL}} | {{DIRECTION}} | {{PURPOSE}} | {{FAILURE_BEHAVIOR}} |

## Observability

| What we collect | Where to find it |
|---|---|
| Logs | {{LOGGING_STACK}} |
| Metrics | {{METRICS_STACK}} |
| Traces | {{TRACING_STACK}} |

## File structure

```text
{{FILE_TREE}}
```
