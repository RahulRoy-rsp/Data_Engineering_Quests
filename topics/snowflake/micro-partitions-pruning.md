# What are Snowflake micro-partitions, and how does pruning affect performance?

## Interview-ready answer

Snowflake automatically organizes table data into storage units called **micro-partitions** and records metadata about their values. **Pruning** means using that metadata to skip partitions that cannot contain rows needed by a query.

For example, if a query asks for March orders, Snowflake may skip a partition whose dates are all in January. Reading less data can make a query faster and cheaper to run, but the benefit depends on how data is laid out and whether the filter supports pruning. Clustering can help some workloads, but has maintenance costs.

## Detailed explanation

Imagine three simplified micro-partitions:

| Partition | Date range recorded in metadata |
|---|---|
| A | January 1–31 |
| B | February 1–28 |
| C | March 1–31 |

For a March date filter, Snowflake can use the ranges to skip A and B and read the relevant data from C. This is a simplified illustration: if all three partitions contain mixed January–March dates, their ranges overlap and the metadata may not allow the same skipping. Snowflake also stores columns separately and can avoid reading unnecessary columns.

In practice, inspect the query profile's partitions scanned versus total. For suitable large tables and recurring filters, clustering related values may reduce overlap; it costs compute to maintain and is not a guarantee of improvement. Test a representative workload rather than assuming every filter or data layout will prune well.

### Why data layout changes the amount read

A micro-partition is an automatically managed unit of table storage, not a partition the user has to create for each month. Snowflake records metadata such as value ranges for its columns. Given a filter, the engine compares those ranges to the requested values: if the metadata proves a partition cannot contain a match, it can skip that partition. A remaining partition is only a *candidate*; its rows still need to be checked, because the range does not prove that a particular value actually occurs.

For an `order_date` column of type `DATE`, a clear half-open range is:

```sql
SELECT order_id, order_date
FROM orders
WHERE order_date >= DATE '2024-03-01'
  AND order_date < DATE '2024-04-01';
```

In the illustration, January and February ranges cannot overlap this interval, while March can. The upper bound excludes April 1 without needing to know the last day of March. Actual pruning depends on the stored data, expression and optimizer; even a selective result can scan many partitions when dates are spread throughout them. Snowflake documents limitations, including some predicates involving subqueries. A small result is not proof of a small scan.

### Decide whether to change layout

**Clustering** places related values closer together across micro-partitions, reducing overlapping ranges for chosen columns; Snowflake manages the underlying storage. A clustering key can help repeated selective filters on a sufficiently large table, but automatic reclustering consumes credits and can increase storage costs as data changes. It is not a general-purpose index and is not always worth maintaining. First inspect representative query profiles, including partitions scanned versus total and elapsed time, then compare the benefit with maintenance cost. A lower scan count is useful evidence, not a guarantee of a faster or cheaper overall workload.

**Key takeaway:** Pruning skips data that cannot match. Check what Snowflake actually scanned before paying to change the layout.

## Further reading

- [Snowflake: Micro-partitions and clustering](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions) — storage metadata, pruning, and clustering.
