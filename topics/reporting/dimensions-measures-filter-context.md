# What are dimensions, measures, and filter context in reporting, and why does grain matter?

## Interview-ready answer

A dimension is what I group or filter by, such as department or date. A measure is the calculation I want to see, such as total absence days. Filter context is the set of filters in force when a report calculates a value. If I select April and look at the Sales row, the measure should use April absences for Sales. But first I need to know the grain—what one row represents. One row per absence lets me count events and add their days; one row per department per month saves space but can't tell me who was absent.

## Detailed explanation

Consider a table at **one row per absence event**. Its rows contain an event ID, date, department key, and number of absence days. A date dimension supplies months, and a department dimension supplies department names. A measure can sum the days for whichever facts remain after filters flow through those relationships.

| Event | Date | Department | Days |
|---|---|---|---:|
| 101 | April 8 | Sales | 3 |
| 102 | April 9 | Support | 1 |
| 103 | March 30 | Sales | 2 |

1. Without filters, total absence days is `3 + 1 + 2 = 6`.
2. Selecting April excludes event 103, so the April total is `3 + 1 = 4`.
3. The Sales row in the April report adds a department filter. Only event 101 remains, so the same measure returns `3`.

A measure can be more than a sum. A distinct-person count must count unique people in the entire filter context; adding distinct counts across groups can count the same person more than once. A monthly rollup speeds up common summaries but can't answer finer-grained questions unless it retains the needed detail. Check relationship keys too: if a 3-day event joins to two employee history rows, a downstream sum can report 6. [Match a historical fact to the dimension version in effect](../data-modeling/slowly-changing-dimensions.md), not to every version of the person.

**Key takeaway:** Dimensions tell you *for whom or when*; the measure tells you *what to calculate*; grain tells you *what each input row means*.

## Further reading

- [Microsoft Learn: Star schema and Power BI](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema) — explains measures, filtering relationships, and consistent fact grain.
- [Join fanout and inflated metrics](../data-modeling/many-to-many-join-fanout.md) — shows how a join can change the meaning of a total.
