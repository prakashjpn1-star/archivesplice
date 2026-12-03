# Product and software requirements

Change the shape of an archive while keeping its objects, references and original bytes recoverable. A maintainer can see where each record will move and a reviewer can prove what survived before selecting the result.

The baseline uses its own typed archive format and a closed migration language. Adapters and new operations need separate inverse contracts. Generated records and bytes model the workflow without a live collection.

A complete result restores from an exported package in a fresh directory. It reproduces each retained predecessor from the selected destination and permitted step residuals, then compares canonical manifests and every blob byte.

| ID | Mandatory behaviour |
| --- | --- |
| AS01 | Import and validate canonical manifests, schemas, IDs, cyclic logical references and chunked payload integrity without selecting partial archives. |
| AS02 | Type-check declarative migration plans and inverses; reject field collisions, unsupported operations and ambiguous reference routes. |
| AS03 | Allocate deterministic destination identities and rewrite all references in two passes while preserving distinct logical objects. |
| AS04 | Execute migration in bounded-memory batches with a disk-backed index and exact progress accounting. |
| AS05 | Produce minimal declared residuals for non-recoverable fields and reject forbidden full-source or unchanged-field residual copies. |
| AS06 | Independently verify forward schema/identity semantics and reconstruct the complete original archive from destination plus allowed residuals. |
| AS07 | Compose at least three migration versions and verify both each step and the complete reverse chain. |
| AS08 | Review a migration impact report and publish only a fully verified destination tied to exact source, plan and residual digests. |
| AS09 | Resume verified checkpoints, reject changed-source resumes and preserve selection under retries, cancellation and process interruption. |
| AS10 | Export a complete migration chain that restores its selected version and reconstructs every retained predecessor offline. |

## Deployment and scale

The local browser and headless acceptance harness share application services. Use the installed Python standard library, SQLite and packaged browser assets on one offline Linux CPU desktop. Multiple browser sessions exercise edit conflicts and review. Verify the actual toolchain before implementation.

Proposed scale is 100,000 records and 1 GiB unique payload. Exercise the mandatory 100 MiB streaming fixture, a disk-limit failure and a 10,000-record planning target below ten seconds. Report records/second and bytes/second separately. Peak RSS and staging/residual size are independent limits.

See the [offline operating contract](engineering-contracts.md) and [acceptance plan](acceptance-plan.md) for exact arithmetic, idempotent commands, cancellation, resource limits and failure recovery.
