# How can ROW_NUMBER identify duplicates, and how do you choose which row to keep?

## Interview-ready answer

`ROW_NUMBER()` numbers rows within a group in an order you specify. To identify duplicate versions, group by the business identifier and rank the preferred record first; then keep row 1. For example, for two updates to the same order, keep the update with the latest trustworthy sequence number.

The ordering is a business decision, not just SQL syntax: decide whether “latest” is actually correct and include a reliable tie-breaker. Also check whether repeated records are unwanted duplicates or legitimate history before discarding them.

## Detailed explanation

Suppose the incoming data contains two versions of order 42:

| order_id | updated_at | event_id | amount |
|---|---|---:|---:|
| 42 | 10:00 | 11 | $20 |
| 42 | 10:05 | 12 | $25 |

The business rule says to keep the latest update; if timestamps tie, use the greatest unique event ID. Rank within each order:

```sql
SELECT *
FROM (
  SELECT s.*, ROW_NUMBER() OVER (
    PARTITION BY order_id
    ORDER BY updated_at DESC NULLS LAST, event_id DESC
  ) AS rn
  FROM staging_orders AS s
) AS ranked
WHERE rn = 1;
```

The 10:05 row receives `rn = 1` and is returned; the earlier row receives `rn = 2`. This example puts missing timestamps last, assumes the event ID is non-null and uniquely resolves ties, and still selects a missing-timestamp row when all versions lack timestamps. Reject those rows instead if a known timestamp is required. For change events, preserve delete operations and ordering; if the target needs full history, do not throw earlier versions away.

To find keys with more than one row before deciding which version to keep, use:

```sql
SELECT order_id, COUNT(*) AS row_count
FROM staging_orders
GROUP BY order_id
HAVING COUNT(*) > 1;
```

For the two order-42 rows above, this returns `(42, 2)`. It counts repeated keys, not necessarily invalid records: the two rows may be legitimate history. Null keys form a group too and may need separate validation.

### From business rule to ranking

A **business identifier** is the field or combination of fields that identifies the real-world entity at the intended grain, such as one current row per order. `PARTITION BY order_id` starts numbering again for every order; `ORDER BY updated_at DESC` puts the newest timestamp first, and `event_id DESC` breaks timestamp ties. The outer query is needed because the window result `rn` is calculated after the inner query's row filtering. `rn = 1` selects one row per order; `rn > 1` exposes the other candidate rows for review.

For example, if a third row `(42, 10:05, 13, $27)` arrives, the ranking is event 13 first, event 12 second, and event 11 third. This assumes a greater event ID is the agreed tie-breaker, not merely that IDs look sequential. If the ordering columns still tie, `ROW_NUMBER` assigns distinct numbers but does not guarantee which tied row is first. Add a stable, unique final ordering field or quarantine unresolved ties. Specify `NULLS FIRST` or `NULLS LAST` where supported rather than relying on a dialect's defaults, and decide whether missing timestamps should instead be rejected.

### Choosing whether to deduplicate

Exact repeated delivery of the same event is different from two valid changes to the same order. For a current-state table, selecting the latest valid change may be appropriate; for an audit or history table it would lose meaningful events. Likewise, a late-arriving older change should not overwrite a newer target just because it appeared in the latest batch. Preserve the raw events when appropriate, count rejected or superseded rows, and compare the selected version with the target's version before updating it.

`ROW_NUMBER` chooses a whole row, unlike aggregating each column independently with `MAX`, which can combine values from different events into a record that never existed. Ranking requires enough sorting and a trustworthy ordering rule; neither the function nor a unique row number proves that the selected row is correct.

**Key takeaway:** Partition by what makes rows versions of the same thing; order by what makes one version the winner.

## Further reading

- [Snowflake: ROW_NUMBER](https://docs.snowflake.com/en/sql-reference/functions/row_number) — syntax, partitioning, and ordering.
