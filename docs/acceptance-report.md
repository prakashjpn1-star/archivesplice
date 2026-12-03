# Acceptance evidence

Implementation and measured evidence are pending. Every source check is listed below with its current status. Record the real command, selected input and software digests, expected result, seed and observed evidence when the implementation runs each case.

| Check | Expected result | Status | Observed evidence |
| --- | --- | --- | --- |
| AS-A01 | Reject duplicate IDs, non-canonical manifests, missing chunks, incorrect lengths and dangling references. Accept a valid cyclic reference graph without duplicating its records or recursing indefinitely. | NOT RUN | Pending implementation |
| AS-A02 | Plan a field rename collision and an ambiguous split reference; both must fail before execution. A valid split with explicit role routing must produce the same destination IDs on repeated planning. | NOT RUN | Pending implementation |
| AS-A03 | On 300 generated small graphs, including cycles and shared blobs, independently compare the forward migration and inverse result. Distinct objects with equal bytes remain distinct; the reconstructed source manifest and payload bytes match exactly. | NOT RUN | Pending implementation |
| AS-A04 | Migrate a generated 100 MiB payload collection while measuring peak memory and progress totals. Chunks are bounded and the executor must not read an entire blob into memory. Force a configured disk/output limit and retain an incomplete unselected destination. | NOT RUN | Pending implementation |
| AS-A05 | Exercise a three-version chain with splitting, field retirement and exact unit conversion. Validate allowed residuals against operation declarations, reject an injected unchanged-field copy, and rebuild the original from the final destination and chain residuals alone. | NOT RUN | Pending implementation |
| AS-A06 | Complete a maintainer/reviewer walkthrough. Corrupt one migrated reference and one residual separately; verification must block selection in both cases. A verified corrected run produces a complete manifest. | NOT RUN | Pending implementation |
| AS-A07 | Terminate after identity allocation, chunk writing and verification in separate runs. Resume each permitted checkpoint; changed source or plan digests must reject resume. Retrying publication cannot create a second selected effect. | NOT RUN | Pending implementation |
| AS-A08 | Export the chain, remove the working database and restore in a fresh directory. Independently reconstruct every retained predecessor and compare canonical manifests and all blob bytes, not only aggregate counts. | NOT RUN | Pending implementation |

The [shared evidence schema](../schemas/shared/acceptance-evidence.schema.json) covers actual results and measurements. Run mandatory correctness before performance. Use five measured runs and record machine, interpreter, fixture size, seed, limits, median, slowest and peak RSS. Retain failures and limits.
