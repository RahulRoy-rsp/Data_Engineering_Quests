# How would you design a merge key, handle null keys, and make incremental reruns safe?

## Interview-ready answer

Start with the **grain**: what does one target row represent? Choose a stable key that uniquely identifies that row, check for duplicate and missing keys, and apply changes in a deterministic order. For example, a table holding one row per order line may need `(source_system, order_id, line_id)`, not just `order_id`.

Quarantine records with missing key fields unless the business has a justified matching rule. To make reruns safe, deduplicate the input and ensure repeating the same batch leaves the same final result. This requires attention to updates, deletes, progress markers, and overlapping runs—not just a `MERGE` statement.

## Detailed explanation

### Example: loading order lines

Two systems can both issue order 101, and each order can have several line items. A key containing only `order_id` could incorrectly combine distinct records. The combination of source system, order ID, and line ID is a better candidate if the source guarantees those fields are stable.

1. **Validate:** Check source and target for duplicate keys. If `line_id` is missing, quarantine the row for investigation rather than matching every missing line to the same invented value.
2. **Resolve versions:** If two source changes have the same key, choose the latest according to a reliable source sequence and tie-break rule; retain delete information where needed.
3. **Apply safely:** Update or insert based on the full key and a defined version policy. Replaying the same batch should produce the same target state.
4. **Recover safely:** Coordinate concurrent runs and commit progress markers consistently with the data, within the guarantees of the platform. Test a crash and replay, not just the happy path.

In ordinary SQL equality, `NULL = NULL` is not true. A null key can therefore fail to match and be inserted repeatedly. A null-safe comparison is appropriate only when the business actually considers those missing values equivalent. See [pipeline idempotency](../fundamentals/pipeline-idempotency.md).

### Work through the key

The **grain** is the real-world thing represented by one row. Suppose `(shop_a, 101, 1)` and `(shop_a, 101, 2)` are two different lines, and `(shop_b, 101, 1)` is another system's line. Matching only `order_id = 101` confuses all three. Matching all three fields keeps them separate, provided the source system's identifiers are stable and unique at that grain. A **duplicate key** means two rows have the same complete key; it can indicate either repeated delivery or a broken assumption, so inspect both source and target.

```sql
SELECT source_system, order_id, line_id, COUNT(*) AS row_count
FROM staged_order_lines
GROUP BY source_system, order_id, line_id
HAVING COUNT(*) > 1;
```

This reports repeated keys, not necessarily bad data: multiple legitimate change events for one line must first be interpreted as versions. Check nulls separately, and make sure any target uniqueness checks match the intended current-state grain. A generated identifier is useful only if its mapping stays stable across retries; generating a new random identifier for the same logical line each run defeats matching.

### What a safe replay actually requires

**Idempotent** means applying the same input again has the same intended effect as applying it once. Suppose sequence 7 changes quantity to 3. An absolute assignment of 3 can be replay-safe; `quantity = quantity + 3` is not, because a retry adds another 3. If sequence 6 arrives after 7, replay safety alone is insufficient: compare reliable versions and reject stale changes. If deletion physically removes the version needed to reject an old replay, retain an appropriate tombstone or other durable version record.

A **progress marker** (or watermark) records how far the source has been processed. If it advances before target changes are durable, a crash can skip records; if data is applied before the marker advances, a crash can cause replay, which the design must tolerate. Coordinate marker and data commits where platform guarantees permit, serialize or otherwise coordinate overlapping writers, and test failures at each boundary. A null-safe comparison can intentionally match nulls, but it may also collapse distinct unknown entities; quarantining incomplete keys is often safer than inventing a shared placeholder.

**Key takeaway:** Match on stable identity, compare versions separately, and move the checkpoint only when the data is durable.

## Further reading

- [Snowflake: MERGE reference](https://docs.snowflake.com/en/sql-reference/sql/merge) — matching and duplicate-source behavior.
- [Microsoft Learn: Idempotent consumer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer) — stable identifiers and retry safety.
