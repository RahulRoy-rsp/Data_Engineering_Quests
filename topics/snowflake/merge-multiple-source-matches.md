# What happens when multiple source rows match one target row in Snowflake MERGE?

## Interview-ready answer

If multiple source rows propose conflicting updates, or one proposes an update and another a delete for the same target row, the outcome is **nondeterministic**: there is no single unambiguous action. Snowflake normally returns an error because `ERROR_ON_NONDETERMINISTIC_MERGE` defaults to `TRUE`; if disabled, it may choose an unspecified source action.

For example, if two source rows update order 42 to different amounts, decide which update is authoritative before merging. Rank or aggregate records using a documented business rule, not an arbitrary choice. This adds a preparation step but avoids surprising or incorrect results.

## Detailed explanation

Suppose the target has order 42 at $20. The incoming source contains an update to $25 at 10:00 and an update to $30 at 10:05. Both match the same target order. A merge that tries to apply both updates is ambiguous: should the final amount be $25 or $30?

A safer sequence is:

1. Define the intended key: here, one current row per order ID.
2. Use a reliable source sequence or update time plus a stable tie-breaker to rank versions. Under a “latest event wins” rule, the 10:05/$30 row is selected.
3. Check ties and invalid keys, then merge the single selected row. Preserve the operation type if the latest event represents a delete.

Not every multiple match is nondeterministic: Snowflake documents cases such as multiple qualifying deletes without a conflicting update. Also, if duplicate source rows have **no** target match, each qualifying source row can be inserted. `MERGE` therefore does not replace source deduplication or target-key checks. See [ROW_NUMBER](../sql/row-number-deduplication.md).

### Prepare one authoritative change

A **target** is the table being modified, and the **source** is the incoming dataset. The join condition connects them. If two source rows meet the condition for the same target row, both can qualify for the matched action; `MERGE` does not interpret the later timestamp as the winner unless the source is prepared accordingly. A deterministic result means the specified rules identify one outcome rather than leaving the choice unspecified.

For the example, assume `event_id` is unique, non-null, and an accepted tie-breaker for equal timestamps. This Snowflake query selects one incoming row per order:

```sql
SELECT order_id, amount, updated_at, event_id
FROM staged_orders
WHERE order_id IS NOT NULL
QUALIFY ROW_NUMBER() OVER (
  PARTITION BY order_id
  ORDER BY updated_at DESC NULLS LAST, event_id DESC
) = 1;
```

`PARTITION BY` forms a group per order; the ordering places 10:05/$30 before 10:00/$25; `ROW_NUMBER` assigns 1 and 2; and `QUALIFY` filters the window result to row 1. The query excludes missing keys rather than silently merging them; in a real load, capture and investigate those rows. If missing timestamps are not trustworthy, reject them instead of merely sorting them last. If the final ordering is not unique, resolve or quarantine ties rather than assuming the chosen record will be stable.

### Distinguish update, delete, and insert cases

Snowflake allows multiple source matches to produce a deterministic delete when no conflicting update also applies. By contrast, multiple qualifying updates are nondeterministic even if their proposed values happen to look identical. If there is no target match, multiple source duplicates may all be inserted, so a successful merge does not establish uniqueness. Also check duplicates already in the target; selecting one source row per key does not repair them. Aggregation can be appropriate when a business rule genuinely combines values, but `MAX` of individual columns can construct a row that never appeared in the source.

## Further reading

- [Snowflake: MERGE reference](https://docs.snowflake.com/en/sql-reference/sql/merge) — see duplicate join behavior and nondeterministic results.
