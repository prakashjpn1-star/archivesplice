# Proposed SQLite schema

The [version 1 DDL](schema.sql) stores stable revisions, job state, reporting and receipts. Apply it to a fresh implementation database. Use short writer transactions and immutable input references.

An archive retains unique blob and chunk metadata separately from its logical objects. Deferred target checks allow cycles after the complete object and reference batch is written. The service checks canonical bytes, schema routing, checkpoint prefixes and inverse evidence before selection.

The [data and API guide](../docs/data-and-api.md) and [operating contracts](../docs/engineering-contracts.md) explain the consistency boundaries.
