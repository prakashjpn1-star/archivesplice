# Review publication and empty-workspace restore

| Boundary | Contract |
| --- | --- |
| Requirements | AS08 AS10 |
| Input | Pinned complete verified run, review decision and current workspace revision |
| Output | Approved publication and self-contained restore chain |

```mermaid
sequenceDiagram
    actor R as Reviewer
    participant S as SQLite service
    participant F as File publisher
    R->>S: Approve exact verified migration revision
    S-->>R: Immutable receipt and payload identity
    S->>F: Export complete chain and referenced chunks
    F->>F: Verify flush and select complete manifest
```

## Operation

1. Review the counts, reference routes, residual bytes and independent checker result. Receipt identity includes the source, plan, destination, residual and verification digests. Recheck the current revision before recording approval; a stale verified job remains a historical preview.

2. Persist the approved immutable payload, audit and command receipt in a short SQLite transaction. Stage all chain manifests, typed plans, inverse evidence, maps, residuals, schemas and referenced chunks. Verify digests, flush the files and select the complete manifest atomically.

3. Count domain approval and export selection separately in the UI. If the process exits after approval and before export selection, retry from the stored payload and command receipt. The previous selected manifest stays available.

4. Restore by reading only the package into an empty directory. Verify paths/digests, rebuild metadata indexes, open the selected destination, then reconstruct each predecessor with the step evidence and byte checks. The original database is unnecessary.

## Failure and evidence

A partial migration, failed checker, unresolved review or stale job cannot replace a complete selected archive.

Callers keep the exact input, configuration and rule revision in all saved evidence. Use [acceptance](../acceptance-plan.md) to track independent checks, including resource ceilings and interrupted writes.
