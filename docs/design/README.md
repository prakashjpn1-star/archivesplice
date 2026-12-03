# Component designs

| Component | Requirements |
| --- | --- |
| [Archive reader and canonical format](archive-reader.md) | AS01 |
| [Migration language and inverse planning](plan-language.md) | AS02 |
| [Identity allocation and reference rewriting](reference-rewrite.md) | AS03 |
| [Streaming execution and checkpoint recovery](streaming.md) | AS04 AS09 |
| [Independent forward and inverse verification](inverse-verification.md) | AS05 AS06 AS07 |
| [Review publication and empty-workspace restore](release.md) | AS08 AS10 |

All components share the [command and recovery contract](../engineering-contracts.md). See [data and API](../data-and-api.md) for persistence and boundary definitions.
