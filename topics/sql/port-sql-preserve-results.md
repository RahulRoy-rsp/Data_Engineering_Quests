# How do you port a SQL query without changing its results?

## Interview-ready answer

A SQL port is correct when it preserves which rows qualify, how often each row appears, and what values those rows contain. Running without errors is only the first check. For example, a January filter ending at midnight on January 31 can quietly drop an asset recorded that evening. I would use an inclusive January 1 bound and an exclusive February 1 bound in the agreed time zone, then compare both versions on the same fixed input. Counts are a cheap first check, but comparing keys and values catches errors that cancel each other out. I would check the new query's performance separately.

## Detailed explanation

A SQL dialect is an engine's version of SQL. Moving a query between dialects may require changing functions or casts, but the business rule should stay the same unless a change is explicitly approved. Start by writing down the rule, the output columns and types, and the **grain**: what one output row represents.

### Practice: port a January activity filter

An asset qualifies if it has an activity timestamp in January 2025. The reporting calendar uses Coordinated Universal Time (UTC). Bind typed values appropriate to each engine and to how `activity_at` is stored; `:start_at` and `:end_at` below are placeholders, not portable parameter syntax.

```sql
WHERE activity_at >= :start_at  -- 2025-01-01 00:00:00 UTC
  AND activity_at <  :end_at    -- 2025-02-01 00:00:00 UTC
```

| Fixture timestamp (UTC) | Qualifies? | Why |
|---|---|---|
| Dec 31, 23:59 | No | Before the start |
| Jan 1, 00:00 | Yes | The lower bound is inclusive |
| Jan 31, 23:40 | Yes | Still before the next month |
| Feb 1, 00:00 | No | The upper bound is exclusive |
| `NULL` | No | A missing timestamp does not satisfy the filter |

This range does not depend on the last representable fraction of a second. If the rule uses a local calendar instead, calculate both midnights in that calendar's time zone before comparing instants. If the rule means that an *active period overlaps January*, rather than an activity event occurring in January, it needs a different predicate and fixture.

### Check rows before checking speed

1. **Fix the inputs.** Run both queries on the same snapshot or versioned extracts for all five jurisdiction slices, with the same cutoff and parameters. Include fixtures with missing values, boundary timestamps, overlapping keys, and values that exercise casts or rounding.
2. **Check overlap at the intended grain.** If North and South both report asset 17, `UNION ALL` retains both reports. `UNION` removes duplicate rows across all projected columns; it still retains `(North, 17)` and `(South, 17)`. If the contract is one row per global asset, use a reliable global identity and a documented rule for resolving overlaps. Don't rely on `UNION` to choose the winning row.
3. **Compare outputs.** Check counts per jurisdiction, missing and unexpected keys in both directions, how many times each key appears, and values for matching keys. If repeated keys are valid, compare at a finer grain or compare the counts of each complete normalized row. Compare nulls explicitly and agree on precision and permitted differences before testing. See [source-to-target reconciliation](../data-reliability/source-target-reconciliation.md) for worked comparisons.
4. **Measure on representative data.** Check the actual engine version, execution plan, and bytes or rows scanned and transferred. A connector may support **filter pushdown**, which applies a filter at the source rather than bringing back rows to discard later. Support depends on the connector and the expression; a filter written in SQL is not proof it ran at the source. Check source load too: lower transfer does not necessarily mean lower total cost.

**Interview follow-up: How can both reports have 100 rows and still disagree?** The port can drop one qualifying asset and add one that should not qualify. Even if the keys match, a changed join or calculation can change duplicate counts or values.

**Key takeaway:** Syntax tells you the query can run. Compare which rows appear, how often, and with what values to check that it means the same thing.

## Further reading

- [Athena engine version 3](https://docs.aws.amazon.com/athena/latest/ug/engine-versions-reference-0003.html) — examples of SQL, data type, and timestamp behavior changing between engine versions.
- [Athena SQL considerations and limitations](https://docs.aws.amazon.com/athena/latest/ug/other-notable-limitations.html) — engine-specific SQL and connector restrictions to check before assuming portability.
