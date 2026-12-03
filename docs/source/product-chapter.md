# ArchiveSplice source chapter

## Project description and intended users

I want to build ArchiveSplice for digital collection maintainers who need to change an archive's structure without losing its contents, references or ability to reconstruct an earlier version. The project will use generated collections in its own documented archive format. A maintainer can plan a schema migration, inspect its effects, execute it in bounded batches and verify the result before selecting it.

What excites me is proving that a migration preserved meaning and bytes, rather than accepting a successful exit code as evidence. A split record can break incoming references, two identical files can still represent different logical objects, and a restart halfway through a large migration can leave a misleadingly complete-looking destination.

The main parts are the archive reader, schema and migration language, identity/reference rewrite planner, streaming executor, inverse reconstruction checker and atomic publication system. I want to expand it towards long chains of format changes where a maintainer can explain and reverse each transition independently.

## Complete workflow and records

A maintainer imports a generated archive containing typed metadata records, logical references and binary payloads. The application validates it and freezes a source snapshot. The maintainer selects an explicit migration plan and reviews the identity mapping, dropped-field residuals and expected destination. Execution writes an unselected destination in checkpoints. An independent verifier checks the forward result and rebuilds the source from destination plus permitted residuals. Only a verified complete destination can be published.

Core records are archive version, schema, logical object ID, typed field, reference role, blob digest, chunk record, migration step, identity mapping, residual record, checkpoint, verification result and selected manifest. Several logical objects may point to the same physical blob; their identities must remain distinct.

## Reversibility contracts and hard core

The baseline archive is a canonical UTF-8 JSON manifest plus content-addressed binary chunks of at most 64 KiB, except a final shorter chunk. Manifest records are sorted by exact ID bytes; Unicode text is preserved without normalisation. Validate canonical serialisation on import. Logical references may form cycles. Blob lengths, ordered chunk lists and whole-blob digests are explicit. Hashing checks routine data integrity; it does not replace a byte comparison during mandatory round-trip tests.

The migration language is declarative and closed. Supported operations are rename field, rename record kind, split a record into declared output kinds, exact rational unit conversion, move a field between explicitly mapped records, and retire a field into a typed residual. Arbitrary executable callbacks are outside scope. A plan declares source and target schema versions, operation order, field types, reference routing and an inverse for each operation. Reject ambiguous overwrites or incompatible inverse requirements during planning.

Allocate all destination identities before resolving references. New IDs derive deterministically from source ID, operation ID and output role. For a split record, every incoming reference role must name the intended output role. An ambiguous reference blocks the plan. Rewrite cycles through the allocated identity table without recursive duplication. A migration must preserve distinct logical objects even when their payload bytes are equal.

Residuals hold only information that the chosen forward operation cannot recover, such as retired field values or the declared pre-conversion representation. Each residual records its source field, type, operation and reason. Unchanged fields and complete opaque copies of the source archive are not permitted residuals. Unchanged binary chunks may be shared between versions. The verifier must reconstruct the canonical original manifest and every original blob using only the destination and permitted residuals in a fresh directory.

Execution uses a disk-backed identity/reference index and streams payload chunks. A checkpoint becomes durable only after its corresponding files and receipt are committed. Resume verifies the source and plan digests and validates staged chunks before continuing. A verification failure keeps the destination unselected. Multi-step migration chains retain per-step inverse evidence; successfully inverting the latest step alone does not prove the complete chain.

## Mandatory functional requirements

- AS01 Import and validate canonical manifests, schemas, IDs, cyclic logical references and chunked payload integrity without selecting partial archives. (A01)

- AS02 Type-check declarative migration plans and inverses; reject field collisions, unsupported operations and ambiguous reference routes. (A02)

- AS03 Allocate deterministic destination identities and rewrite all references in two passes while preserving distinct logical objects. (A02, A03)

- AS04 Execute migration in bounded-memory batches with a disk-backed index and exact progress accounting. (A04)

- AS05 Produce minimal declared residuals for non-recoverable fields and reject forbidden full-source or unchanged-field residual copies. (A03, A05)

- AS06 Independently verify forward schema/identity semantics and reconstruct the complete original archive from destination plus allowed residuals. (A03, A05)

- AS07 Compose at least three migration versions and verify both each step and the complete reverse chain. (A05)

- AS08 Review a migration impact report and publish only a fully verified destination tied to exact source, plan and residual digests. (A06)

- AS09 Resume verified checkpoints, reject changed-source resumes and preserve selection under retries, cancellation and process interruption. (A07)

- AS10 Export a complete migration chain that restores its selected version and reconstructs every retained predecessor offline. (A08)

## Browser experience

Provide archive/schema inspection, a migration plan editor, identity/reference preview, residual report, progress/checkpoint view and verification comparison. Show counts and bytes separately for logical objects, unique blobs and physical chunks. A failed reference must open its source role and planned destination. Keep VERIFIED, FAILED, RUNNING and INCOMPLETE visibly distinct.

## Acceptance cases

- AS-A01 Reject duplicate IDs, non-canonical manifests, missing chunks, incorrect lengths and dangling references. Accept a valid cyclic reference graph without duplicating its records or recursing indefinitely.

- AS-A02 Plan a field rename collision and an ambiguous split reference; both must fail before execution. A valid split with explicit role routing must produce the same destination IDs on repeated planning.

- AS-A03 On 300 generated small graphs, including cycles and shared blobs, independently compare the forward migration and inverse result. Distinct objects with equal bytes remain distinct; the reconstructed source manifest and payload bytes match exactly.

- AS-A04 Migrate a generated 100 MiB payload collection while measuring peak memory and progress totals. Chunks are bounded and the executor must not read an entire blob into memory. Force a configured disk/output limit and retain an incomplete unselected destination.

- AS-A05 Exercise a three-version chain with splitting, field retirement and exact unit conversion. Validate allowed residuals against operation declarations, reject an injected unchanged-field copy, and rebuild the original from the final destination and chain residuals alone.

- AS-A06 Complete a maintainer/reviewer walkthrough. Corrupt one migrated reference and one residual separately; verification must block selection in both cases. A verified corrected run produces a complete manifest.

- AS-A07 Terminate after identity allocation, chunk writing and verification in separate runs. Resume each permitted checkpoint; changed source or plan digests must reject resume. Retrying publication cannot create a second selected effect.

- AS-A08 Export the chain, remove the working database and restore in a fresh directory. Independently reconstruct every retained predecessor and compare canonical manifests and all blob bytes, not only aggregate counts.

## Delivery, targets and expansion

Build formats and the independent transformer first, then typed plans, reference rewriting and inverses. Add streaming/recovery before review and export. Proposed scale is 100,000 records and 1 GiB unique payload; the mandatory memory fixture is 100 MiB. Enforce an explicit staging/residual disk budget. Target 10,000-record planning below ten seconds and measure streaming throughput separately. Later adapters and operations need their own inverse contracts.
