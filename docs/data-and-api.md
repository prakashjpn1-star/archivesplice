# Data and API contracts

```mermaid
erDiagram
    ARCHIVE ||--o{ LOGICAL_OBJECT : holds
    LOGICAL_OBJECT ||--o{ OBJECT_REFERENCE : links
    BLOB ||--o{ BLOB_CHUNK : orders
    MIGRATION_RUN ||--o{ IDENTITY_MAP : allocates
    MIGRATION_RUN ||--o{ RESIDUAL : retains
    MIGRATION_RUN ||--o{ CHECKPOINT : resumes
    MIGRATION_RUN ||--o| VERIFICATION : checks
    VERIFICATION ||--o{ PUBLICATION : supports
```

The [SQLite schema](../database/schema.sql) models immutable inputs and results, mutable workspace pointers, review, commands, audit and export identity. Application transactions enforce domain relationships and role checks. Numeric domain values use integer counts or the exact string/rational representations specified in [JSON Schemas](../schemas/README.md).

All routes use the /v1 prefix. Mutating requests use [the command envelope](../schemas/shared/command-envelope.schema.json). Relevant expected_revision guards the target whose selection can change. For job publication, also recheck the job's pinned input.

| Method | Route | Purpose |
| --- | --- | --- |
| POST | /imports/preview | Validate bytes, schema, graph and chunks without selection |
| POST | /archives | Commit verified preview at expected base revision |
| POST | /migration-plans | Type-check operation sequence and inverse routes |
| POST | /migration-runs | Stage a run pinned to source and plan digests |
| GET | /migration-runs/{id}/progress | Report counts, distinct bytes, checkpoint cursor and status |
| POST | /migration-runs/{id}/resume | Verify checkpoint prefix and continue pinned work |
| POST | /migration-runs/{id}/verify | Run independent forward and inverse verification |
| POST | /migration-runs/{id}/review | Record a decision against exact verified digests |
| POST | /publications | Select only a complete checked current destination |
| GET | /publications/{id} | Open immutable manifest and release evidence |

GET /commands/{id} resolves the original receipt after refresh or lost response. GET /jobs/{id} returns pinned input, counters, limits and state. POST /jobs/{id}/cancel requests cancellation at the documented safe checkpoint. Reads page against a pinned revision. Exact domain diagnostics identify affected IDs, expected facts and blockers. Return INVALID_INPUT for malformed domain data, COMMAND_CONFLICT for changed retries, VERSION_CONFLICT for stale targets, and LIMIT for a budget cutoff.

An actor identifier must agree with the local session and permitted operation. Escape authored/imported text and restrict file reads to a managed root. Package paths are normalised relative paths. Reject unknown versions and ambiguous values before making a state change.
