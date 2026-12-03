# ArchiveSplice

Change the shape of an archive while keeping its objects, references and original bytes recoverable. A maintainer can see where each record will move and a reviewer can prove what survived before selecting the result.

The examples use a fictional digital collection in Fort Kochi with generated catalogue entries and original sample bytes.

```mermaid
flowchart LR
    Import["Canonical source and chunks"] --> Plan["Typed migration and inverse"] --> IDs["Allocate destination identities"] --> Execute["Rewrite and stream"] --> Verify["Independent forward and inverse checks"] --> Publish["Review and select verified destination"]
```

A complete result restores from an exported package in a fresh directory. It reproduces each retained predecessor from the selected destination and permitted step residuals, then compares canonical manifests and every blob byte.

Start with the [documentation guide](docs/README.md), [requirements](docs/requirements.md), [high-level design](docs/high-level-design.md), [component designs](docs/design/README.md), [schemas](schemas/README.md) and [worked examples](examples/README.md).

This release contains design documents and static fixtures. The application, runtime acceptance runs and measured timings are implementation milestones. The repository uses the [MIT licence](LICENSE).

See the [requirement map](docs/traceability.md), [acceptance status](docs/acceptance-report.md), [shared engineering contracts](docs/engineering-contracts.md) and [source archive](docs/source/README.md).
