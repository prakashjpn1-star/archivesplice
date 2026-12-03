# Identity allocation and reference rewriting

| Boundary | Contract |
| --- | --- |
| Requirements | AS03 |
| Input | Validated source index and typed plan |
| Output | Complete destination map and resolved logical references |

```mermaid
flowchart LR
    O[All source object IDs] --> A[Pass one allocates destination IDs]
    A --> K[(Indexed identity map)]
    E[Logical references] --> B[Pass two resolves role]
    K --> B
    B --> D[Destination records and edges]
```

## Operation

1. Pass one scans logical IDs in canonical order and allocates all outputs before resolving any edge. Preserve IDs for one-to-one operations unless the plan explicitly creates a new role identity. Derive split IDs as a prefixed SHA-256 of canonical UTF-8 JSON array [source_id, operation_id, output_role]. Store the tuple with the result and reject an occupied ID with a different tuple.

2. Use unique indexes for allocation tuples and destination IDs. Keep parent operation provenance so the inverse can recover the original ID without guessing from the digest. Store the mapping as a structured package artefact, independent of payload deduplication.

3. Pass two scans original references, resolves each declared role to one destination record and writes the original edge as a rewritten logical link. Validate every target schema and cardinality. A cycle is processed by ordinary lookup, without depth-first duplication.

4. Use paged scans and indexed lookups, including for wide fan-out. Keep an independent count of source logical edges and allocated outputs by operation. Report exact source ID, role and selected target on each blocker.

## Failure and evidence

Duplicate output IDs or ambiguous references leave the preview or run unselected. Shared payloads never collapse records.

Callers keep the exact input, configuration and rule revision in all saved evidence. Use [acceptance](../acceptance-plan.md) to track independent checks, including resource ceilings and interrupted writes.
