# What are slowly changing dimensions, and how do Type 1 and Type 2 differ?

## Interview-ready answer

A **slowly changing dimension** is a way to manage changes to descriptive information, such as a customer's city. **Type 1** overwrites the old value; **Type 2** adds a new version so the previous value remains available.

For example, when a customer moves from Pune to Mumbai, Type 1 keeps only Mumbai in the dimension, while Type 2 can keep both cities with effective dates. Type 1 is simpler and suits corrections where history is not needed; Type 2 enables historical reporting but needs more storage and careful date-aware matching.

## Detailed explanation

Suppose customer 17 lived in Pune until April 1 and moved to Mumbai on that date.

| Approach | Stored result | What an older report sees |
|---|---|---|
| Type 1 | Update the customer row to Mumbai | Usually Mumbai, even for a March sale |
| Type 2 | Keep a Pune version before April 1 and a Mumbai version from April 1 | Pune for the March sale, when joined to the appropriate version |

### How Type 2 works

1. The pipeline detects a meaningful city change and closes the previous version using a clearly defined end boundary.
2. It inserts a new row with a new **surrogate key**—an internal identifier for that version—and its start date.
3. When loading a sale from March, it finds the version effective on that sale date, so the sale remains associated with Pune.

Use consistent non-overlapping date intervals and decide how to handle late-arriving changes. Type 2 needs extra storage and logic; Type 1 loses the overwritten value unless history is kept elsewhere. One dimension can use different strategies for different attributes, depending on business needs.

### Trace a historical sale

A **dimension** is a table of descriptions used to analyze events: a customer dimension can contain customer ID and city, while a sales fact records purchases. “Slowly changing” describes how we manage changes to those descriptions; it does not promise the values will change on a fixed schedule.

Under Type 2, imagine these versions, with an inclusive start and exclusive end:

| Version key | Customer | City | Valid from | Valid until |
|---:|---:|---|---|---|
| 501 | 17 | Pune | 2026-01-01 | 2026-04-01 |
| 502 | 17 | Mumbai | 2026-04-01 | not yet ended |

A March 10 sale matches version 501; an April 2 sale matches version 502. Each fact can carry the appropriate version key after the load process performs a date-aware lookup. A report grouped by city then attributes each sale to the city applicable at that time. A Type 1 overwrite, by contrast, changes the existing description and generally makes both sales appear under the current city.

Agree whether dates describe when the change happened in the business or when the pipeline learned about it. Late corrections may require adjusting intervals or affected facts. Avoid overlapping validity periods, which could match one sale to two versions. Type 2 preserves detail but adds storage and processing; Type 1 can be appropriate for fixing a spelling mistake where retaining the error adds no value.

### Practice: look up a version at an exact boundary

The **business key** identifies the customer; the **version key** identifies one row in that customer's history. Joining facts to history on the business key alone can return every version for each sale. Resolve the effective version at the fact's event time before storing the version key, or make the time condition part of the join.

```sql
WITH history(customer_id, segment, valid_from, valid_to) AS (
  VALUES (42, 'Standard', DATE '2025-03-01', DATE '2025-03-10'),
         (42, 'Premium', DATE '2025-03-10', NULL::date)
)
SELECT customer_id, segment
FROM history
WHERE valid_from <= DATE '2025-03-10'
  AND (valid_to IS NULL OR DATE '2025-03-10' < valid_to);
```

PostgreSQL returns `(42, Premium)`. March 9 returns Standard; before March 1 there is no match. `BETWEEN` includes both ends and could match both versions on March 10 if both ends are finite or the open end is replaced with a future date. A current flag selects whichever row the pipeline marks as current under its policy; it does not answer a March 9 lookup. Don't use `LIMIT 1` to hide overlaps. The fixture checks every row; for a selective lookup on a persisted table, inspect a plan for a candidate index on `(customer_id, valid_from)`.

### Effective time, recording time, and periodic copies

A late correction received March 12 says a change took effect March 8. An effective-time lookup run today can reflect the correction for March 8. To reproduce what the warehouse knew on March 9, also keep when each assertion was recorded and when it was superseded. A **bitemporal** lookup filters on both intervals. This costs more storage and query logic than tracking effective time alone.

A periodic copy stores one row per key and observation date, even if nothing changed. That makes a stored observation simple to query, but a value that changes and reverts between copies may never appear. Change-based history saves repeated rows, but only tracks changes the pipeline actually captures. For month-end reporting, distinguish an exact instant from the state immediately before the next local month starts. For the latter, a version must start strictly before that boundary and end at or after it (or have no end). Compute local calendar boundaries before converting to comparable instants; a local day is not always 24 hours. Don't approximate the boundary with `23:59:59`. One cutoff across tables defines report meaning, not a shared transactional snapshot: coordinate extraction or read a stable source view separately.

### Practice: detect invalid or overlapping intervals

```sql
WITH history(customer_id, version_id, valid_from, valid_to) AS (
  VALUES (42, 1, DATE '2025-03-01', DATE '2025-03-12'),
         (42, 2, DATE '2025-03-10', NULL::date),
         (43, 3, DATE '2025-03-01', DATE '2025-03-10'),
         (43, 4, DATE '2025-03-10', NULL::date)
), ordered AS (
  SELECT *, LEAD(valid_from) OVER (
    PARTITION BY customer_id ORDER BY valid_from, version_id
  ) AS next_start
  FROM history
)
SELECT customer_id, version_id
FROM ordered
WHERE (valid_to IS NOT NULL AND valid_to <= valid_from)
   OR (next_start IS NOT NULL AND (valid_to IS NULL OR valid_to > next_start))
ORDER BY customer_id, version_id;
```

Only `(42, 1)` is flagged: its end extends past its successor's start. `LEAD` reads the next row within each customer without collapsing the history. Assume non-null starts and unique version IDs; check those separately. Sorting unordered rows typically takes O(n log n), followed by a linear pass. This flags conflicts without listing every overlapping pair. A finite end strictly before the next start flags a gap if continuity is required. A deleted customer may legitimately have no open version; don't infer deletion from absence in an incomplete extract. A late change may split an existing interval rather than adding another open row.

### Practice: compare nullable attributes before creating a version

```sql
SELECT 'Premium'::text IS DISTINCT FROM NULL::text AS changed_to_null,
       NULL::text IS DISTINCT FROM NULL::text AS same_null,
       'Standard'::text IS DISTINCT FROM 'Standard'::text AS unchanged;
```

The results are `true`, `false`, `false`. Ordinary `<>` returns unknown when either value is null. After matching by business key, compare the tracked attributes and create a version only when the agreed values change. For n matches and k fixed-cost comparisons per match, this takes O(nk) work apart from the join. If two staged rows have the same key and effective time, use a meaningful, deterministic source order or flag the conflict rather than choosing arbitrarily. See [retry-safe version writes](../fundamentals/pipeline-idempotency.md#practice-keep-version-writes-and-report-publication-consistent).

**Key takeaway:** Type 1 overwrites; Type 2 keeps versions. Effective time tells you what applied, while recording time tells you what was known.

## Further reading

- [Microsoft Learn: Slowly changing dimensions](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema#type-2-scd) — version keys and time-based lookup in a dimensional model.
- [PostgreSQL window functions](https://www.postgresql.org/docs/current/tutorial-window.html) — partitioning and ordering rows for window calculations.
- [PostgreSQL comparison predicates](https://www.postgresql.org/docs/current/functions-comparison.html) — inclusive `BETWEEN` and null-safe `IS DISTINCT FROM`.
