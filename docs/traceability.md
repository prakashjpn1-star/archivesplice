# Requirement traceability

| Requirement | Expected behaviour | Component designs | Acceptance |
| --- | --- | --- | --- |
| AS01 | Import and validate canonical manifests, schemas, IDs, cyclic logical references and chunked payload integrity without selecting partial archives. | [Archive reader and canonical format](design/archive-reader.md) | AS-A01 |
| AS02 | Type-check declarative migration plans and inverses; reject field collisions, unsupported operations and ambiguous reference routes. | [Migration language and inverse planning](design/plan-language.md) | AS-A02 |
| AS03 | Allocate deterministic destination identities and rewrite all references in two passes while preserving distinct logical objects. | [Identity allocation and reference rewriting](design/reference-rewrite.md) | AS-A02, AS-A03 |
| AS04 | Execute migration in bounded-memory batches with a disk-backed index and exact progress accounting. | [Streaming execution and checkpoint recovery](design/streaming.md) | AS-A04 |
| AS05 | Produce minimal declared residuals for non-recoverable fields and reject forbidden full-source or unchanged-field residual copies. | [Independent forward and inverse verification](design/inverse-verification.md) | AS-A03, AS-A05 |
| AS06 | Independently verify forward schema/identity semantics and reconstruct the complete original archive from destination plus allowed residuals. | [Independent forward and inverse verification](design/inverse-verification.md) | AS-A03, AS-A05 |
| AS07 | Compose at least three migration versions and verify both each step and the complete reverse chain. | [Independent forward and inverse verification](design/inverse-verification.md) | AS-A05 |
| AS08 | Review a migration impact report and publish only a fully verified destination tied to exact source, plan and residual digests. | [Review publication and empty-workspace restore](design/release.md) | AS-A06 |
| AS09 | Resume verified checkpoints, reject changed-source resumes and preserve selection under retries, cancellation and process interruption. | [Streaming execution and checkpoint recovery](design/streaming.md) | AS-A07 |
| AS10 | Export a complete migration chain that restores its selected version and reconstructs every retained predecessor offline. | [Review publication and empty-workspace restore](design/release.md) | AS-A08 |

The [shared contract](engineering-contracts.md) covers environment, atomic imports, revision races, retry, cancellation, restart, empty-workspace restore and browser/headless parity. The [status report](acceptance-report.md) records which cases have run.
