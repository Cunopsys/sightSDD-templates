# AGENTS.md — точка входа агента

Read `SDD/AGENTS.md` and follow it — that file is the complete instruction set
for this repository's Spec-Driven Development process (slug identity, resources,
task classes, coordinated execution).

**Path note:** `SDD/AGENTS.md` writes paths relative to `SDD/` (`specs/`,
`prd/`, `adr/`, `profiles/`). From this repository root prefix them with `SDD/`:

```
sdd validate                              # or: python -m sddcp validate
sdd new <type> <slug> --owner <user>
sdd approve <ID> gate2 --by <name>        # run by a human (or MR + CODEOWNERS)
sdd coord ready                           # same as the MCP tool `ready`
```

**MCP tools** (auto-registered via `.mcp.json` when working from this directory):

| Server | Tools | Purpose |
|---|---|---|
| `sdd-graph` | `impact, why, history, trace, orphans, lessons, graph_status, graph_query` | knowledge: what depends on what, why, what was decided |
| `sdd-coord` | `ready, claim, renew, release, list_leases, changes, allocate, emit, coord_status` | coordination: what to take now, who holds what, what changed |

Start any session with `graph_status` + `coord_status` + `changes(cursor)`, then
`ready()`; every task is `claim` → work → `release`. Layer docs: `docs/graph-schema.md`,
`docs/coordination-contract.md`.

**Commit convention:** code commits reference their spec — `spec: <type>-<slug>`
and `Lease: <lease_id>` (both enforced by the commit-msg hook, `[hooks] require_lease`;
docs-only commits exempt; a step outside a task — `spec: none`).
