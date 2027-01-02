# How does Snowflake MERGE combine matched and unmatched rows?

## Interview-ready answer

Snowflake's `MERGE` compares a source dataset with a target table using a join condition, then applies actions based on whether a source row matches. A common pattern updates an existing row with `WHEN MATCHED` and inserts a new one with `WHEN NOT MATCHED`.

For example, an incoming order 101 can update an existing order 101, while order 102 is inserted if it is new. This is convenient for incremental loads, but the source and target keys must be prepared carefully: duplicate or null keys and conflicting versions are not solved automatically.

## Detailed explanation

Imagine the target contains `(101, $20)`, and today's staged source has `(101, $25)` and `(102, $10)`. Assuming one non-null source row per order and no duplicate target keys:

```sql
MERGE INTO orders AS t
USING staged_orders AS s
  ON t.order_id = s.order_id
WHEN MATCHED THEN UPDATE SET amount = s.amount
WHEN NOT MATCHED THEN
  INSERT (order_id, amount) VALUES (s.order_id, s.amount);
```

The condition matches order 101, so its amount becomes $25. Order 102 has no target match, so it is inserted at $10. The resulting table contains 101/$25 and 102/$10. Snowflake also supports matched deletes and conditional clauses, but this example does not implement them.

Before production use, decide how to handle stale updates, missing keys, deletes, and multiple matches. A naive merge may overwrite a newer target with an older source value. See [multiple source matches](merge-multiple-source-matches.md) and [merge keys and reruns](merge-keys-safe-reruns.md).

### What each part means

The **target** is the table being changed; the **source** is the set of incoming rows, often a staging table loaded before validation. The `ON` expression defines a match: here it compares the order IDs, which are assumed to identify one current order. For each matching source/target pair, the matched clause replaces the target amount. For each source row with no matching target, the not-matched clause inserts the listed values. A target order absent from today's source is left alone; it is not automatically deleted.

This is an **upsert** (update existing rows or insert new ones), useful when a batch contains only changed records. It avoids writing separate application-side update and insert loops, but it does not determine the authoritative version. If the target already has order 101 at $30 from 11:00 and a late 10:00 source event says $25, this unconditional update regresses it to $25. Store and compare a trustworthy source version when the business requires newer changes to win, and design the comparison and null policy explicitly.

### Before and after the statement

Validate that source keys are present and that source and target each have the expected uniqueness at the intended **grain**, meaning what one row represents. For multiple incoming versions, apply a deterministic winner rule before the merge. If a change stream includes deletes, keep its operation type and explicitly define the matched delete and what an unmatched delete means; this sample does neither. Standard Snowflake table primary and unique key constraints generally are not enforced, so declared keys alone are not a substitute for checks.

Test inserts, updates, repeated delivery, stale events and target duplicates using disposable data. A successful statement shows that SQL ran, not that the matching rule was correct; reconcile counts and inspect representative rows afterwards. A repeated batch can leave the same values yet still cause unwanted downstream effects if the wider pipeline treats every update as a new change.

**Key takeaway:** `ON` identifies the row; `WHEN` clauses decide what to do with it.

## Further reading

- [Snowflake: MERGE reference](https://docs.snowflake.com/en/sql-reference/sql/merge) — syntax, examples, and duplicate-match behavior.
