# Independent forward and inverse verification

| Boundary | Contract |
| --- | --- |
| Requirements | AS05 AS06 AS07 |
| Input | Source specification, destination, identity map and typed step residuals |
| Output | Verification report with first divergence and chain evidence |

```mermaid
flowchart TD
    D[Staged destination] --> E[Compare forward semantics independently]
    R[Declared residuals] --> A[Reject extra or recoverable fields]
    E --> B[Reconstruct each predecessor in fresh directory]
    A --> B
    B --> C[Compare exact manifests and blob bytes]
    C --> O[Record verified or first divergence]
```

## Operation

1. Use a separate small direct transformer and logical graph comparator that do not call the production planner/executor. Compare independently expected IDs, typed fields, role edges and blob bytes against the staged forward output.

2. Validate residuals against exact operation allowances. Require one typed residual only where the inverse demonstrably needs it. Reject unchanged fields, duplicate keys, unknown operations and opaque source archive copies. Each entry names operation, source ID and field, prior type and reason.

3. In a fresh directory run inverse steps in reverse order. Resolve prior IDs using the structured allocation table, restore legitimate residual fields and reconstruct the canonical source manifest and ordered chunks. Compare manifest bytes and stream both sides of each blob for byte equality, independently of digest checks.

4. For a chain of at least three versions, verify each adjacent inverse and then rebuild every retained predecessor directly by chaining from the latest destination. Report first mismatch with the step, object, field or byte offset. Export digest evidence for each individual step, configuration and checker version.

## Failure and evidence

A verified final step does not verify its predecessors. Injected references or residuals fail independently; a digest match is supplementary to byte comparison.

Callers keep the exact input, configuration and rule revision in all saved evidence. Use [acceptance](../acceptance-plan.md) to track independent checks, including resource ceilings and interrupted writes.
