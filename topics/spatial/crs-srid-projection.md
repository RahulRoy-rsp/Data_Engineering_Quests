# What are a CRS, an SRID, and a projection, and why do coordinate units and axis order matter?

## Interview-ready answer

A coordinate reference system (CRS) defines how numbers locate positions on or near Earth. An SRID is an identifier for a CRS definition in a spatial system; a projection is a mathematical method for representing the curved Earth on a plane. For example, geographic coordinates may be in degrees while a local projected CRS uses metres or feet. Transform data to an appropriate CRS before planar distance analysis, but check its units and area of use: a projection can distort distances, and longitude/latitude order depends on the standard and software interface.

## Detailed explanation

A geographic CRS relates angular coordinates to an Earth model; a projected CRS applies a projection and defines planar axes and units. A **datum** and ellipsoid establish the Earth reference model; a projection alone does not specify the entire CRS. An SRID such as 4326 refers to an entry in the system's reference definitions, not a guarantee that the stored numbers were labeled correctly. EPSG identifiers are one common registry, not the only possible source of definitions.

Suppose a data provider says an asset is at longitude 2°, latitude 48° in WGS 84. A GeoJSON position is `[2, 48]`, but the EPSG definition of 4326 describes axes latitude then longitude; applications and libraries can use different conventions. PostGIS geometry functions conventionally treat X as the first stored coordinate and Y as the second, so in a known longitude-first representation X is longitude. Verify the producer's schema, CRS, axis order, valid ranges, and a known control point before interpreting coordinates; both swapped values may be numerically plausible.

For a local distance calculation, transform both geometries into a suitable local projected CRS whose units and distortion are appropriate, then calculate in those units. A projected CRS can use feet rather than metres, and even a metre-based projection is not equally accurate everywhere. Alternatively, an appropriate geodetic calculation can measure on an Earth model without a local projection. A naive planar calculation on longitude/latitude degrees does not return metres. For global, polar, or dateline-spanning data, consider the operation and representation carefully.

In PostGIS, `ST_SetSRID` labels existing coordinates; it does **not** convert them. `ST_Transform` calculates new coordinates based on the known source CRS. If the source label or axis order is wrong, transformation produces a plausible but incorrect result. Do not assign a new SRID just to silence a mismatch. See [PostGIS geometry and transformations](postgis-geometry-index-joins.md).

**Interview follow-up: How would you tell an axis swap from an unknown CRS?** An axis swap can put a point in the wrong place even when both numbers are in range; check a known location against the source's documented axis order. An unknown CRS means there is no verified way to interpret or transform the numbers. A correctly labeled line or polygon is a different case: its coordinates are meaningful, but reporting a single location requires a separate rule.

**Key takeaway:** Check the reference system, axis order, and units before interpreting coordinates. A new label does not move a point.

## Further reading

- [PROJ FAQ: axis order and CRS definitions](https://proj.org/en/stable/faq.html) — authority axis order and units.
- [PostGIS spatial reference systems](https://postgis.net/docs/using_postgis_dbmanagement.html) — SRIDs, coordinate systems, and transformation.
- [GeoJSON RFC 7946](https://datatracker.ietf.org/doc/html/rfc7946) — GeoJSON's longitude-first coordinates.
