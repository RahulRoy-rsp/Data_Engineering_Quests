# How can many-to-many relationships and joins affect row counts and aggregated metrics?

## Interview-ready answer

A join can create multiple output rows for one input row when there are multiple matches. If a value is repeated across those rows and then summed, a report can overstate the result. A **many-to-many** relationship is a common source of this effect.

For example, an order worth $100 associated with two marketing tags appears twice after joining to the tags. Summing the joined amount gives $200, even though the actual order total is $100. Check each table's grain and decide whether to report overlapping totals, aggregate separately, or use a documented allocation rule.

## Detailed explanation

Consider a shop that labels order A with two tags:

| Order | Actual amount | Tag |
|---|---:|---|
| A | $100 | online |
| A | $100 | promotion |

The original orders table contains **one** $100 order. An order-to-tag table contains two associations. After the join, there are two rows: useful for listing tags, but a naive sum of `amount` is $200.

### How to handle it

1. State the grain of each input: one row per order versus one row per order–tag association.
2. Decide the business question. “How many unique orders?” can use a distinct order count. “Revenue associated with each tag?” may intentionally show $100 for each tag, but those tag totals overlap and must not be added together.
3. If the business requires totals that add up, agree on an allocation—for example, $50 to each tag for this order—and document it. For an overall total, aggregate from the order-grain table instead.

A bridge table represents the relationship but does not automatically eliminate double-counting. `DISTINCT` is not a universal fix either: two different orders can legitimately have the same amount.

### Why the extra rows appear

A **join** combines rows when their matching values satisfy a condition. **Grain** means what one row represents. The orders table may have one row per order; a bridge table may have one row per order–tag relationship. A many-to-many relationship means one order can have multiple tags, and the same tag can apply to multiple orders.

Suppose order A is $100 and has both `online` and `promotion`, while order B is $40 and has only `online`. The original total is $140. The joined rows are A/online/$100, A/promotion/$100, and B/online/$40; summing all joined amounts gives the wrong overall total of $240. The online tag's associated revenue is $140 and the promotion tag's is $100, but those totals overlap because order A appears in both.

For a simple order total, sum the order table before introducing tags, or use an existence condition when you only need to filter for a tag. If reports require tag totals that add to the overall total, agree on an allocation rule first: splitting A equally gives $50 per tag, so online becomes $90 and promotion $50. Equal allocation is only one possible business rule, not an automatic truth.

A join can also fan out without a true many-to-many business relationship. One 3-day absence joined by employee ID to two historical employee dimension rows produces 6 reported days. If both versions are intentional, match the absence to the [dimension version in effect](slowly-changing-dimensions.md), or store that version’s key in the fact.

Do not use `SUM(DISTINCT amount)` as a general repair. If two separate orders both cost $100, it counts that dollar value once rather than counting two orders. Validate keys and row counts at each step and compare the resulting totals with a known small example.

**Key takeaway:** A correct `SUM` can still give the wrong answer if the join changed what one row represents.

## Further reading

- [Microsoft Learn: Star schema and factless bridge tables](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema) — many-to-many dimensions and bridging tables.
