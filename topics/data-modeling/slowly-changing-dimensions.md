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

**Key takeaway:** Type 1 shows the latest attribute; Type 2 shows the attribute that was true at the time.

## Further reading

- [Microsoft Learn: Slowly changing dimensions](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema) — examples of Type 1 and Type 2 in a dimensional model.
