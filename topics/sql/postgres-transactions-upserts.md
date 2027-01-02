# How do PostgreSQL transactions, isolation, and upserts protect bulk writes?

## Interview-ready answer

A transaction groups database operations so they commit together or roll back on failure. Isolation controls what concurrent transactions can observe; stronger isolation can require retrying a whole transaction. For example, load a batch into a staging table, validate it, and upsert it into a target within a transaction. PostgreSQL `INSERT ... ON CONFLICT` uses a suitable unique constraint or index to resolve an insert collision atomically; `MERGE` supports broader conditional actions from a source, but has different concurrency behavior. Check the server version: `MERGE` starts in PostgreSQL 15, and capabilities vary by version. Larger transactions improve all-or-nothing behavior but can hold locks and consume resources longer.

## Detailed explanation

A **transaction** is a unit of work: `BEGIN` starts it, `COMMIT` makes its database changes durable, and `ROLLBACK` cancels its uncommitted changes. A **constraint** is a rule enforced by the database; an **upsert** inserts a new row or updates an existing one. A staging table temporarily holds input rows before validation and application.

Suppose `orders` has primary key `order_id`; it contains `(1, 10)`, and a batch contains `(1, 12)` and `(2, 8)`:

```sql
BEGIN;
-- Load and validate staging_orders here; order_id must be unique in the batch.
INSERT INTO orders (order_id, amount)
SELECT order_id, amount FROM staging_orders
ON CONFLICT (order_id) DO UPDATE
SET amount = EXCLUDED.amount;
COMMIT;
```

The primary key supplies the unique index used to identify conflicts. ID 1 becomes 12; ID 2 is inserted with 8. `EXCLUDED.amount` is the proposed incoming value. If validation fails, roll back rather than commit. Multiple input rows trying to update the same target in one statement can cause an error; deduplicate using a meaningful ordering rule first. A failed statement usually leaves the transaction unusable until rollback or rollback to an appropriate savepoint.

`ON CONFLICT DO UPDATE` needs a matching usable non-deferrable unique constraint or unique index; index inference and partial-index predicates require care. In the absence of an independent error, PostgreSQL provides an atomic insert-or-update outcome even with concurrent inserts; a `DO UPDATE ... WHERE` condition can instead skip the update. `MERGE` joins a source to a target and chooses the first applicable `WHEN` action. It can express conditional updates, inserts, and deletes, but a concurrent insert can cause a uniqueness error rather than the same conflict resolution guarantee. Ensure a source does not try to change one target multiple times. PostgreSQL 15 supports `MERGE`; `WHEN NOT MATCHED BY SOURCE` and `RETURNING` were added in PostgreSQL 17, so consult the installed version's documentation. A partial incremental source must never be treated as a complete snapshot for deleting unmatched target rows.

At PostgreSQL's default **Read Committed**, each statement sees a fresh snapshot of committed data. **Repeatable Read** keeps a transaction snapshot but can still permit serialization anomalies. **Serializable** detects conflicting patterns so committed transactions behave as if run serially; a serialization failure requires restarting the entire transaction, including reads, not just retrying the last statement. Other errors and deadlocks also require deliberate handling. Do not repeat external side effects blindly when retrying.

Large transactions can retain old row versions, hold locks, and increase rollback time. Smaller commits reduce transaction size but expose partial progress and require durable checkpoints and idempotent replay. Choose according to atomicity and recovery requirements.

**Key takeaway:** A transaction defines what commits together. Use `ON CONFLICT` for a unique-key upsert; use `MERGE` when the source comparison needs different actions, and plan for concurrent writes.

## Further reading

- [PostgreSQL 17 release notes](https://www.postgresql.org/docs/17/release-17.html) — lists the `MERGE` features introduced in version 17.

- [PostgreSQL INSERT](https://www.postgresql.org/docs/current/sql-insert.html) — conflict targets and `ON CONFLICT` semantics.
- [PostgreSQL 15 MERGE](https://www.postgresql.org/docs/15/sql-merge.html) — initial syntax and matching behavior.
- [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html) — snapshots, anomalies, and retries.
