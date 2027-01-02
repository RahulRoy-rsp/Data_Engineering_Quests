# What are fact tables and dimension tables, and how do you choose fact grain?

## Interview-ready answer

A **fact table** records events or measurements, such as sales quantities and amounts. A **dimension table** describes the context used to analyze those facts, such as product, customer, or date. The **grain** is a precise statement of what one fact row represents.

For example, choose “one row per item on an order” before designing a sales table. Then two products on one order produce two fact rows, each with its own line amount. This allows product-level analysis, but more detailed grain means more rows to store and manage. Choosing the grain first also helps prevent double-counting.

## Detailed explanation

Imagine order 101 contains two items:

| Order | Product | Quantity | Line amount |
|---|---|---:|---:|
| 101 | Notebook | 2 | $20 |
| 101 | Pen | 1 | $5 |

Here the sales fact grain is **one row per order line**. The fact table stores the measures—quantity and line amount—and keys linking to descriptive dimensions. The product dimension might say that notebooks belong to the stationery category; a date dimension can describe the day and month.

To choose a grain:

1. Ask which business questions must be answered. Product-level sales require at least product-level detail.
2. State one row in plain language, such as “one purchased product line on one order,” and confirm the source can provide it reliably.
3. Add only measures that make sense at that grain. The two line amounts sum to $25. If the $25 order total were repeated on both lines and summed, it would incorrectly become $50.

A finer grain offers flexibility but increases storage and may expose sensitive detail. A monthly total is smaller, but it cannot recover which products were bought in each order. See [dimensional modeling](dimensional-modeling.md) for the broader context.

### See how the tables connect

A **key** is a value used to identify or link rows. For this example, the product dimension could map product key `P1` to “Notebook / Stationery” and `P2` to “Pen / Stationery.” The sales fact rows hold `P1, quantity 2, $20` and `P2, quantity 1, $5`. A **join** matches each product key in the fact to its dimension row; grouping the two matching rows by category yields stationery sales of $25.

The grain describes the real event, not merely a list of columns. If an order can include the same product on two separate lines, “one row per order and product” may be too coarse; an order-line identifier may also be needed. Decide whether cancellations, returns, and discounts are separate events or attributes so totals mean what the business expects.

Not every measure can be summed across every dimension. Daily inventory balances are snapshots: adding Monday's 10 items to Tuesday's 10 does not mean 20 items were in stock on Tuesday. Choose an appropriate aggregation, such as the latest day's balance. A well-defined grain and clear measure definitions make those mistakes easier to spot.

**Key takeaway:** Say “one row per …” before choosing measures or join keys.

## Further reading

- [Microsoft Learn: Star schema and fact table grain](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema) — examples of dimensions, facts, and granularity.
