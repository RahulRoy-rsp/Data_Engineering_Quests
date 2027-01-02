# How would you reconcile source and target data beyond row counts?

## Interview-ready answer

Reconciliation checks whether the target reflects the intended source data *after* agreed filters and transformations. I would align the time window and business rules first, then compare key sets, duplicates, totals by meaningful groups, null rates, and selected field values—not just row counts.

For example, both sides can have 100 orders while the target is missing order 5 and has an unexpected order 101. Matching counts hide the mistake. Detailed checks give stronger evidence but cost processing time and require compatible source and target snapshots; legitimate rejects or transformations must be accounted for rather than treated automatically as errors.

## Detailed explanation

A **source** supplies data; a **target** contains the resulting copy or transformed dataset. A **key** identifies a record at the selected **grain**, meaning what one row represents. A **snapshot** is a consistent view at a particular boundary. Reconciliation compares the target with the *expected result*, which may differ from raw source data because of documented filtering, aggregation, conversion, or rejection.

### Why counts and totals are not enough

| Dataset | Order IDs and amounts | Count | Total |
|---|---|---:|---:|
| Source | 1: $10, 2: $20, 3: $30 | 3 | $60 |
| Target | 1: $10, 2: $20, 4: $30 | 3 | $60 |

Both checks pass, yet key 3 is missing and key 4 is unexpected. Even matching key sets and totals can conceal offsetting field errors, such as one order overstated by $5 and another understated by $5. For example, source amounts `(1: 10, 2: 20)` and target amounts `(1: 15, 2: 15)` both have two rows and total 30; comparing each matched key's amount reveals both errors.

In PostgreSQL, after independently checking that `order_id` is unique and non-null on both sides, find unequal amounts with a null-safe comparison:

```sql
SELECT s.order_id, s.amount AS source_amount, t.amount AS target_amount
FROM source_orders AS s
JOIN target_orders AS t ON s.order_id = t.order_id
WHERE s.amount IS DISTINCT FROM t.amount;
```

This returns both IDs in that example. It compares matching keys only; use separate anti-joins to find missing and unexpected keys. Apply agreed conversions and rounding before comparing if source and target types or business rules differ.

### Practice: equal counts, different keys

Suppose the expected and actual rows represent the same fixed batch. After checking that the keys are unique and non-null on both sides, compare them with a full outer join:

```sql
WITH expected(id) AS (VALUES (7), (8)),
     actual(id) AS (VALUES (7), (9))
SELECT COALESCE(e.id, a.id) AS id,
       CASE WHEN a.id IS NULL THEN 'missing' ELSE 'unexpected' END AS status
FROM expected e FULL OUTER JOIN actual a ON e.id = a.id
WHERE e.id IS NULL OR a.id IS NULL
ORDER BY id;
```

The output is `(8, missing)` and `(9, unexpected)`. Key 7 matches and is filtered out. The join finds missing and extra keys in one pass through the comparison logic; it does not compare values for shared keys or check duplicates. Check the query plan before assuming a particular join strategy or runtime.

### Practice: compare identity and nullable values together

Both environments below have two rows. Compare the same logical snapshot on each side, and verify that `id` is unique and non-null before using it to detect missing rows.

```sql
WITH a(id, qty) AS (VALUES (1, 4), (2, NULL::integer)),
     b(id, qty) AS (VALUES (1, 5), (3, NULL::integer))
SELECT COALESCE(a.id, b.id) AS id,
       CASE WHEN a.id IS NULL THEN 'only_b'
            WHEN b.id IS NULL THEN 'only_a' ELSE 'changed' END AS status
FROM a FULL JOIN b ON a.id = b.id
WHERE a.id IS NULL OR b.id IS NULL OR a.qty IS DISTINCT FROM b.qty
ORDER BY id;
```

The result is `(1, changed)`, `(2, only_a)`, and `(3, only_b)`. Test existence on `id`, not on `qty`: a real row can have an unknown quantity. `IS DISTINCT FROM` treats two null quantities as equal and a null versus a known quantity as different.

**Interview follow-up: What if IDs repeat or a small numeric difference is allowed?** If one row per ID is the contract, report duplicates before joining. If repeats are valid, compare at a finer grain or compare the counts of each normalized row. For numeric tolerance, agree on units and an absolute or relative threshold; apply it to matched, non-null values, with a separate rule for nulls.

### Set, multiset, and join comparisons

