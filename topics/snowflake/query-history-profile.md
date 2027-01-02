# How would you use Snowflake query history and query profile to investigate performance?

## Interview-ready answer

Use **query history** to find the slow execution and inspect its timing, warehouse, status, and SQL. Then use the **query profile** to see which operations did the most work—for example, a large scan, an unexpectedly expanding join, or data spilling to disk.

Suppose a report used to return 1,000 rows but a join now produces one million intermediate rows. Checking duplicate join keys may reveal a many-to-many match. Fix the cause and compare similar runs; increasing warehouse size can help some workloads, but may cost more and hide an inefficient query.

## Detailed explanation

### Example investigation

1. In Snowsight, open **Monitoring → Query History** and locate the run by time, query ID, warehouse, or duration. Check whether the delay was time waiting in a queue, execution time, or an error.
2. Open the query profile. Look at expensive operators and how many rows enter and leave each join. A jump from thousands to millions can signal a key or grain problem, though some expansions are intentional.
3. For a date-filtered sales query, compare partitions scanned with the total. If almost all are scanned, examine the filter and data layout; see [micro-partitions and pruning](micro-partitions-pruning.md).
4. Check for spilling, make a targeted change, and compare representative runs under similar warehouse size, concurrency, and cache conditions.

A larger warehouse may improve a genuinely compute-heavy query, but it increases cost and will not correct an incorrect join. Query-history visibility and profile availability depend on permissions and retention.

### Separate waiting from work

A **warehouse** provides the compute that executes queries. A query's elapsed time can include waiting for resources as well as execution, so first inspect the history details rather than assuming the SQL itself is slow. If most time is queueing, investigate concurrency and warehouse availability; changing a join may not solve that wait. If execution dominates, open the profile. An **operator** is a step such as scanning a table, joining inputs or aggregating rows; its statistics help identify where work happens, though percentages and row counts need context.

For example, suppose the orders input contains 1,000 rows. Joining it to a supposedly one-row-per-customer table unexpectedly produces 1,000,000 intermediate rows. Check whether customer keys repeat on both sides and whether the join includes every necessary key. A many-to-many join can legitimately expand rows, so compare the output to the intended **grain** (what one row represents) before changing it. Fixing a missing condition or an unintended duplicate may improve both correctness and speed; blindly applying `DISTINCT` can hide the underlying error.

### Interpret scan and spill evidence

A **scan** reads table data; pruning avoids reading micro-partitions that cannot satisfy a filter. If 990 of 1,000 partitions are scanned for a narrow date range, inspect the actual filter and data layout, but do not assume a clustering key is automatically worthwhile. **Spilling** means intermediate data is written to local or remote storage when memory is insufficient; it can slow processing. Reduce unnecessary input or intermediate rows first, then evaluate whether a larger warehouse is justified.

Make one change at a time and compare equivalent inputs, result correctness, warehouse size, concurrency and cache conditions. A reused cached result may make a run look fast without exercising the same work, while different data volumes can distort the comparison. Record the query IDs and relevant metrics, not just wall-clock time. Snowsight history, profile details and longer-term history sources have different access and retention rules, so lack of a visible execution is not proof that it never ran.

**Key takeaway:** Use history to find the slow run; use its profile to find which step did the work.

## Further reading

- [Snowflake: Query activity and query profile](https://docs.snowflake.com/en/user-guide/ui-snowsight-activity) — finding executions and interpreting profiles.
