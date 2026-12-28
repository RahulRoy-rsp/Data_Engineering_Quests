# What are indexes and unique constraints, and how would you investigate a slow PostgreSQL query?

## Interview-ready answer

A unique constraint prevents duplicate key values under its database rules; an index is a separate access structure that can speed lookups, although it adds storage and write cost. PostgreSQL normally creates a unique index to enforce a unique constraint. For example, an index on `(customer_id, created_at)` may help fetch one customer's recent orders. Check a representative query with `EXPLAIN`, compare estimated and actual rows when safe, and measure before and after: scanning the whole table can be faster when most rows match.

## Detailed explanation

A **row** is one record and a **key** is a column or set of columns used to identify or relate records. A primary key is unique and non-null; a foreign key requires referenced values to exist, subject to null and constraint rules. A unique constraint enforces uniqueness without necessarily being the table's primary key; PostgreSQL normally allows multiple nulls unless configured otherwise. An index helps locate rows but an ordinary non-unique index does not enforce uniqueness. A foreign key does not automatically create an index on its referencing columns. See [key types](../data-modeling/key-types.md).

Suppose `orders` contains millions of rows, while customer 17 has 12:

```sql
EXPLAIN SELECT order_id, created_at
FROM orders
WHERE customer_id = 17
ORDER BY created_at DESC;

CREATE INDEX orders_customer_created_idx
ON orders (customer_id, created_at DESC);
```

The planner estimates the cost of candidate plans. Before an index, it may scan the table and sort matching rows; after creation, it may find customer 17's entries in index order and retrieve matching rows. This is a hypothesis, not a guarantee: selectivity, row width, data distribution, statistics, cache, and query shape matter. A composite index's leading columns matter: an index beginning with `customer_id` may be less useful for a query filtering only by `created_at`. Test actual workload, including write overhead and index size.

1. Capture a representative query, parameter values, data volume, and baseline latency without exposing sensitive data. Identify whether time is spent on database execution, network, or application work.
2. Inspect `EXPLAIN` for scans, joins, sorts, and estimated rows. Where execution is safe, `EXPLAIN (ANALYZE, BUFFERS)` actually runs the statement and reports measured rows, loops, time, and buffer activity. It executes write statements too; even a rollback cannot undo every possible side effect. Use a safe environment and appropriate permissions.
3. Compare estimates with actuals while accounting for loops and early termination. Stale or inadequate statistics can distort estimates; investigate `ANALYZE` and data distribution. A sequential scan may be correct for a large fraction of the table.
4. Test a targeted index or query change against representative data, then compare performance and operational cost. Indexes require storage and maintenance on inserts, updates, and deletes; additional indexes can slow bulk loads.

## Further reading

- [PostgreSQL: using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) — plans, actual execution, and row estimates.
- [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) — unique, primary-key, and foreign-key rules.
