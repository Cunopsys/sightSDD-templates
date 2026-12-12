---
id: resources
status: draft
owner: "{{OWNER}}"
---

# Resource registry

A resource is a part of the project with a designated owner. The team uses the registry to identify who a change affects and which tasks cannot run in parallel. Maintain the registry in `SDD/specs/resources.md`. Replace the sample row below with project data.

| ID | Resource | Responsibility | Depends on | Owner | Status |
|---|---|---|---|---|---|
| cmp:catalog | Catalog | List products | — | {{OWNER}} | active |

## Choosing an ID

Use `kind:name`, where `name` is a short name in lowercase Latin letters with hyphens between words. Define resource boundaries by responsibility and lifecycle. Two modules that can change independently need separate rows.

| Kind | Meaning |
|---|---|
| `cmp` | Component or module |
| `db` | Data store or schema |
| `env` | Environment |
| `pipeline` | Build or deployment pipeline |
| `secret` | Secret name without its value |
| `system` | Entire system |
| `doc` | Document or set of rules |
| `data` | Dataset |
| `contract` | Data exchange format or interface |
| `service` | Individual service or external project dependency |

## Updating the registry

1. Compare the ID and scope of responsibility with existing entries. A specification author may propose a new resource. Agree on changes to an existing entry with its owner.
2. Separate direct dependencies with commas or enter “—” if there are none. Check that each ID exists in the registry, is unique and does not reference itself. Also identify the entries that depend on the resource being changed.
3. Set the registry status to `in-review` and send it to the owners. Before using a new entry for the first time, obtain their consent and separate human approval of the registry under the [decision process](../approvals/README.md). A registry-only change does not require another Gate 1.
4. List active IDs in the `resources` field of the plan or short specification, for example `[cmp:catalog]`. To narrow the list for a task, use the field `(resources: cmp:catalog)`. Without that field, all resources in the plan apply.
5. Before assigning a task, check its resources and dependencies against the [index](INDEX.md) and the latest assignments in the journals. If they overlap, a human agrees on the order of work with those involved and records it in the journals of the affected specifications.

Keep retired resources in the registry with the status `deprecated`. Never reuse their IDs for other resources. Check again for duplicates and broken references when merging branches.
