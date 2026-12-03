# Shared engineering contracts

The reference deployment runs on one offline Linux CPU desktop with an installed Python standard library, SQLite and local HTML, CSS and JavaScript. Inventory the actual toolchain before building. Browser windows and the headless interface use the same application commands. Use original fictional Indian contexts and generated inputs. The core algorithm and independent checker are separate implementations.

## Exact data and canonical decisions

Stable IDs are independent of labels and sort order. Persist rational numbers as reduced numerator and positive denominator and use decimal strings on the JSON boundary as defined in domain schemas. Reject zero denominators and invalid values, and use exact arithmetic for checks. Persist time as integer UTC milliseconds. When displaying Indian Standard Time, label the timezone and retain UTC as the stored value.

Use canonical UTF-8 JSON for command hashes and packages unless the product defines a more specific byte format. Sort object keys by UTF-8 bytes and preserve semantic array order and exact source text. Reject duplicate keys, invalid Unicode scalars and unsupported schema versions. Encode wide integers as canonical decimal strings. Authoritative results carry exact input revisions, rule versions, configured limits and independent checker status.

## Commands and collaboration

Use an explicit authorised local actor and a stable command ID. Form the canonical application envelope from route, target, actor, expected revision and payload. Start a short SQLite write transaction, then read a previous receipt before rechecking fresh preconditions. Same command ID and payload returns the original receipt. A changed payload yields COMMAND_CONFLICT. A stale target yields VERSION_CONFLICT and identifies the current state. Commit domain changes, audit and receipt together. Read the stored receipt after a lost response or stale browser refresh.

Stage imports with row or record diagnostics and compare the pinned base revision during commit. An invalid batch selects nothing. Long jobs read immutable revisions outside the writer lock, check cancellation at bounded work steps and report the exact configured limit that stopped them. Budget input, time, operations, memory and output bytes, using two background workers and 1 GiB RSS as initial targets. A feasible result remains distinct from a proved optimum, and a limit cannot establish infeasibility.

## Publication and recovery

Recheck the workspace revision before accepting a review or selecting output. Persist an immutable approved payload in SQLite with its receipt, then export to a controlled staging directory. Verify lengths, SHA-256 digests and referenced files, flush where supported and atomically select the complete manifest. File export can resume from the approved payload, and failed, cancelled or incomplete jobs preserve the last complete package.

Use the SQLite backup API for a consistent database snapshot with all referenced attachments. Pin them until the backup is complete. Verify SQLite integrity and foreign keys, manifest paths, sizes and file digests before admitting work after restore. Separately test package restore into an empty workspace without the old database. Save reproducible expected and observed bytes or checker evidence.

~~~mermaid
sequenceDiagram
    actor B as Local browser
    participant A as Application commands
    participant S as SQLite writer
    participant W as Worker and export
    B->>A: Command ID target and revision
    A->>S: Check receipt then compare current revision
    S-->>A: Commit audit change and receipt
    A-->>B: Accepted receipt or exact conflict
    S->>W: Read pinned inputs and immutable payload
    W->>W: Check evidence verify files and select complete manifest
~~~

Use the [shared schemas](../schemas/shared/README.md) for transport and saved evidence. Product-specific schemas and state contracts define additional validation.
