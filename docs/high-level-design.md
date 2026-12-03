# High-level design

Change the shape of an archive while keeping its objects, references and original bytes recoverable. A maintainer can see where each record will move and a reviewer can prove what survived before selecting the result.

```mermaid
flowchart TB
    Browser[Local browser desks] --> App[Role-aware application commands]
    Test[Headless acceptance interface] --> App
    App --> Store[(SQLite revisions audit and receipts)]
    App --> Worker[Bounded domain jobs]
    Store --> Worker
    Worker --> Checker[Separate reference checker]
    Worker --> Work[Unselected result artefacts]
    Checker --> Review[Exact review and publication]
    Work --> Review
    Review --> Manifest[Immutable selected package]
```

Workers read immutable inputs and avoid long writer transactions. Admission controls cap concurrent work. The reviewer sees exactly which input revision, limits, rules and checks produced the result. The export layer selects only a complete verified package.

```mermaid
flowchart LR
    Import["Canonical source and chunks"] --> Plan["Typed migration and inverse"] --> IDs["Allocate destination identities"] --> Execute["Rewrite and stream"] --> Verify["Independent forward and inverse checks"] --> Publish["Review and select verified destination"]
```

| Component | Input | Output |
| --- | --- | --- |
| [Archive reader and canonical format](design/archive-reader.md) | Versioned manifest, typed schema and contained chunk store | Immutable validated source or location-specific errors |
| [Migration language and inverse planning](design/plan-language.md) | Pinned schema versions and ordered declarative operations | Typed executable plan with inverse and residual allowance |
| [Identity allocation and reference rewriting](design/reference-rewrite.md) | Validated source index and typed plan | Complete destination map and resolved logical references |
| [Streaming execution and checkpoint recovery](design/streaming.md) | Frozen source/plan digests, allocated IDs and configured limits | Resumable staged destination with exact work counters |
| [Independent forward and inverse verification](design/inverse-verification.md) | Source specification, destination, identity map and typed step residuals | Verification report with first divergence and chain evidence |
| [Review publication and empty-workspace restore](design/release.md) | Pinned complete verified run, review decision and current workspace revision | Approved publication and self-contained restore chain |

SQLite provides transactional workflow state, not the project's core algorithm. Use a separate implementation for required domain evidence. The browser displays findings from the application service and cannot change proof, completeness or review status by itself.
