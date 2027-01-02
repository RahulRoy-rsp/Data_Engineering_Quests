# How do Glue, Spark, and Sedona process spatial data at scale?

## Interview-ready answer

An AWS Glue job runs managed data-integration work; Apache Spark distributes computation across partitions; Apache Sedona adds spatial types, functions, and spatial query support to compatible Spark environments. For example, a Glue job can use Spark and Sedona to match millions of asset points to regions. A DataFrame describes a distributed table and its operations, unlike a local Python list; execution is generally lazy until an action runs. Distribution can help scale, but shuffles, skew, and dependency compatibility add overhead that a database query might avoid.

## Detailed explanation

A Spark **DataFrame** represents rows and columns with a schema and an execution plan. Spark divides data into **partitions**, units of parallel work; a **shuffle** redistributes records across workers. A Python list generally holds local objects in one process. A Glue job supplies a managed execution environment, Spark executes distributed processing, and Sedona extends compatible Spark with spatial operations. A notebook is useful for exploration; a parameterized job is better suited to repeatable operational runs, with validated paths, CRS, processing window, and non-secret settings.

For example, a source holds a million points and a target holds 100 region polygons. Building `filtered = assets.filter(...)` and a spatial join constructs a plan; an action such as `count()` or writing output triggers work. `filtered.explain(mode="formatted")` displays the plan without materializing results. A `groupBy(...).count()` produces another DataFrame; `df.count()` is an action. The plan can change under adaptive execution, so inspect the executed plan and Spark UI as well as the initial plan.

For a compatible installed Sedona version, initialize it before calling SQL functions:

```python
from sedona.spark import SedonaContext

spark = SedonaContext.builder().appName("spatial-example").getOrCreate()
sedona = SedonaContext.create(spark)
rows = sedona.sql("SELECT ST_AsText(ST_Point(1.0, 2.0)) AS wkt")
rows.show()  # POINT (1 2), subject to formatting differences
```

This assumes the required Sedona JVM libraries are already supplied to Spark. A Python package alone is not enough: match the Sedona Python and JVM versions, Spark major/minor version, Scala binary version, Java, and any required GeoTools wrapper or coordinate transformation dependencies to the exact Glue runtime. Use the Sedona installation guide for that version and verify functions with a small integration test. Managed Glue jobs may require configured additional JARs and Python packages; do not assume a local notebook's dependencies exist in the job. Avoid creating a conflicting Spark session when Glue already supplies one; follow the compatible Sedona setup for that environment.

Inspect the spatial join's physical plan for Sedona spatial operators rather than assuming every SQL predicate is optimized. Measure input rows, geometry complexity, serialized bytes, partition sizes and task-duration distribution, shuffle read/write, spill, executor memory, and result multiplicity. A dense city or a very large polygon can cause spatial skew and replication across partitions. A small region side may be eligible for a broadcast spatial index, trading network shuffles for memory use; verify the plan and actual side size rather than broadcasting blindly. Increasing partitions can reduce work per task or add scheduling and replication overhead. Test one change at a time on representative data, including long-running tail tasks and boundary correctness.

### Practice: decide where the spatial join should run

Suppose PostgreSQL has three assets. A park's bounding box overlaps two of them: one is inside the park, and the other is in a pond represented by a hole. The third is outside the box. If the park boundary is also in PostgreSQL, PostGIS can use the index to find the two candidates and the exact predicate to return only the one inside. Only that row needs to cross the network. If the park boundaries are already in the curated Spark dataset and not in the database, joining with Sedona avoids loading the boundaries into PostgreSQL just to run the join.

Compare both options end to end on the same input snapshot. Record rows and bytes transferred, database load, and Spark shuffle bytes and slowest tasks. Compare matched key pairs, not just counts. Include an asset on the park edge, one in the pond, null and empty shapes, and any curves or collections the source permits. Verify support for those types in the actual engine, predicate, and exchange format before treating the results as equivalent.

Make Glue retries safe by staging outputs, using deterministic keys and version-aware or scoped replacement, and recording checkpoints only with an explicit recovery protocol. Log a non-sensitive run ID, input window, output counts, rejects, failures, and job status; monitor driver and executor logs and alert on failure and unexpected skew. See [spatial ETL](spatial-etl-schema-quarantine.md).

**Key takeaway:** Run the join where the data and the required spatial semantics fit best. Measure the whole job, including transfer and shuffle, and compare the actual matched pairs.

## Further reading

- [Sedona Python installation](https://sedona.apache.org/latest/setup/install-python/) — initialization and Python/JVM dependency matching; check the documentation for the deployed version.
- [Sedona SQL optimizer](https://sedona.apache.org/latest/api/sql/Optimizer/) — spatial and broadcast join operators.
- [Spark SQL programming guide](https://spark.apache.org/docs/latest/sql-programming-guide.html) — DataFrames, plans, and actions.
- [AWS Glue overview](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html) — jobs and managed data integration.
