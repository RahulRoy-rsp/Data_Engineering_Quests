# How do PostGIS geometry, geography, transformations, and spatial indexes work?

## Interview-ready answer

PostGIS extends PostgreSQL with spatial types, functions, and indexes. `geometry` generally performs planar calculations in the CRS's units; `geography` uses geodetic calculations, with distance commonly in metres. For example, a point stored in known longitude/latitude coordinates can be transformed to a suitable local projected CRS for planar distance calculations. A GiST spatial index can narrow candidates by bounding box before an exact intersection test, but a box overlap alone is not an exact match, and CRS labels must be trustworthy.

## Detailed explanation

A **geometry** holds a shape and an SRID identifying its coordinate reference system (CRS). A **geography** represents geodetic coordinates and supports a subset of spatial operations with Earth-aware semantics. For `geometry`, `ST_Distance` uses the CRS's planar units; in a longitude/latitude geometry those units are degrees, not metres. For `geography`, distance is in metres and defaults to a spheroidal calculation. A local projected geometry is often efficient and accurate within its intended region; geography can be useful over large areas but has different performance and function coverage.

### Practice: extract longitude and latitude only from eligible points

Use `ST_GeometryType(geom)` and `ST_SRID(geom)` to inspect the stored shape type and reference-system identifier. Neither proves that the source labeled its coordinates correctly. The synthetic input below uses verified labels where supplied. The output is explicitly longitude-first after transformation to EPSG:4326.

```sql
WITH assets(id, geom) AS (
  VALUES (1, ST_GeomFromText('POINT (12 55)', 4326)),
         (2, ST_GeomFromText('LINESTRING (12 55, 13 56)', 4326)),
         (3, NULL::geometry),
         (4, ST_GeomFromText('POINT (12 55)')),
         (5, ST_GeomFromText('POINT EMPTY', 4326))
), points AS (
  SELECT id, CASE WHEN ST_GeometryType(geom) = 'ST_Point'
                      AND NOT ST_IsEmpty(geom) AND ST_SRID(geom) > 0
                  THEN ST_Transform(geom, 4326) END AS p
  FROM assets
)
SELECT id, ST_X(p) AS longitude, ST_Y(p) AS latitude
FROM points ORDER BY id;
```

Only asset 1 returns `(12, 55)`. The line, missing shape, unlabeled point, and empty point all remain in the output with null coordinates, but for different reasons. Record those reasons separately if downstream users need to distinguish them. A representative point for a line or polygon is a different business rule. A projected X of `500000` is not longitude.

`ST_SetSRID` changes only the label; `ST_Transform` changes coordinates using the source and target definitions. In production, validate the registered source CRS and axis order against the feed contract and known control points before transforming. A positive SRID alone does not prove the definition exists or the label is correct, and an eligible-looking row can still fail transformation. See [axis order and coordinate units](crs-srid-projection.md).

For a spatial join between point assets and region polygons in the same suitable CRS:

```sql
CREATE INDEX regions_geom_gist ON regions USING GIST (geom);
SELECT a.asset_id, r.region_id
FROM assets AS a
LEFT JOIN regions AS r ON ST_Intersects(a.geom, r.geom);
```

The left join retains an asset with no match using null region columns. An asset on a shared edge may match two regions and produce two rows; resolve that according to an explicit rule rather than assuming one match. A key-based join is preferable when a reliable, intended relationship already exists; a spatial join answers a location-based relationship and can be costlier or ambiguous at boundaries. Null geometry produces no true predicate match. See [general join semantics](../sql/joins-unmatched-records.md).

Generalized Search Tree (GiST) is a PostgreSQL index framework. A PostGIS geometry index using GiST stores bounding-box information to narrow candidates. `ST_Intersects` includes an index-aware bounding-box test followed by the exact predicate. Index use depends on query shape, statistics, selectivity, and the planner; `EXPLAIN (ANALYZE, BUFFERS)` runs the query and can show actual work. A transformation wrapped around the indexed column may prevent use of a plain index; consider a suitable expression index or transforming the other side after validating assumptions. Full scans may be cheaper when most rows match. See [query plans](../sql/postgres-indexes-query-plans.md).

**Key takeaway:** Check the type and coordinate system before measuring or extracting coordinates. A spatial index finds candidates; the exact predicate decides which ones match.

## Further reading

- [PostGIS `ST_X`](https://postgis.net/docs/ST_X.html) — explains point-coordinate extraction.

- [PostGIS geography and geometry](https://postgis.net/docs/using_postgis_dbmanagement.html) — spatial types, units, and indexes.
- [ST_Transform](https://postgis.net/docs/ST_Transform.html) — coordinate conversion and SRID prerequisites.
- [ST_Intersects](https://postgis.net/docs/ST_Intersects.html) — exact and index-assisted intersection behavior.
