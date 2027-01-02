# How would you design and validate a spatial ETL pipeline for multiple sources?

## Interview-ready answer

Define a common target schema, including asset identity, geometry type, coordinate reference system (CRS), timestamp, and provenance; then map each source into it under explicit rules. For example, two asset feeds can be transformed into a shared projected CRS, while a malformed polygon or unknown source CRS is quarantined with a reason rather than silently dropped or relabeled. Reconcile inputs, accepted and rejected rows, and join expansion. Automated repair or a full reload may simplify operations, but can alter geometry or expose partial results unless validated and published safely.

## Detailed explanation

**ETL** extracts data, transforms it, then loads the result; **ELT** loads permitted source-like data before transforming in the destination. A **schema** describes fields and their types; a **source** is an input system and a **target** is the destination. Define the grain—what one target row represents—before combining records. See [ETL versus ELT](../fundamentals/etl-vs-elt.md).

Suppose source A has 100 point sensors with longitude/latitude, and source B has 50 polygon service regions in a documented projected CRS. A target may contain `source`, `source_asset_id`, `updated_at`, a geometry column with an explicitly agreed CRS and allowed types, plus provenance and validation status. Decide whether identity is `(source, source_asset_id)`, how to handle overlapping IDs, timestamp precision and time zones, coordinate axis order, units, and which operations need a different CRS. Map each source type and field explicitly; avoid forcing a polygon into a point without an approved rule.

1. Land permitted original records and source metadata. Validate required fields, coordinate ranges and axis order, parseability, geometry type, emptiness, validity, and declared CRS before transforming. Unknown SRID, malformed WKT, incompatible dimensions, or missing coordinates should be quarantined with a source key and reason unless a documented policy supports correction. A known transformation failure, missing transformation grid, or ambiguous source definition should not be fixed by changing the SRID label.
2. Transform valid geometries using the known source and target CRS; compare sample control points and units. An authorized repair should preserve the original, record the method, and compare type, area, and location; `ST_MakeValid` can alter shape and type. Quarantine uncertain semantics instead of silently dropping records. Schema incompatibility or unavailable source data may require failing the whole run rather than treating every failure as a bad row.
3. For 150 input rows, suppose 3 are invalid and quarantined, leaving 147 accepted. Reconcile `150 = 147 + 3` at the input-row grain. If 147 assets produce 160 asset-region matches because some touch multiple regions, 160 is a **match-row** count, not evidence of 13 extra assets. Compare matched distinct keys, unmatched keys, multiplicity, null rates, geometry types, and expected output values. Preserve and review every reason category; count comparisons alone cannot prove geometry correctness.
4. Stage output and validation results before controlled publication. Full reloads can simplify deletion reconciliation but require a consistent snapshot and safe replacement; incremental loads need stable keys, versions, checkpoints, delete propagation, and replay handling. Version-aware upserts prevent older arrivals overwriting newer ones; ensure retrying after a write but before a checkpoint does not duplicate data. A backfill must use defined input boundaries, transformation versions, and a publication strategy. See [full versus incremental loads](../data-reliability/full-vs-incremental-load.md) and [retries and backfills](../data-reliability/schema-retries-backfills.md).

Test missing and changed columns, malformed text, null and empty geometries, self-intersections, mixed SRIDs, axis swaps, near-boundary and shared-edge matches, duplicates, late updates and deletions. Unit-test mapping and policy separately; use a real PostGIS or compatible spatial engine in integration tests for parsing, CRS transforms, predicates, and target constraints. Compare output keys and selected geometries against independently specified expected results; secure test data and logs.

**Interview follow-up: How do filters and deduplication change the reconciliation?** Suppose one accepted row is outside the requested date range and two of the remaining rows are versions of the same asset. The 147 accepted input rows become 145 current assets: `147 = 1 filtered + 1 superseded + 145 retained`. Track those categories separately from quarantined rows. After a region join, compare those 145 asset keys with the distinct matched and unmatched keys, not the number of joined rows.

**Key takeaway:** Account for every input row first. Then reconcile at the output grain, which may be one asset or one asset–region match.

## Further reading

- [PostGIS geometry and validity](https://postgis.net/docs/using_postgis_dbmanagement.html) — geometry types, reference systems, and validity.
- [Source-to-target reconciliation](../data-reliability/source-target-reconciliation.md) — key, duplicate, and field-level checks.
- [ETL versus ELT](../fundamentals/etl-vs-elt.md) — processing placement and trade-offs.
