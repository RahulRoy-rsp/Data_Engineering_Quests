# What is the difference between a star schema and a snowflake schema?

## Interview-ready answer

In a **star schema**, a central fact table links directly to relatively broad dimension tables. In a **snowflake schema**, one or more dimensions are split into additional related tables. For example, a star can keep a product and its category in one product dimension, while a snowflake can place categories in a separate table.

Stars are often easier for people to query because they involve fewer relationships. Snowflaking can reduce repeated descriptive data and help maintain shared hierarchies, but it adds joins and complexity. Actual performance depends on the database and workload.

## Detailed explanation

Suppose a report needs sales by product category:

- **Star:** `sales_fact → product_dim`. The product row contains both `product_name` and `category_name`.
- **Snowflake:** `sales_fact → product_dim → category_dim`. The product row stores a category key, and the separate category table stores the category name.

For example, ten stationery products may repeat the word “Stationery” in a star's product dimension. In the snowflake design, those products can point to one stationery category record. That can centralize category maintenance, but a report author must understand and join another table to reach the category.

Choose the design based on readability, consistency, maintenance, and measured query performance. A star is not always faster and a snowflake is not always better normalized for every requirement. The **snowflake schema** is a modeling pattern; it is different from the **Snowflake** data platform.

### A tiny example of both layouts

A **fact table** records measurements, such as sales amount; a **dimension** supplies descriptions, such as product name. A **key** links one table row to another. A **join** follows those matching keys so a query can combine information.

In a star, the product dimension might have `(P1, Notebook, Stationery)` and `(P2, Pen, Stationery)`. The sales fact has `(P1, $20)` and `(P2, $5)`. Join each sale to its product, group by category, and the report returns Stationery = $25.

In a snowflake, product rows instead contain `(P1, Notebook, C1)` and `(P2, Pen, C1)`, and a separate category table maps `C1` to Stationery. The same $25 result requires following the product key and then the category key. If the label changes, maintaining a shared category row can avoid editing many product rows, although the team must still define how that change affects historical reports.

A star trades some repetition for a simpler path through the data. A snowflake trades an extra relationship and join for a more separated hierarchy. Neither guarantees a particular runtime: compare actual workloads, platform optimizations, and maintenance needs.

**Key takeaway:** A star puts descriptive levels in wider dimensions; snowflaking splits those levels into related tables.

## Further reading

- [Microsoft Learn: Star schema and snowflake dimensions](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema) — visual examples and design trade-offs.
