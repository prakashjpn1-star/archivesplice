# Shared source clauses

## Shared delivery requirements

## Environment and permitted inputs

The baseline must run on one offline Linux CPU workspace, using only the confirmed installed toolchain. The reference implementation is Python standard library, SQLite and locally served HTML, CSS and JavaScript. Inventory the available interpreter and browser before choosing implementation details. No internet connection, Docker, GPU, cloud account, paid service or AI model is needed at runtime. The core algorithms must be implemented in the project; a browser form around an existing specialist package does not satisfy the scope.

All examples must be created for the project. Use invented assemblies, original short musical passages, generated archives and synthetic weaving drafts. Do not include employer or client material, real personal data, supplier drawings, commercial scores, confidential archives or production credentials. The products perform analysis and preparation; they do not control machinery or operate live infrastructure. Their explicitly defined models do not claim compliance with external engineering, musical, archival or textile standards.

## Application architecture and durable state

Provide a local browser workspace, an application command layer, domain services, SQLite storage, bounded background jobs, an export/import layer and a separate reference checker. Browser actions and headless acceptance checks must call the same application operations. The checker may share documented input types, but must not call the production algorithm it is checking.

Assign stable IDs independently of display labels and screen order. Every command carries an actor, command ID, target and expected revision. A short transaction validates the expected revision and stores the domain change, audit entry and command receipt together. An identical retry returns its earlier outcome. Reusing the ID with different content returns COMMAND_CONFLICT; a stale target returns VERSION_CONFLICT. Several local browser sessions must be able to exercise these cases.

Long calculations read an immutable input snapshot outside the writer transaction. Results identify every input and rule revision used. Before selecting a result for publication, compare its expected workspace revision again. A stale job may remain available as a labelled historical preview but cannot silently replace the current publication. Cancellation must stop further work at documented checkpoints.

## Exactness, limits and publication

Represent rational quantities as reduced numerator/positive-denominator pairs. Do not use rounded display values to make domain decisions. Use integer UTC milliseconds for audit instants. JSON integers outside the exact browser range must travel as canonical decimal strings. Define canonical UTF-8 serialisation, stable array ordering and digest inputs so independent tools can reproduce a package.

Every algorithm has configured input, time, operation, memory and output-size limits. A limit produces LIMIT or a specifically defined partial-result status. It must never be reported as proof that a solution does not exist. A feasible result and a proven optimum are separate claims. Preserve the last complete selected result after failure, cancellation or resource exhaustion.

Publication writes a complete versioned package to a staging directory, flushes it, verifies referenced files, and atomically selects its manifest. Recover or discard incomplete staging work after restart. An approved package is immutable. Restore must work in an empty workspace and reproduce the declared outputs without the original database. Provide a documented backup/restore command and a human-readable outcome report.

## Shared acceptance gates

Each project below defines ten functional requirements and eight project-specific acceptance cases. References such as A03 mean the same project's prefixed acceptance case. Domain checks are supplemented by these shared gates: malformed imports leave selected state unchanged; two concurrent edits cannot silently overwrite; identical retries have one effect; cancellation and process termination leave complete publications readable; empty-workspace restore verifies all declared records and files; and browser results agree with headless results for the same snapshot.

Performance figures are proposed targets, not measured results. Use at most 1 GiB process memory and two background workers initially. Record the actual machine, interpreter, fixture seed, workload, configured limits, five timings, median, slowest run and peak resident memory. Smaller mandatory correctness cases must always run before larger performance experiments. No line-count target substitutes for working behaviour.

## Completion and handover

A project is ready for a substantial first delivery when its complete browser journey works, all ten requirements have their linked acceptance evidence, the independent checker agrees on the mandatory generated cases, and a published package restores in a clean workspace. Supply setup instructions, sample inputs, API/command contracts, a data dictionary, the test command, measured resource results, known limitations and a short demonstration script.

Keep future expansion separate from baseline claims. Record whether every reported result is proven, verified feasible, invalid, incomplete or resource-limited. These distinctions are part of the product experience and must survive export and restore. The five projects can grow in scope over several sessions; the first milestone should establish the difficult algorithm and its checker before adding extensive interface polish.
