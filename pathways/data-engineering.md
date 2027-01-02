# Data engineering pathway

Use this suggested order as a guide, not a strict prerequisite chain. Links cover individual questions; each stage still has more to learn. Topics marked **Planned** do not yet have linked Q&A.

## 1. Foundations

- [Data warehouses versus transactional databases](../topics/fundamentals/warehouse-vs-oltp.md)
- [Pipeline stages and raw versus modeled data](../topics/fundamentals/pipeline-stages-raw-modeled.md)
- [SQL joins and unmatched records](../topics/sql/joins-unmatched-records.md)
- [WHERE, HAVING, grouping, and window functions](../topics/sql/where-having-group-window.md)
- [Using ROW_NUMBER to identify duplicates](../topics/sql/row-number-deduplication.md)
- [Python classes, objects, and OOP](../topics/python/classes-objects-oop.md)
- [Encapsulation, inheritance, polymorphism, and composition](../topics/python/oop-composition-inheritance.md)
- [Python instance, class, and static methods](../topics/python/instance-class-static-methods.md)
- [When to prefer functions over classes](../topics/python/functions-vs-classes.md)
- [Collections, iterators, and generators](../topics/python/collections-iterators-generators.md)
- [Exceptions, context managers, and logging](../topics/python/exceptions-context-managers-logging.md)
- [Bash arguments, streams, and exit status](../topics/automation/bash-arguments-exit-status.md)
- [Spatial geometry types and formats](../topics/spatial/geometry-types-formats.md)
- [Coordinate reference systems and axis order](../topics/spatial/crs-srid-projection.md)

**Planned:** Data formats; command-line and version-control basics; additional SQL and Python fundamentals.

## 2. Data modeling and databases

- [Conceptual, logical, and physical models](../topics/data-modeling/conceptual-logical-physical.md)
- [Dimensional modeling and its uses](../topics/data-modeling/dimensional-modeling.md)
- [Fact tables, dimensions, and grain](../topics/data-modeling/facts-dimensions-grain.md)
- [Star versus snowflake schemas](../topics/data-modeling/star-vs-snowflake-schema.md)
- [Primary, foreign, natural, and surrogate keys](../topics/data-modeling/key-types.md)
- [Normalization and denormalization](../topics/data-modeling/normalization-denormalization.md)
- [Slowly changing dimensions](../topics/data-modeling/slowly-changing-dimensions.md)
- [Many-to-many joins and inflated metrics](../topics/data-modeling/many-to-many-join-fanout.md)
- [PostgreSQL transactions, isolation, and upserts](../topics/sql/postgres-transactions-upserts.md)
- [PostgreSQL indexes and query plans](../topics/sql/postgres-indexes-query-plans.md)
- [Timestamp-based retention deletes](../topics/sql/postgres-retention-delete.md)
- [PostGIS geometry, indexes, and spatial joins](../topics/spatial/postgis-geometry-index-joins.md)
- [Asset geometry counts and latest versions](../topics/spatial/asset-counts-latest-sql.md)
- [Reporting dimensions, measures, filter context, and grain](../topics/reporting/dimensions-measures-filter-context.md)
- [Month-to-date and year-to-date on calendar and fiscal periods](../topics/reporting/mtd-ytd-fiscal-calendar.md)

**Planned:** Transactions; indexes; additional relational concepts.

## 3. Storage and ingestion

- [Warehouse, lake, and lakehouse](../topics/fundamentals/warehouse-lake-lakehouse.md)
- [Full versus incremental loads](../topics/data-reliability/full-vs-incremental-load.md)
- [Change data capture versus watermarks](../topics/data-reliability/cdc-vs-watermark.md)
- [Late data, duplicates, updates, and deletes](../topics/data-reliability/late-duplicates-updates-deletes.md)
- [CSV versus Parquet and common file parsing issues](../topics/file-formats/csv-vs-parquet.md)
- [SFTP versus FTP and secure file delivery](../topics/ingestion/sftp-vs-ftp.md)

