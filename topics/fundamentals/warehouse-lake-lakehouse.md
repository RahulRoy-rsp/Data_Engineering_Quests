# How do a data warehouse, a data lake, and a data lakehouse differ?

## Interview-ready answer

A **data warehouse** focuses on curated data prepared for reporting and analysis. A **data lake** can hold many forms of data—including source-like files, logs, and images—often in low-cost object storage. A **lakehouse** adds managed table and analytical capabilities on top of lake-based storage.

Imagine a shop collecting purchase records and website-click logs. It might keep the original logs in a lake and publish cleaned sales tables in a warehouse or lakehouse. The lake provides flexibility, but without good organization and access controls, finding trustworthy data becomes difficult. Products overlap, so the right choice depends on actual features, workloads, and costs.

## Detailed explanation

| Approach | What it is useful for | A consideration |
|---|---|---|
| Warehouse | Consistent SQL reporting on modeled business data | Preparing and storing curated data requires ongoing work |
| Lake | Keeping diverse files for exploration, replay, and analysis | Raw files need cataloging, quality checks, and security |
| Lakehouse | Using lake storage with table-management and analytical features | Capabilities and operational complexity vary by platform |

### Example: an online shop

1. The website produces JSON click events, while the order system provides structured sales records. The team lands both in a lake and labels their source and arrival time.
2. Engineers clean the order records and agree on what counts as a completed sale. They publish a curated sales table for analysts.
3. That table could live in a separate warehouse, or be managed as a table on lake storage with a lakehouse platform. A dashboard then calculates monthly revenue from the curated table rather than reading every raw file.

A lake is not automatically disorganized, and a warehouse can also contain relatively raw data. A lakehouse does not remove the need for governance, and it does not guarantee zero data copies. Compare security, supported formats, transaction features, query needs, and total operating cost rather than choosing by name alone.

### From incoming files to a trusted answer

A **schema** describes data's expected structure, such as column names and types. A warehouse usually presents governed tables with agreed definitions so many people can run SQL, the language commonly used to query tables. A lake commonly uses **object storage**, which stores named objects such as files, and can hold both structured tables and less structured material. A lakehouse combines lake-based storage with a table layer and query engines; depending on the implementation, the table layer can track table versions and coordinate changes by multiple writers.

Suppose two permitted order records are `(101, paid, $20)` and `(102, pending, $15)`, alongside click-event JSON files. One possible flow is:

1. Store the original permitted files in the lake with source and arrival metadata. The JSON clicks remain available for a future analysis, subject to retention policy.
2. Validate the order IDs and amounts, then apply a business definition: only `paid` orders count as completed sales. The intermediate cleaned rows still include both orders; the reporting table contains order 101 and reports $20.
3. Publish that reporting table in a warehouse or as a managed lakehouse table. Record the definition so an analyst knows why the $15 pending order was excluded.

A **catalog** helps people find datasets and understand their owners and definitions. **Governance** includes access permissions, quality rules, and retention or deletion policies. None is supplied automatically just by picking a storage label.

### How to choose

A warehouse is a natural starting point for consistent, SQL-heavy business reporting; a lake is useful when diverse source files, exploration, or replay are important; a lakehouse can be attractive when teams want managed analytical tables on lake storage. Compare the actual engine's transaction guarantees, supported formats, performance, interoperability, security, and operating effort. Storage may be inexpensive while repeated processing and extra copies are not. The categories overlap: a lake can contain curated tables, a warehouse can hold less-refined data, and a lakehouse does not guarantee that every tool sees identical results or that no copies exist.

**Key takeaway:** A lake stores varied inputs; a warehouse serves curated analysis; a lakehouse adds managed tables to lake storage.

## Further reading

- [Microsoft Learn: What is a data lake?](https://learn.microsoft.com/en-us/azure/architecture/data-guide/scenarios/data-lake) — lake architecture, layers, and comparison with warehouses.
