# Streaming execution and checkpoint recovery

| Boundary | Contract |
| --- | --- |
| Requirements | AS04 AS09 |
| Input | Frozen source/plan digests, allocated IDs and configured limits |
| Output | Resumable staged destination with exact work counters |

```mermaid
stateDiagram-v2
    [*] --> ALLOCATING
    ALLOCATING --> STREAMING
    STREAMING --> CHECKPOINTED
    CHECKPOINTED --> STREAMING: verify prefix and resume
    STREAMING --> VERIFYING
    VERIFYING --> VERIFIED
    STREAMING --> INCOMPLETE: limit or cancellation
    VERIFYING --> FAILED: mismatch
```

## Operation

1. Stream at most one 64 KiB chunk per read buffer per worker, with bounded record pages and at most two workers. Count records, logical references, streamed bytes and distinct stored chunks separately, so duplicate data does not exaggerate progress.

2. Persist a checkpoint after its staged files are flushed and verified, then commit the cursor, counters and expected digests together with the checkpoint receipt. Stage files are content-addressed, so a crash between file flush and the database commit leaves a harmless unreferenced file.

3. On restart reopen the same job, compare source and plan digests, verify the durable checkpoint prefix and staged chunk bytes, and continue from its committed cursor. Remove or revalidate any suffix beyond that cursor. Reject checkpoint identity mismatch before processing more data.

4. Check cancel, elapsed time, byte, memory, operation and disk budgets after each bounded record or chunk step and before publication. Final outcomes include CANCELLED, INCOMPLETE with a configured limit, FAILED and VERIFIED. Limit results retain exact progress and stay unselected.

## Failure and evidence

A checkpoint is permission to resume the same snapshot. It does not approve the destination or indicate verification completed.

Callers keep the exact input, configuration and rule revision in all saved evidence. Use [acceptance](../acceptance-plan.md) to track independent checks, including resource ceilings and interrupted writes.
