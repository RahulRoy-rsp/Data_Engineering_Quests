# How does dimensional modeling relate to data modeling, and when is it useful?

## Interview-ready answer

**Data modeling** is the broad activity of organizing data and its relationships. **Dimensional modeling** is one approach designed especially for analysis: it separates measurable events, called facts, from the descriptive context used to explore them, called dimensions.

For example, a shop can store each sale's amount in a sales fact table and describe its product, customer, and date in dimensions. This makes questions such as “revenue by product category each month” easier to understand. It is helpful for reporting, but historical changes and complex relationships still need careful design.

## Detailed explanation

A business might use one model to run its checkout application and another to support reporting. The reporting model can be dimensional because analysts often want to **measure** something and then slice it by different descriptions.

### Example: a shop's sales report

1. Choose an event and its detail level: one row for each item on an order. This is called the **grain**.
2. Store measurable values such as quantity and line amount in a sales fact table.
3. Link each fact row to dimensions describing the product, customer, and date.
4. To answer “How much did we sell by category in March?”, filter the date dimension to March, group by product category, and sum the relevant line amounts.

The benefit is a vocabulary that report authors can follow. The costs include maintaining dimensions, agreeing on metric definitions, and deciding how to represent changes over time. A dimensional model is not automatically the best structure for an operational checkout application or every exploratory analysis. For the row-level choices, see [facts, dimensions, and grain](facts-dimensions-grain.md).

### Follow a simple sale from source to report

A **table** is a collection of rows and columns. A **fact** is a measurable business event or observation; a **dimension** describes a person, product, time, or other context. The **grain** says precisely what one fact row represents. These terms describe roles in an analytical model, not simply whether a table contains numbers or text.

Suppose a shop sells two notebooks for $10 each and one pen for $5 on the same order. At one row per order line, the sales fact holds two rows: notebook/$20 and pen/$5. The product dimension says both items belong to the stationery category, while the date dimension says the sale occurred in March. A report joins the facts to those descriptions, filters to March, and sums $20 + $5 = **$25 for stationery**.

Why separate these pieces? The same product description can help explain many sales, while sales amounts can be grouped by product, date, or customer without inventing a separate total for every possible combination. But the design must choose whether a changed product category affects old reports or only future sales. It also needs consistent definitions for returns and discounts. For checkout itself, an operational model optimized for safely recording individual transactions may be more appropriate; dimensional modeling serves a different question.

**Key takeaway:** Put events in facts and the labels people group and filter by in dimensions.

## Further reading

- [Microsoft Learn: Dimensional modeling](https://learn.microsoft.com/en-us/fabric/data-warehouse/dimensional-modeling-overview) — an introduction to facts, dimensions, and analytical workloads.
