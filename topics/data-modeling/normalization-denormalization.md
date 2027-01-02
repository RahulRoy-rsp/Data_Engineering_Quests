# What are normalization and denormalization, and why use denormalization in analytics?

## Interview-ready answer

**Normalization** organizes data to reduce unnecessary repetition, often by storing related information in separate tables. **Denormalization** deliberately combines or repeats some information to make common reads simpler.

For example, an order might store a customer ID and look up the customer's region in a customer table. A reporting table may also store region beside each order so analysts can group sales more easily. The reporting design can simplify queries, but repeated values require consistent updates and can consume more storage.

## Detailed explanation

Imagine customer 17 places three orders while living in the North region.

- In a normalized operational design, the customer table holds `17 → North`; each order stores customer ID 17. Correcting the customer's name may require changing one customer row rather than three order rows.
- In a denormalized reporting design, each order row may also contain `North`. A query can group sales by region directly without looking up the customer for every report.

The second design creates an important business question: does region mean the customer's **current** region, or the region **when the order occurred**? If the customer later moves South, simply overwriting all three orders may rewrite history. Historical modeling rules must be explicit; see [slowly changing dimensions](slowly-changing-dimensions.md).

Normalization can make writes and consistency easier, but may require more joins. Denormalization can make a common read easier, but does not guarantee faster queries on every engine and can introduce duplicated or inconsistent values.

### Follow the same customer through a change

A **table** holds related records, and a **join** combines matching records from different tables. In a normalized example, the customer table has `(17, Sam, North)` and the orders table has `(101, 17, $20)` and `(102, 17, $30)`. A report joins customer 17 to each order and calculates North sales as $20 + $30 = $50.

If Sam's name is corrected in the customer table, both joined orders show the corrected name without changing each order. By contrast, a flat reporting table might copy the name and region into each order row. That can be convenient to read, but if only one copied name is updated, the rows disagree—an **update anomaly**.

Some repetition is intentional: a sales record may need to preserve the region as it was on the sale date, not the customer's current region. That is a business history decision rather than a simple “always normalize” rule. Design and measure against the workload: a system with heavy updates has different priorities from a reporting dataset read many times. Normalize to control unwanted redundancy; denormalize selectively when the read and maintenance trade-offs are understood.

**Key takeaway:** Normalize to maintain a shared value in one place; denormalize when easier reads justify managing copies.

## Further reading

- [Microsoft Learn: Normalization and denormalization in star schemas](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema) — examples and modeling considerations.
