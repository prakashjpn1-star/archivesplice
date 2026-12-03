# Fort Kochi migration example

This fictional archive starts with two logical objects in a reference cycle. Both point to the same generated [22-byte chunk](chunks/1ff57d988d421bcc18c1400fb0a37111de5fc53936b87a2790f21d1cecc930d8). The [source manifest](archive-v1.json) has two records, one unique blob and one physical chunk. The [schemas for v1](schema-v1.json), [v2](schema-v2.json) and [v3](schema-v3.json) describe each boundary. The manifest files use exact canonical bytes without a trailing newline.

1. The [split plan](split-plan.json) allocates [two deterministic IDs](identity-map.json). The description inherits caption, outgoing related_map and the original blob. The index has no outgoing links or blobs. The [v2 preview](archive-v2.json) rewrites the incoming map catalogue link to description.
2. The [conversion and retirement plan](retire-plan.json) converts 30 centimetres to 300/1 millimetres, renames the field and retires old_shelf from map-01. The [only residual](retire-residuals.json) holds the original shelf value. Exact conversion uses its declared inverse factor. See the [v3 preview](archive-v3.json).
3. Rebuild v2 by restoring old_shelf, reversing the rename and multiplying by 1/10 to recover integer 30. Next merge the declared split roles under notice-01 and restore the map link. Step metadata pins archive IDs kochi-r1 through kochi-r3 and their schema identities. Compare the recreated manifests and blob bytes directly.

These files are static expected results. The [acceptance report](../docs/acceptance-report.md) records the planned runtime checks and streaming benchmark.
