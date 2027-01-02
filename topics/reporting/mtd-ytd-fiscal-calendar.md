# How do you calculate MTD and YTD, including on a fiscal calendar?

## Interview-ready answer

Month-to-date (MTD) means from the start of the current month through the reporting date. Year-to-date (YTD) means from the start of the reporting year through that same date. For an April 10 report, a 3-day April absence counts in both; a 2-day January absence counts in calendar YTD but not in fiscal YTD if the business year starts April 1. I'd agree on the event date, cutoff, and calendar before writing the calculation. Using a date table takes setup, but it keeps every report on the same calendar, especially when business periods don't match calendar months.

## Detailed explanation

Suppose an absence table has one row per event. The metric adds days using the event date; this example does not split an event across dates. The cutoff is April 10, inclusive.

| Event date | Days | Calendar MTD | Calendar YTD | Fiscal YTD (April 1 start) |
|---|---:|---|---|---|
| Jan 5 | 2 | No | Yes | No |
| Apr 8 | 3 | Yes | Yes | Yes |
| Apr 12 | 4 | No | No | No |
| **Total** | | **3** | **5** | **3** |

1. Decide how the report gets its cutoff: a user-selected date, a period end, or the latest complete business date. For timestamps, convert to the agreed business time zone and end the range just before the next local day starts (use an exclusive upper bound).
2. Look up the cutoff in a date table with one row per day. Read the month and year start dates from that table. In a fiscal calendar, store fiscal year and period starts explicitly; a calendar with four- and five-week periods may change MTD as well as YTD.
3. Filter the intended fact date from the period start through the cutoff. Keep other filters such as department. Then calculate the measure over those rows. April 12 is outside all three ranges, even if the record is already loaded.

**Interview follow-up: Can I add monthly values to get YTD?** Only for a measure that adds across those non-overlapping periods and only through the same cutoff. For example, an employee absent in January and April counts once in a YTD distinct-person measure, not twice. An end-of-month balance also shouldn't be summed across months to obtain a year-end balance.

**Key takeaway:** Pick the date field, cutoff, and calendar first. Then recalculate the measure over that date range.

## Further reading

- [Microsoft Learn: `DATESYTD`](https://learn.microsoft.com/en-us/dax/datesytd-function-dax) — shows calendar and fiscal year-to-date calculations in Power BI.
- [Dimensions, measures, and filter context](dimensions-measures-filter-context.md) — explains which facts a report measure evaluates.
