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

Both checks pass, yet key 3 is missing and key 4 is unexpected. Even matching key sets and totals can conceal offsetting field errors, such as one order overstated by $5 and another understated by $5.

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

## Further reading

- [Microsoft Learn: Incremental data loading](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-overview) — background on source windows and progress boundaries relevant to reconciliation.
