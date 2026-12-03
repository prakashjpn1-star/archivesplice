# Operation and delivery

Use an installed offline Linux toolchain and bind the local service to loopback. Set SQLite foreign keys on every connection, WAL, a bounded busy timeout and a documented durability setting. Use a single writer transaction for command, receipt and audit; jobs use pinned inputs outside it. Start with at most 1 GiB process RSS and two workers. Bound input, elapsed time, operations, output bytes and diagnostics.

Proposed scale is 100,000 records and 1 GiB unique payload. Exercise the mandatory 100 MiB streaming fixture, a disk-limit failure and a 10,000-record planning target below ten seconds. Report records/second and bytes/second separately. Peak RSS and staging/residual size are independent limits.

## Recovery and handover

Stage outputs in the managed workspace, flush and verify complete files, then select the manifest atomically. Store a fixed approved payload in SQLite to recover interrupted file exports. A stale, incomplete or failed run retains the current selected manifest. Back up using a consistent SQLite snapshot with a pinned referenced-file set. Restore to an empty directory and compare references and digest-verified bytes before admitting edits. Package restoration also works without the old SQLite database.

Proposed future commands are python -m archivesplice serve, backup, restore and verify-package. Their exact flags, runtime source and observed evidence belong to the implementation release. Measure five fixed runs and record machine, interpreter, input sizes, digests, seed, limits, median, slowest and peak RSS.

## Milestones

1. Canonical format reader and direct reference transformer

2. Typed plan language, identity allocation and role maps

3. Streaming output, permitted residuals and inverse reconstruction

4. Durable checkpoints and verification reports

5. Approval, atomic export and empty-directory chain restore