**Planned:** Files and object storage; additional file formats and ingestion patterns.

## 4. Processing and transformation

- [ETL versus ELT](../topics/fundamentals/etl-vs-elt.md)
- [Batch versus streaming](../topics/fundamentals/batch-vs-streaming.md)
- [Pipeline idempotency](../topics/fundamentals/pipeline-idempotency.md)
- [Glue, Spark, and Sedona spatial processing](../topics/spatial/glue-spark-sedona-spatial-processing.md)
- [PySpark geometry-dependent transformations and tests](../topics/spatial/pyspark-geometry-transform-tests.md)
- [Snowflake MERGE inserts and updates](../topics/snowflake/merge-inserts-updates.md)
- [Snowflake MERGE with multiple source matches](../topics/snowflake/merge-multiple-source-matches.md)
- [Merge keys and safe incremental reruns](../topics/snowflake/merge-keys-safe-reruns.md)

**Planned:** Distributed computing; additional transformations and partitioning strategies.

## 5. Streaming and real-time systems

- [Kafka topics, partitions, and consumers](../topics/kafka/topics-partitions-consumers.md)
- [Kafka Connect, JDBC modes, and restarts](../topics/kafka/connect-jdbc-modes-restarts.md)
- [Batch versus streaming](../topics/fundamentals/batch-vs-streaming.md)
- [Late data, duplicates, updates, and deletes](../topics/data-reliability/late-duplicates-updates-deletes.md)

**Planned:** Events and message brokers; stream processing; event time; delivery semantics.

## 6. Orchestration and delivery

