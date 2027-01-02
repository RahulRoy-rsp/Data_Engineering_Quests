# What are spatial geometry types, and how are they exchanged?

## Interview-ready answer

A point represents a location, a line represents a path, and a polygon represents an area bounded by rings. Multi-geometries group several geometries of one kind, while a geometry collection can mix kinds; curved types can represent arcs rather than only straight segments. For example, an island territory can be a multipolygon instead of one polygon. WKT is readable text, WKB is compact binary, and GeoJSON combines geographic geometry with JSON features. Readability helps debugging, but formats differ in size, coordinate-reference metadata, and supported geometry types.

## Detailed explanation

A **geometry** represents a shape using coordinates. A point such as `(2, 3)` is one location; a `LINESTRING` connects positions in order; a `POLYGON` has a closed exterior ring and may have interior rings representing holes. A multipoint, multilinestring, or multipolygon contains multiple members of the corresponding type. A geometry collection may contain, for example, a point and a line together. An empty geometry is a typed shape without coordinates, not the same as a missing (`NULL`) geometry.

Imagine a map of public assets: one sensor is a point; a road section is a line; a park with a pond hole is a polygon; a park consisting of two separate islands is a multipolygon. A road crossing a park is not necessarily contained by it. Curved geometries such as a circular string can represent an arc directly. Some tools and exchange formats lack curved-type support, requiring explicit conversion to straight segments with an agreed tolerance; this changes the representation and may affect results.

| Format | Example or property | Trade-off |
|---|---|---|
| Well-known text (WKT) | `POINT(2 3)` | Human-readable but verbose; plain WKT does not identify a CRS. |
| Well-known binary (WKB) | Binary encoding of the same shape | Efficient for transport, not human-readable; plain WKB does not by itself establish a CRS. |
| GeoJSON | A feature can contain geometry and properties in JSON | Readable and web-friendly but verbose; RFC 7946 uses WGS 84 longitude, latitude in decimal degrees and does not define the PostGIS curved types. |

For example, `POINT(2 3)` and a GeoJSON point with coordinates `[2,3]` both have two numeric values, but without a known coordinate reference system the WKT values cannot be interpreted as longitude and latitude. Some extended WKT/WKB variants carry an SRID; do not assume all producers or consumers support those extensions. Preserve CRS and precision explicitly, test round trips, and distinguish absent, empty, and invalid shapes. Rounding may make a small polygon collapse or change a boundary; a format conversion is not necessarily lossless.

**Key takeaway:** Choose the geometry type for what the asset represents and the exchange format for what the receiver can preserve. A format the receiver can read may still lose curves, precision, or reference information.

## Further reading

- [PostGIS geometry types and coordinate systems](https://postgis.net/docs/using_postgis_dbmanagement.html) — geometry families, curves, SRIDs, and validity.
- [GeoJSON specification, RFC 7946](https://datatracker.ietf.org/doc/html/rfc7946) — geometry types and coordinate order.
