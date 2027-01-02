# How do you validate spatial shapes and distinguish bounding boxes from exact intersections?

## Interview-ready answer

An invalid polygon can have a self-crossing boundary or a hole outside its outer ring; an empty shape and a missing shape are separate cases. For example, a bow-tie polygon can be flagged with `ST_IsValid` and investigated before attempting `ST_MakeValid`, because repair can change its type or meaning. A bounding-box overlap is a fast candidate test, not proof that shapes intersect. For a point on a polygon edge, `ST_Intersects` includes the contact while `ST_Within` excludes a point lying only on the boundary; choose the predicate according to the business rule.

## Detailed explanation

A polygon is a region bounded by an outer ring, optionally with holes. In a valid polygon, rings satisfy geometric rules: they cannot cross improperly, holes must lie inside the shell, and the interior must remain connected. A self-crossing bow tie such as `POLYGON((0 0,2 2,0 2,2 0,0 0))` violates those rules. Invalid is not synonymous with empty or missing: an empty polygon has no positions, whereas SQL `NULL` means no geometry value.

A safe inspection flow in PostGIS is:

```sql
SELECT asset_id, ST_IsEmpty(geom) AS is_empty,
       ST_IsValid(geom) AS is_valid, ST_IsValidReason(geom) AS reason
FROM assets
WHERE geom IS NOT NULL
  AND (ST_IsEmpty(geom) OR NOT ST_IsValid(geom));
```

For the bow tie, validity reports false and a reason identifies the problem. Capture the original geometry, source identifier, CRS, and reason in a protected quarantine dataset; also count SQL `NULL`s separately. If a proposed repair is authorized, test `ST_MakeValid`, compare geometry type, components, area and location, and apply domain-specific checks before accepting it. A polygon may become a multipolygon, collection, or lower-dimensional geometry. A mathematically valid output is not necessarily the asset the source intended. Repairing malformed input can also fail before a geometry is even constructed; catch parsing errors at a controlled ingestion boundary, not by silently discarding rows.

A **bounding box** is the smallest axis-aligned rectangle containing a shape. Two boxes can overlap even when their actual shapes do not. For example, the parallel segments from `(0,0)` to `(2,2)` and from `(0,1)` to `(1,2)` have overlapping boxes, but their lines `y=x` and `y=x+1` never meet. The box test returns a candidate; the exact test rejects it. An index can first find overlapping boxes, then an exact predicate tests the candidate geometries. `ST_Intersects` includes shared boundary points. For a point exactly on a polygon's edge, `ST_Within(point, polygon)` is false because their interiors do not intersect, while `ST_CoveredBy(point, polygon)` and `ST_Intersects` are true. Invalid geometry, numeric precision, and geography's specific tolerance can affect results; use valid inputs, define tolerances, and test boundary and near-boundary cases. A boundary shared by two polygons can match both, so a spatial join may multiply rows.

**Key takeaway:** Validate the shape before using it, and choose explicitly whether boundary contact counts. A bounding box can rule out a match, but overlap alone cannot confirm one.

## Further reading

- [PostGIS validity rules](https://postgis.net/docs/using_postgis_dbmanagement.html) — validity and geometry types.
- [ST_MakeValid](https://postgis.net/docs/ST_MakeValid.html) — repair and possible type changes.
- [ST_Intersects](https://postgis.net/docs/ST_Intersects.html) and [ST_Within](https://postgis.net/docs/ST_Within.html) — index filtering and boundary semantics.
