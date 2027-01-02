# How can SQL count asset geometry types and select the latest asset version?

## Interview-ready answer

Group by source and geometry type, explicitly labeling SQL null geometry so missing shapes remain visible. Find duplicate asset keys with `GROUP BY` and `HAVING COUNT(*) > 1`; use `ROW_NUMBER()` with a stable tie-breaker to select the latest version. For example, two versions of asset A and one asset B produce three input rows but only two latest assets. A count of versions is not a count of unique assets, and null timestamps or duplicate keys require an agreed policy.

## Detailed explanation

A **row** is one record; a **source** identifies the system it came from; a **key** identifies an asset. Suppose `staging_assets` contains `source`, `asset_id`, `updated_at`, unique non-null `event_id`, and PostGIS `geom`. Count all input rows, including missing geometry:

```sql
SELECT source,
       CASE WHEN geom IS NULL THEN 'MISSING'
            WHEN ST_IsEmpty(geom) THEN 'EMPTY:' || ST_GeometryType(geom)
            ELSE ST_GeometryType(geom) END AS geometry_type,
       COUNT(*) AS row_count
FROM staging_assets
GROUP BY source, geometry_type
ORDER BY source, geometry_type;
```

For source `survey` with a point, an empty point, and a null, the result contains one each of `ST_Point`, `EMPTY:ST_Point`, and `MISSING`. Empty geometries retain their type; `COUNT(geom)` would omit SQL nulls, whereas `COUNT(*)` includes them. These are input **rows**, not necessarily distinct assets.

```sql
SELECT source, asset_id, COUNT(*) AS row_count
FROM staging_assets
GROUP BY source, asset_id
HAVING COUNT(*) > 1;
```

For two rows with `(survey, A)`, the result is `(survey, A, 2)`. This flags repeated keys, which may be legitimate history. A null key forms a group too; report or quarantine missing keys separately. If identity is globally unique rather than source-scoped, use the agreed global key instead.

```sql
SELECT source, asset_id, updated_at, event_id, geom
FROM (
  SELECT s.*, ROW_NUMBER() OVER (
    PARTITION BY source, asset_id
    ORDER BY updated_at DESC NULLS LAST, event_id DESC
  ) AS rn
  FROM staging_assets AS s
  WHERE source IS NOT NULL AND asset_id IS NOT NULL
) AS ranked
WHERE rn = 1;
```

If A has events `(10:00, 10)` and `(10:00, 11)`, event 11 wins under this explicitly agreed tie-break. A null timestamp ranks after a known one, but this query still selects a null-timestamp row if all versions lack a timestamp; reject those instead if the policy requires a known update time. The final `event_id` must be unique and have a meaningful deterministic ordering. Capture excluded null keys, handle deletes and late events, and retain historical rows when audit history is required. See [ranking duplicates](../sql/row-number-deduplication.md) and [spatial join edge cases](postgis-geometry-index-joins.md).

**Key takeaway:** Count rows to describe the input; rank versions by the agreed asset key and ordering rule to describe current assets.

## Further reading

- [PostGIS ST_GeometryType](https://postgis.net/docs/ST_GeometryType.html) — geometry type names.
- [PostgreSQL window functions](https://www.postgresql.org/docs/current/tutorial-window.html) — partitions and row numbering.
