# What data-quality checks cover completeness, uniqueness, validity, and consistency?

## Interview-ready answer

Data quality means fitness for a particular use. **Completeness** asks whether required records and fields are present; **uniqueness** whether there are unwanted duplicates; **validity** whether values follow agreed rules; and **consistency** whether related values agree. For orders, I might check that every order ID is present and unique, status is allowed, and each required customer ID refers to a known customer.

The right response depends on the business: block publication, quarantine suspect records for review, or warn while continuing. A strict check can be wrong if, for example, a negative amount represents a valid refund or a customer record is expected to arrive later. Checks should be agreed with data owners and monitored over time.

## Detailed explanation

A **record** is a row, and a **field** is a column value. A dataset's **grain** is what one row represents: one order, for example, differs from one order line. A **key** identifies an entity at that grain. A **null** means a missing or unknown value, not necessarily zero or an empty string. A **quarantine** is a separate location for suspect data awaiting investigation, not proof that the data is bad.

| Dimension | Example check | Possible issue and qualification |
|---|---|---|
| Completeness | Every expected daily store file arrives and each order has an ID | A missing file cannot be discovered just by checking rows that arrived; compare with an expected-file list. |
| Uniqueness | One row per `order_id` in an order-level table | Repeated IDs may be valid at order-line grain, where `(order_id, line_id)` could be the key. |
| Validity | Status is in an agreed list; currency has an allowed format | A syntactically valid value can still be wrong for the business. |
| Consistency | Each required customer ID matches a customer in the relevant snapshot | A mismatch can be a broken relationship or simply a late-arriving customer. |

### Worked example

Suppose 100 order-level rows arrive. One lacks an order ID, two rows share one ID, and one references an unknown customer. There are 99 non-null IDs and one duplicated ID group; the two duplicate rows might represent one extra row, but do not assume which to remove. Failures can overlap, so adding check counts does not necessarily give the number of distinct bad rows.

1. Compare received files to the expected store/date list and check required fields. A 100-row batch may still be incomplete if an entire store is absent.
2. Group non-null IDs and inspect groups with more than one row. Ask whether they are duplicate deliveries, legitimate line items, or different versions.
3. Check allowed statuses and apply business-specific amount rules; do not reject every negative amount if refunds are permitted.
4. Compare customer IDs to a customer snapshot at the appropriate cutoff. Allow an agreed delay if customers can arrive after orders.
5. Record counts, examples with sensitive values protected, and outcomes. Block, quarantine, or warn according to severity and ownership; track trends and investigate recurring issues.

For example, this portable SQL reports duplicate non-null IDs; it returns an ID and its row count, not the number of distinct invalid rows across all checks:

```sql
SELECT order_id, COUNT(*) AS row_count
FROM orders
WHERE order_id IS NOT NULL
GROUP BY order_id
HAVING COUNT(*) > 1;
```

Database constraints can prevent some errors at write time, but do not replace arrival checks or business review. In PostgreSQL, for example, a `CHECK` expression evaluating to null passes, so combine a required-field rule with `NOT NULL`. Thresholds can reduce alert noise, but a gradual deterioration can remain under a per-run threshold; monitor the trend too. See [source-target reconciliation](source-target-reconciliation.md).

**Key takeaway:** Check what should be there, what should be unique, what is allowed, and what must agree.

## Further reading

- [PostgreSQL: Data constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) — examples of database-enforced checks, uniqueness, and relationships.
