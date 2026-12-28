# How do PostGIS geometry, geography, transformations, and spatial indexes work?

## Interview-ready answer

PostGIS extends PostgreSQL with spatial types, functions, and indexes. `geometry` generally performs planar calculations in the CRS's units; `geography` uses geodetic calculations, with distance commonly in metres. For example, a point stored in known longitude/latitude coordinates can be transformed to a suitable local projected CRS for planar distance calculations. A GiST spatial index can narrow candidates by bounding box before an exact intersection test, but a box overlap alone is not an exact match, and CRS labels must be trustworthy.

## Detailed explanation

A **geometry** holds a shape and an SRID identifying its coordinate reference system (CRS). A **geography** represents geodetic coordinates and supports a subset of spatial operations with Earth-aware semantics. For `geometry`, `ST_Distance` uses the CRS's planar units; in a longitude/latitude geometry those units are degrees, not metres. For `geography`, distance is in metres and defaults to a spheroidal calculation. A local projected geometry is often efficient and accurate within its intended region; geography can be useful over large areas but has different performance and function coverage.

Inspect a known point before extracting coordinates:

```sql
SELECT asset_id, ST_GeometryType(geom) AS geom_type, ST_SRID(geom) AS srid,
       ST_X(geom) AS x, ST_Y(geom) AS y,
       ST_AsText(ST_Transform(geom, 3857)) AS transformed
FROM assets
WHERE geom IS NOT NULL AND NOT ST_IsEmpty(geom)
  AND ST_GeometryType(geom) = 'ST_Point' AND ST_SRID(geom) = 4326;
```

If the input is `POINT(0 0)` labeled 4326, its X and Y are 0 and the transformed point is also at the projected origin. This example uses Web Mercator (3857) to demonstrate conversion, **not** as a universal accurate distance CRS. Confirm the original data really uses the expected longitude-first convention before calling X longitude and Y latitude. `ST_X` and `ST_Y` require point geometries; non-points and empties need separate handling. `ST_Transform` changes coordinates, while `ST_SetSRID` merely changes the label. Transforming unknown or mislabeled coordinates is unsafe.

For a spatial join between point assets and region polygons in the same suitable CRS:

```sql
CREATE INDEX regions_geom_gist ON regions USING GIST (geom);
SELECT a.asset_id, r.region_id
FROM assets AS a
LEFT JOIN regions AS r ON ST_Intersects(a.geom, r.geom);
```

The left join retains an asset with no match using null region columns. An asset on a shared edge may match two regions and produce two rows; resolve that according to an explicit rule rather than assuming one match. A key-based join is preferable when a reliable, intended relationship already exists; a spatial join answers a location-based relationship and can be costlier or ambiguous at boundaries. Null geometry produces no true predicate match. See [general join semantics](../sql/joins-unmatched-records.md).

GiST is a PostgreSQL generalized index framework; a PostGIS spatial index stores bounding-box information to narrow candidates. `ST_Intersects` includes an index-aware bounding-box test followed by the exact predicate. Index use depends on query shape, statistics, selectivity, and the planner; `EXPLAIN (ANALYZE, BUFFERS)` runs the query and can show actual work. A transformation wrapped around the indexed column may prevent use of a plain index; consider a suitable expression index or transforming the other side after validating assumptions. Full scans may be cheaper when most rows match. See [query plans](../sql/postgres-indexes-query-plans.md).

## Further reading

- [PostGIS geography and geometry](https://postgis.net/docs/using_postgis_dbmanagement.html) — spatial types, units, and indexes.
- [ST_Transform](https://postgis.net/docs/ST_Transform.html) — coordinate conversion and SRID prerequisites.
- [ST_Intersects](https://postgis.net/docs/ST_Intersects.html) — exact and index-assisted intersection behavior.
