# What happens when multiple source rows match one target row in Snowflake MERGE?

## Interview-ready answer

`MERGE` applies changes; it doesn't decide which incoming row should win. If two versions of absence event 101 both match an existing row and qualify for an update, Snowflake errors by default. If event 101 doesn't exist yet, both incoming rows can instead be inserted. I'd use a trustworthy source version to keep one row per event before merging, check that the target keys are unique, and prevent old versions from overwriting newer ones. Ranking adds work, but it makes retries predictable.

## Detailed explanation

A `MERGE` joins incoming rows (the **source**) to the table being changed (the **target**). If two qualifying source rows try to update one target row, or an update competes with a delete, Snowflake has no single action to apply. `ERROR_ON_NONDETERMINISTIC_MERGE` defaults to `TRUE`; turning it off lets Snowflake pick an unspecified matching row in those cases. Multiple qualifying deletes without a competing update can be unambiguous. When there is **no** target match, each source row that qualifies for the insert can be inserted, so success does not prove uniqueness.

### Practice: pick the latest version per absence event

Assume one current row per event, non-null keys, and a non-null version that increases and is unique within each event. The rows represent complete changes, not increments to be added together.

```sql
WITH incoming(event_id, version_no, days) AS (
  SELECT * FROM VALUES (101, 1, 2), (101, 2, 3), (102, 1, 1)
)
SELECT event_id, version_no, days
FROM incoming
QUALIFY ROW_NUMBER() OVER (
  PARTITION BY event_id ORDER BY version_no DESC
) = 1
ORDER BY event_id;
```

`PARTITION BY` groups the rows by event. `ORDER BY` inside the window puts the newest version first in each group. `QUALIFY` keeps the row numbered 1. The output is `(101, 2, 3)` and `(102, 1, 1)`: version 2 replaces version 1 for event 101, while event 102 has only one version.

Join the prepared source to the target **on `event_id` only**. Use `WHEN MATCHED AND s.version_no > t.version_no` to update the matched row only if the change is newer. Keep the version test out of `ON`: otherwise an older version can look unmatched and be inserted. Use `WHEN NOT MATCHED` to insert a new event. Check target uniqueness separately; cleaning the source won't fix existing target duplicates.

Ranking requires ordering rows within each key and can be costly on a large batch or when one key has many rows. If versions can tie, collapse exact repeats, reject conflicting rows, or use a stable tie-breaker that the business recognizes. An aggregate can also produce one row per key when the business rule actually combines values. Taking `MAX` of several unrelated fields can build a row that never existed.

**Interview follow-up: What if the same file is retried after version 3 has arrived?** Version 2 still matches event 101, but the version check skips the update. A saved [checkpoint](merge-keys-safe-reruns.md) controls what to read next; it does not tell you which version wins.

**Key takeaway:** The key says *which row*, the version says *which wins*, and the checkpoint says *what to read next*.

## Further reading

- [Snowflake: MERGE reference](https://docs.snowflake.com/en/sql-reference/sql/merge) — documents multiple matches and why unmatched duplicates may all be inserted.
- [Using ROW_NUMBER to identify duplicates](../sql/row-number-deduplication.md) — explains how to choose a ranking rule.
