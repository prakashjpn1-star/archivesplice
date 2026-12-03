# Archive reader and canonical format

| Boundary | Contract |
| --- | --- |
| Requirements | AS01 |
| Input | Versioned manifest, typed schema and contained chunk store |
| Output | Immutable validated source or location-specific errors |

```mermaid
flowchart TD
    M[Manifest and chunks] --> C{Canonical and schema valid}
    C -->|yes| I[Build disk-backed identity index]
    I --> R[Check reference roles and stream hashes]
    R --> S[Freeze source snapshot]
    C -->|no| E[Return row or field diagnostics]
```

## Operation

1. Read strict UTF-8 JSON without BOM, duplicate keys, invalid Unicode scalars or non-finite numbers. Canonical v1 uses sorted object keys, no added whitespace or trailing newline, literal non-ASCII code points, and minimal JSON escaping for controls, quotes and backslashes. Record order is raw UTF-8 byte order of the exact object ID. Typed decimals and rational components travel as canonical strings.

2. Compare the input manifest bytes to a canonical re-encoding before import selection. Check record IDs and fields against the pinned schema, then build a disk-backed key index and validate referenced IDs and reference roles by lookup. Cycles are valid; the reader never follows a recursive expansion.

3. Chunk each nonempty payload in order at 65,536 bytes except the final chunk. An empty blob has an empty ordered chunk list. Validate byte count and digest for each referenced chunk and stream each whole-blob digest; verify the total matches declared length. Resolve files by digest beneath the controlled store and reject unsafe paths and symlinks.

4. Keep object, blob and physical chunk identity separate. Two records with equal payload stay distinct. Count those records, referenced unique blob digests and referenced unique chunk digests separately.

## Failure and evidence

Non-canonical bytes, missing targets and corrupt chunks produce precise blockers. Source selection is one atomic command after staged input verification.

Callers keep the exact input, configuration and rule revision in all saved evidence. Use [acceptance](../acceptance-plan.md) to track independent checks, including resource ceilings and interrupted writes.
