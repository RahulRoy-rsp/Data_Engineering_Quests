# How do AWS Glue, S3, and Athena work together?

## Interview-ready answer

Amazon S3 stores objects such as data files; AWS Glue jobs process data, crawlers can infer metadata, and the Glue Data Catalog records table descriptions. Athena can use that metadata to query supported data in S3 with SQL. For example, a Glue job can write daily order files and Athena can read the cataloged table. A notebook is useful for interactive exploration, while a parameterized job script supports repeatable runs. Catalog metadata must match the actual files, and many tiny files or excessive partitions can slow queries.

## Detailed explanation

A **schema** describes fields and their types. A **catalog** stores descriptions such as schemas, table locations, and partition metadata; it is not the data itself. An S3 object has a key and contents. Unlike a relational database, object storage does not directly provide ordinary row-level updates or multi-row database transactions: applications or a table format coordinate new files and metadata. S3's object consistency should not be confused with a multi-object transaction.

For example, PostgreSQL can change order 7 and its order lines in one transaction. If those records are stored in two plain Parquet files in S3, changing the order usually means writing a replacement file. Replacing two objects separately does not guarantee that readers see both replacements together. A supported table format can publish a new table snapshot that points to the right files; it does not turn unrelated S3 writes into one transaction.

Example flow:

1. A Glue notebook explores sample order data interactively. A job script then reads source records, validates them, and writes column-oriented Parquet files to an S3 location, such as `orders/date=2025-01-01/`.
2. A crawler can inspect data and infer a schema and partitions in the Glue Data Catalog. Review its inference and changes: a crawler is not a substitute for an agreed schema or data-quality checks. Tables can also be defined and updated by other supported methods.
3. Athena consults table metadata and reads the relevant S3 files for a SQL query. `WHERE date = '2025-01-01'` can prune other registered partitions, reducing scanned data. If the location, schema, format, permissions, or partition metadata is wrong, results can be incomplete or queries can fail.
4. A later run receives parameters such as source, target, and processing date rather than a separately copied script per date. Validate arguments, access, and allowable destinations; do not put credentials in parameters or logs. Notebooks and jobs can use related Glue environments, but an interactive notebook session and a repeatable scheduled job have different operational lifecycles.

Partitioning groups data by common filters such as date. Too many tiny partitions and files add metadata, listing, scheduling, and request overhead; overly coarse partitions scan more data. Compact files and choose partition keys based on measured queries and ingestion volume. Parquet and ORC organize data by column and can reduce reads for selected columns; JSON is convenient to inspect but may require more scanning. The best format depends on engine compatibility and workload.

For ordinary external tables, catalog partition registration or supported partition projection affects what Athena discovers. Transactional table formats such as Hudi and Iceberg maintain additional table metadata and have their own engine support and maintenance rules; do not treat their data files as an uncoordinated directory of standalone rows.

### Turn notebook exploration into a repeatable job

A notebook lets you run cells interactively, which is useful for inspecting a sample but can hide dependencies on earlier cells or session state. Put the tested logic in a version-controlled job script with an explicit starting point. For a PySpark Glue job, pass `--processing_date` on the run and read it with `getResolvedOptions(sys.argv, ["processing_date"])`. Validate the date before using it in any path. Running the same script with `2025-01-01` and `2025-01-02` should select two different input slices without changing the code. Glue's non-overridable job arguments take precedence over run arguments, which take precedence over defaults. Use a narrowly scoped role or a secret reference, not a password argument.

**Key takeaway:** Files hold the data, the catalog tells Athena how to find and interpret it, and a parameterized job makes the same processing repeatable.

## Further reading

- [AWS Glue job parameters](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-glue-arguments.html) — how arguments reach the script and which setting overrides which.

- [AWS Glue overview](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html) — jobs, crawlers, catalog, and notebooks.
- [Athena partitioning](https://docs.aws.amazon.com/athena/latest/ug/partitions.html) — partition pruning, discovery, and limitations.
