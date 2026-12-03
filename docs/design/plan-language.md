# Migration language and inverse planning

| Boundary | Contract |
| --- | --- |
| Requirements | AS02 |
| Input | Pinned schema versions and ordered declarative operations |
| Output | Typed executable plan with inverse and residual allowance |

```mermaid
flowchart LR
    Plan[Ordered operations] --> Types[Check schema after every operation]
    Types --> Routing[Resolve incoming role routes]
    Routing --> Inverse[Check inverse and residual allowance]
    Inverse --> Ready[Pin typed plan or report blockers]
```

## Operation

1. The allowed operations are RENAME_FIELD, RENAME_KIND, SPLIT, CONVERT_UNIT, MOVE_FIELD and RETIRE_FIELD. Each operation names the source fields/kinds, destination fields/kinds, reference routing and inverse. Resolve each operation against the schema state produced by the previous one. Reject collisions at any step, unknown fields or callbacks.

2. A split partitions source fields among declared output roles. Specify each incoming reference mapping by its source kind and reference field/role. A move declares a unique record mapping and requires an unoccupied destination field. Missing or many-to-one ownership without a lossless inverse blocks planning.

3. Convert rational units using a nonzero exact factor. The inverse divides by that factor. Record original representation only when it cannot be recovered from the chosen destination type; reject rounding that has no explicitly allowed inverse representation. A retired field declares its source type and residual slot.

4. Freeze the source schema, target schema, operation order, plan digest, allowed residual keys and identity allocation rule. Estimate output and disk upper bounds before work. Replanning the same input yields the same identities and diagnostics.

## Failure and evidence

Ambiguous overwrite, split route or inverse returns PLAN_BLOCKED before any destination writes.

Callers keep the exact input, configuration and rule revision in all saved evidence. Use [acceptance](../acceptance-plan.md) to track independent checks, including resource ceilings and interrupted writes.
