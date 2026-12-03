# Schema catalogue

- [archive-schema](archive-schema.schema.json)
- [archive-manifest](archive-manifest.schema.json)
- [migration-plan](migration-plan.schema.json)
- [identity-map](identity-map.schema.json)
- [residuals](residuals.schema.json)
- [checkpoint](checkpoint.schema.json)
- [verification](verification.schema.json)
- [chain-index](chain-index.schema.json)

The [shared contracts](shared/README.md) define command, receipt, error, manifest and evidence structure. Runtime checks also enforce ID uniqueness, relation existence, canonical bytes, domain invariants and resource limits. JSON shape alone cannot verify mathematical or reconstruction claims.