In PostgreSQL, `EXCEPT` compares whole selected rows but removes duplicate results. `EXCEPT ALL` preserves multiplicity by subtracting occurrences. For source amounts `(10, 10, NULL)` and target amounts `(10, NULL)`, ordinary `EXCEPT` returns no rows, while `EXCEPT ALL` returns one `10`. PostgreSQL's set operations treat nulls as matching for duplicate elimination, unlike `NULL = NULL` in an ordinary join. Compare in **both** directions to detect excess rows on either side:

```sql
(SELECT amount FROM source_orders EXCEPT ALL SELECT amount FROM target_orders)
UNION ALL
(SELECT amount FROM target_orders EXCEPT ALL SELECT amount FROM source_orders);
```

This example reports the unmatched value, not which side it came from; run the two differences separately or label each side if provenance matters. Columns must have compatible types and the same meaning. `GROUP BY` with counts is another way to find multiplicity differences; its null values form a group. An equality join does not match null keys, and duplicate keys can multiply matching pairs. Validate uniqueness first or explicitly compare grouped counts. Use `IS NOT DISTINCT FROM` for null-safe matched-field comparisons where that is the agreed policy, not as a substitute for a reliable identity.

### Scaling the comparison

For millions of rows, align a consistent source and target boundary, then compare bounded partitions such as date ranges. First compare counts, key ranges, null counts, and aggregates per partition; investigate mismatching partitions with key-level or full-row comparisons. Full comparison is strongest for the chosen semantics but requires substantial scanning, network transfer, and sorting or hashing. Indexes on stable join and partition keys can help selective lookups, but a sequential scan may be cheaper for a whole-table comparison. Use query plans and measure on representative data; an index is not proof of correctness. Hashes over consistently serialized rows can narrow a search but can collide and require consistent types, ordering, encoding, and null markers; sampling is cheaper but cannot prove equality. Escalate beyond aggregates even when they match if the assurance requirement demands it.

Normalize timestamps to an agreed instant and precision, define daylight-saving and rounding policies, and distinguish null from empty text. Agree on character encoding, Unicode normalization, collation, and whitespace rules before converting; never normalize away meaningful differences without approval. Primary keys enforce a stable non-null unique identity in the database that actually enforces them; indexes improve access but cannot make independently changing systems share a snapshot. In PostgreSQL a repeatable-read transaction gives a stable snapshot within one database, whereas separate databases require an explicitly coordinated boundary, a source change position, or a documented lag/reconciliation policy. Stronger isolation may introduce retries or long-lived snapshots, and it does not automatically synchronize independent systems.

### A practical sequence

1. **Align scope.** Establish the same extraction cutoff, time zone, filters, grain and source snapshot, and account for changes arriving during extraction. If the target stores order lines but the source has one row per order, first compare at a common grain. If an exact shared snapshot is unavailable, define an allowed lag and investigate differences after it expires.
2. **Account for flow.** Compare extracted, accepted, rejected and published counts using compatible categories. A rejected row should have a recorded reason; a correct published count alone does not explain where missing inputs went.
3. **Compare keys and duplicates.** Find keys only in source and only in target, then group each side to identify duplicates. For example, with non-null unique order IDs, this SQL finds missing source keys:

   ```sql
   SELECT s.order_id
   FROM source_orders AS s
   WHERE NOT EXISTS (
       SELECT 1 FROM target_orders AS t WHERE t.order_id = s.order_id
   );
   ```

   Swap source and target to find unexpected target keys. Check duplicates separately: `NOT EXISTS` tests presence, not multiplicity, and null keys need their own checks.
4. **Compare aggregates and fields.** Check revenue by date and region, null rates and selected values. Compare in the same currency and rounding convention. For large datasets, consistent canonical formatting and hashes can narrow candidates, but hashes can collide and do not replace investigation.
5. **Explain and resolve differences.** Document expected rejects, intentional transformations and tolerances; inspect representative field-level mismatches, rerun or repair the affected scope, and monitor unresolved discrepancies.

Frequent cheap checks provide early warning; deeper key and field checks cost more but are useful after a migration, backfill, or suspicious trend. A match increases confidence, not proof that the source itself is correct. See [data-quality checks](data-quality-checks.md).

**Key takeaway:** Equal counts are a starting point. Compare which records exist and whether their values agree under the same rules.

## Further reading

- [Microsoft Learn: Incremental data loading](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-overview) — background on source windows and progress boundaries relevant to reconciliation.
- [PostgreSQL set operations](https://www.postgresql.org/docs/current/queries-union.html) — `EXCEPT` and `EXCEPT ALL`.
- [PostgreSQL table expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html) — joins and grouping behavior.
