# How would you safely test a timestamp-based retention delete in PostgreSQL?

## Interview-ready answer

Agree on the age rule and time zone, preview the exact rows using a fixed cutoff, and test boundary cases before deleting. For example, for a cutoff of midnight UTC on 1 January, delete rows strictly older than that instant and retain rows exactly at it. Run in a transaction where practical and verify the result, but recognize that a very large delete can hold locks and generate substantial write-ahead logging; batching improves operational control at the cost of losing one all-or-nothing transaction.

## Detailed explanation

A **retention policy** says how long records must be kept; a **cutoff** is the instant separating expired and retained records. Confirm legal holds, archival requirements, recovery, and which timestamp represents the policy before deleting. Assume `created_at` is PostgreSQL `timestamptz`, and use an explicitly zoned, fixed cutoff:

```sql
BEGIN;
SELECT count(*) FROM events
WHERE created_at < TIMESTAMPTZ '2025-01-01 00:00:00+00';
-- Review representative IDs and verify an independently recoverable archive.
DELETE FROM events
WHERE created_at < TIMESTAMPTZ '2025-01-01 00:00:00+00'
RETURNING event_id;
-- Inspect results, then COMMIT if approved, otherwise ROLLBACK.
ROLLBACK;
```

A row at `2024-12-31 23:59:59+00` qualifies; a row exactly at the cutoff and one a second after it do not. Null timestamps do not match `<` and need an explicit policy. The example ends in `ROLLBACK` deliberately; it does not perform a permanent deletion. A production cutoff can be passed as a typed parameter computed once per run; reuse it for preview and every batch, and record it without logging sensitive records. Test on representative non-production data with pre-cutoff, exact-boundary, post-cutoff, null, and offset-equivalent instants. Confirm row identities and retained data, not just a count.

`timestamptz` represents an instant and displays it in the session time zone; the originally supplied zone is not stored. A timestamp without time zone represents a wall-clock value, and comparing it to `timestamptz` can depend on the session zone. Establish the business zone and daylight-saving policy explicitly, particularly if the rule is calendar days rather than elapsed hours. Concurrent inserts or updates can change the set between preview and deletion; use an appropriate transaction/isolation and coordination strategy rather than assuming the preview freezes the table.

Large deletes generate write-ahead log, dead tuples, locks, replication traffic, and vacuum work. Batch by a stable unique key and the same cutoff, committing each batch only if partial completion and restart are acceptable; throttle, monitor replication and vacuum, and track progress. For suitable tables, time partitioning can make whole-partition removal faster, but partition boundaries must exactly match the policy and removal has its own locking and recovery implications. A backup or archive is not proven usable until restore is tested.

## Further reading

- [PostgreSQL date/time types](https://www.postgresql.org/docs/current/datatype-datetime.html) — time-zone interpretation and storage.
- [PostgreSQL DELETE](https://www.postgresql.org/docs/current/sql-delete.html) — delete conditions, returning rows, and batching considerations.