- [Orchestration, dependencies, schedules, and retries](../topics/fundamentals/orchestration-dependencies.md)
- [AWS orchestration and partial failures](../topics/aws/orchestration-parallel-failures.md)
- [Schema changes, retries, and backfills](../topics/data-reliability/schema-retries-backfills.md)
- [Validating connector configuration](../topics/automation/connector-configuration.md)
- [Logging, exceptions, and retries for automation](../topics/automation/logging-errors-retries.md)
- [Testing without real connectors](../topics/automation/testing-without-real-connectors.md)
- [Terraform and Alembic migrations](../topics/automation/terraform-alembic-migrations.md)
- [Terraform count versus for_each](../topics/automation/terraform-count-for-each.md)
- [GitHub Actions and static analysis](../topics/automation/github-actions-static-analysis.md)
- [Flyway migration history and live schema drift](../topics/automation/flyway-migration-history.md)
- [Using Git to select targets without skipping pending migrations](../topics/automation/github-actions-static-analysis.md#practice-route-by-git-and-migrate-by-target-history)
- [Renaming a column without breaking readers](../topics/data-reliability/schema-retries-backfills.md#practice-rename-a-column-without-breaking-readers)

**Planned:** Deployment and versioning; additional orchestration and testing practices.

## 7. Cloud and platform services

- [Glue, S3, and Athena](../topics/aws/glue-s3-athena.md)
- [Lambda container images and ECR](../topics/aws/lambda-container-images-ecr.md)
- [Lambda limits, private networking, and monitoring](../topics/aws/lambda-limits-network-monitoring.md)
- [Hudi and Iceberg table formats](../topics/aws/hudi-iceberg-table-formats.md)
- [Snowflake databases, schemas, warehouses, and roles](../topics/snowflake/databases-schemas-warehouses-roles.md)
- [Snowflake micro-partitions and pruning](../topics/snowflake/micro-partitions-pruning.md)
- [Snowflake query history and profile](../topics/snowflake/query-history-profile.md)

**Planned:** Cloud fundamentals; networking and identity basics; other managed data services; cost awareness.

## 8. Reliability, security, and governance

- [Monitoring and investigating pipeline loads](../topics/fundamentals/monitor-investigate-load.md)
- [Data-quality checks](../topics/data-reliability/data-quality-checks.md)
- [Spatial validity and boundary semantics](../topics/spatial/validity-boundaries-quality.md)
- [Spatial ETL, schema, and quarantine](../topics/spatial/spatial-etl-schema-quarantine.md)
- [Source-to-target reconciliation](../topics/data-reliability/source-target-reconciliation.md)
- [Schema versus data comparison](../topics/data-reliability/schema-vs-data-comparison.md)
- [Managing secrets](../topics/automation/secrets-management.md)
- [Least-privilege access and data masking](../topics/security/least-privilege-data-masking.md)
- [Deploying with a Vault credential and verifying access](../topics/automation/secrets-management.md#practice-deploy-with-a-vault-credential-and-verify-access)
- [Checking PostgreSQL schema usage and table reads separately](../topics/security/least-privilege-data-masking.md#practice-check-schema-usage-and-table-read-access-separately)
- [Retention, archives, and S3 storage classes](../topics/aws/retention-archive-storage-classes.md)

**Planned:** Access control; privacy; metadata and lineage; recovery.

## 9. Advanced design and interview preparation

Revisit the examples and trade-offs above, then practice explaining your reasoning without implying that you personally used every feature.

- [Polling progress versus target record identity](../topics/kafka/connect-jdbc-modes-restarts.md#practice-keep-source-progress-separate-from-record-identity)
- [Recovering when only one destination commits](../topics/aws/orchestration-parallel-failures.md#practice-hudi-commits-but-postgresql-times-out)
- [Finding missing and unexpected keys when counts match](../topics/data-reliability/source-target-reconciliation.md#practice-equal-counts-different-keys)
- [Comparing keys and nullable values in the same query](../topics/data-reliability/source-target-reconciliation.md#practice-compare-identity-and-nullable-values-together)
- [Diagnosing a missing database client in a Lambda image](../topics/aws/lambda-container-images-ecr.md#practice-the-database-client-works-locally-but-is-missing-in-lambda)
- [Extracting longitude and latitude from eligible points](../topics/spatial/postgis-geometry-index-joins.md#practice-extract-longitude-and-latitude-only-from-eligible-points)
- [Choosing where to run a spatial join](../topics/spatial/glue-spark-sedona-spatial-processing.md#practice-decide-where-the-spatial-join-should-run)
- [Porting SQL without changing the result](../topics/sql/port-sql-preserve-results.md)
- [Calculating a charge without changing the asset grain](../topics/sql/joins-unmatched-records.md#practice-calculate-a-charge-without-changing-the-asset-grain)
- [Publishing a complete lookup load after a retry](../topics/fundamentals/pipeline-idempotency.md#practice-publish-a-complete-lookup-load-after-a-retry)
- [Looking up a historical version at an exact boundary](../topics/data-modeling/slowly-changing-dimensions.md#practice-look-up-a-version-at-an-exact-boundary)
- [Detecting invalid or overlapping validity intervals](../topics/data-modeling/slowly-changing-dimensions.md#practice-detect-invalid-or-overlapping-intervals)
- [Comparing nullable attributes before creating a version](../topics/data-modeling/slowly-changing-dimensions.md#practice-compare-nullable-attributes-before-creating-a-version)
- [Running 100 table jobs without overloading the warehouse](../topics/aws/orchestration-parallel-failures.md#practice-run-100-table-jobs-without-overloading-the-warehouse)
- [Keeping version writes and report publication consistent](../topics/fundamentals/pipeline-idempotency.md#practice-keep-version-writes-and-report-publication-consistent)
- [Deploying and testing a lower concurrency limit](../topics/automation/terraform-alembic-migrations.md#practice-deploy-a-lower-concurrency-limit-and-test-it)

**Planned:** Scalability and performance; architecture trade-offs; system design; explaining technical decisions.

[Choose a pathway](../README.md) · [Browse the author-curated pathway](career.md)
