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

**Planned:** Transactions; indexes; additional relational concepts.

## 3. Storage and ingestion

- [Warehouse, lake, and lakehouse](../topics/fundamentals/warehouse-lake-lakehouse.md)
- [Full versus incremental loads](../topics/data-reliability/full-vs-incremental-load.md)
- [Change data capture versus watermarks](../topics/data-reliability/cdc-vs-watermark.md)
- [Late data, duplicates, updates, and deletes](../topics/data-reliability/late-duplicates-updates-deletes.md)

**Planned:** Files and object storage; file formats; additional ingestion patterns.

## 4. Processing and transformation

- [ETL versus ELT](../topics/fundamentals/etl-vs-elt.md)
- [Batch versus streaming](../topics/fundamentals/batch-vs-streaming.md)
- [Pipeline idempotency](../topics/fundamentals/pipeline-idempotency.md)
- [Snowflake MERGE inserts and updates](../topics/snowflake/merge-inserts-updates.md)
- [Snowflake MERGE with multiple source matches](../topics/snowflake/merge-multiple-source-matches.md)
- [Merge keys and safe incremental reruns](../topics/snowflake/merge-keys-safe-reruns.md)

**Planned:** Distributed computing; additional transformations and partitioning strategies.

## 5. Streaming and real-time systems

- [Batch versus streaming](../topics/fundamentals/batch-vs-streaming.md)
- [Late data, duplicates, updates, and deletes](../topics/data-reliability/late-duplicates-updates-deletes.md)

**Planned:** Events and message brokers; stream processing; event time; delivery semantics.

## 6. Orchestration and delivery

- [Orchestration, dependencies, schedules, and retries](../topics/fundamentals/orchestration-dependencies.md)
- [Schema changes, retries, and backfills](../topics/data-reliability/schema-retries-backfills.md)
- [Validating connector configuration](../topics/automation/connector-configuration.md)
- [Logging, exceptions, and retries for automation](../topics/automation/logging-errors-retries.md)
- [Testing without real connectors](../topics/automation/testing-without-real-connectors.md)

**Planned:** Deployment and versioning; additional orchestration and testing practices.

## 7. Cloud and platform services

- [Snowflake databases, schemas, warehouses, and roles](../topics/snowflake/databases-schemas-warehouses-roles.md)
- [Snowflake micro-partitions and pruning](../topics/snowflake/micro-partitions-pruning.md)
- [Snowflake query history and profile](../topics/snowflake/query-history-profile.md)

**Planned:** Cloud fundamentals; networking and identity basics; other managed data services; cost awareness.

## 8. Reliability, security, and governance

- [Monitoring and investigating pipeline loads](../topics/fundamentals/monitor-investigate-load.md)
- [Data-quality checks](../topics/data-reliability/data-quality-checks.md)
- [Source-to-target reconciliation](../topics/data-reliability/source-target-reconciliation.md)
- [Managing secrets](../topics/automation/secrets-management.md)

**Planned:** Access control; privacy; metadata and lineage; recovery.

## 9. Advanced design and interview preparation

Revisit the examples and trade-offs above, then practice explaining your reasoning without implying that you personally used every feature.

**Planned:** Scalability and performance; architecture trade-offs; system design; explaining technical decisions.

[Choose a pathway](../README.md) · [Browse the author-curated pathway](career.md)
