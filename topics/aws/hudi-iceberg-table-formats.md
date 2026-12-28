# What are Apache Hudi and Iceberg, and how would you compare them on S3?

## Interview-ready answer

Hudi and Iceberg are open table formats that add table-level metadata and managed changes on top of data files in storage such as S3. Hudi supports record-key-based upserts and incremental queries; Iceberg manages analytical tables with snapshots and supports updates and schema and partition evolution. For example, an updated order can be merged into a table rather than treated as an unrelated new file. Compare actual engine support, correctness under late updates, query performance, maintenance, and cost in a proof of concept: neither format automatically makes every engine or writer interoperable.

## Detailed explanation

A **file format** such as Parquet specifies how data is encoded in a file; a **table format** manages a collection of files and metadata so readers can interpret them as a table. S3 stores objects rather than providing a database-style transaction across an arbitrary group of files. A table format coordinates metadata and commits, but guarantees depend on the implementation, configuration, and participating engines.

### Hudi example

Assume order 7 initially has `amount=10` and event time 10:00; a later event has `amount=12` and event time 10:05. A Hudi writer uses a stable **record key** to identify the order and a **partition path** to organize it. With an appropriate merge/ordering rule, the later event becomes the current value; an older event arriving afterwards must not overwrite it merely because it arrived later. A configured precombine or ordering field and the chosen record merger determine conflict behavior; check the Hudi version and write configuration rather than assuming a timestamp always wins.

Key uniqueness scope depends on the index: a non-global index can identify a record by key and partition path, while a global index can locate a key across partitions. If an order's partition value changes, verify how the chosen index and writer handle the move; otherwise duplicates may result. Deletes need an explicit supported delete representation. Hudi offers copy-on-write and merge-on-read table types, trading write behavior against read and compaction work. Incremental queries can retrieve changes over a timeline, but checkpointing, retention, and supported query semantics need testing for the deployed versions.

### Iceberg and the comparison

Iceberg tracks table metadata and snapshots to describe which data files belong to a version. Its schema and partition evolution features help change table layout over time. Hudi also maintains table metadata and supports analytical queries; the distinction is not that only one handles changes or transactions. File rewrites, deletes, compaction, cleanup, and concurrent-writer rules differ by implementation and configuration.

Run a proof of concept with the *same* order dataset and realistic inserts, updates, late events, deletes, schema changes, partition moves, and concurrent writes. Compare resulting rows against a reference, test replay and recovery, and measure ingestion latency, query latency, storage, maintenance, and operational burden. Validate exact Glue, Athena, Spark, and catalog version combinations and permissions. For example, Athena's Iceberg documentation specifies engine and catalog limitations; a format feature existing upstream does not imply it is available through every service. Do not delete table metadata or old files solely because they look unused: snapshot retention, readers, and maintenance rules govern safe cleanup.

## Further reading

- [Apache Hudi overview](https://hudi.apache.org/docs/overview/) — table types and supported query modes.
- [Apache Hudi key generation](https://hudi.apache.org/docs/next/key_generation/) — record keys, partition paths, and index scope; consult the documentation for the deployed release.
- [Athena Iceberg support](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html) — supported operations and engine/catalog limitations.
