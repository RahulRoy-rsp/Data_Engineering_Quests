# How do WHERE, HAVING, GROUP BY, and window functions differ?

## Interview-ready answer

`WHERE` filters individual input rows; `GROUP BY` combines remaining rows into groups; and `HAVING` filters the resulting groups. A **window function** calculates across related rows while retaining the individual rows.

For example, a shop can use `WHERE` to keep completed orders, group by customer, and use `HAVING` to find customers whose total exceeds $100. If the shop wants to show each order *alongside* its customer's total, a window sum is more suitable. Grouping is useful for summaries; windows preserve detail but can repeat the same total on multiple rows.

## Detailed explanation

Suppose completed orders are A: $40, A: $80, and B: $20.

```sql
SELECT customer_id, SUM(amount) AS total
FROM orders
WHERE status = 'complete'
GROUP BY customer_id
HAVING SUM(amount) > 100;
```

The database first keeps completed rows, calculates A's total as $120 and B's as $20, then retains only A because $120 is greater than $100. The result has **one row** for A.

To keep the individual order rows instead:

```sql
SELECT customer_id, amount,
       SUM(amount) OVER (PARTITION BY customer_id) AS customer_total
FROM orders
WHERE status = 'complete';
```

This returns two A rows, with $120 beside each, and one B row with $20. Do not sum the repeated window totals as if they were separate sales. To filter on a window result, use a subquery or a dialect-specific feature such as Snowflake's `QUALIFY`.

### Follow the rows

An **aggregate** such as `SUM` combines values from multiple rows into one value per group. In the first query, `WHERE` removes rows before groups are formed, `GROUP BY` collects remaining rows with the same customer ID, and `HAVING` checks each aggregate group. A cancelled $500 order for A therefore contributes nothing to the $120 total. This is the logical order for understanding the result; a database optimizer may execute an equivalent plan differently.

`WHERE SUM(amount) > 100` is not the way to filter an aggregate: the row filter is evaluated before the grouped sum exists. Use `HAVING` for that condition. You can also filter a grouping column in `WHERE` when you intend to remove its rows before grouping. `SUM` ignores null amounts; a group with no non-null amounts has a null sum, which does not pass `> 100`.

A window's `OVER` clause defines the related rows; `PARTITION BY customer_id` starts a separate window for each customer, without collapsing its rows. In the second query the output is `(A, 40, 120)`, `(A, 80, 120)`, `(B, 20, 20)`. To retain only orders for customers above $100, filter in an outer query:

```sql
SELECT customer_id, amount, customer_total
FROM (
  SELECT customer_id, amount,
         SUM(amount) OVER (PARTITION BY customer_id) AS customer_total
  FROM orders
  WHERE status = 'complete'
) AS totals
WHERE customer_total > 100;
```

Both A orders remain. The window sees only completed orders because `WHERE` has already filtered its input. Adding `ORDER BY` inside `OVER` can change the window frame and produce a running total rather than the whole-customer total; specify a frame explicitly when that distinction matters. Final presentation order still requires an outer `ORDER BY`.

**Key takeaway:** `WHERE` filters rows, `HAVING` filters groups, and a window adds context without collapsing rows.

## Further reading

- [PostgreSQL tutorial: window functions](https://www.postgresql.org/docs/current/tutorial-window.html) — examples of windows versus grouped results.
