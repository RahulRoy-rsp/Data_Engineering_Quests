# How do INNER, LEFT, RIGHT, and FULL OUTER joins differ, and how can you find unmatched records?

## Interview-ready answer

A **join** combines rows from two tables using a matching condition. An `INNER JOIN` returns matching pairs; a `LEFT JOIN` also keeps unmatched left rows; a `RIGHT JOIN` also keeps unmatched right rows; and a `FULL OUTER JOIN` keeps unmatched rows from both sides.

For example, when joining customers to orders, a left join retains a customer who has never ordered, with nulls in the order columns. You can find those customers by filtering for a null order key that cannot be null in a real order. Remember that a customer with three matching orders produces three joined rows, so joins can change row counts.

## Detailed explanation

Imagine customers **A** and **B**, and two orders: one belonging to A and another with customer ID **C**, which has no customer record.

| Join | Result conceptually |
|---|---|
| INNER | A with A's order |
| LEFT, customers on left | A with its order; B with no order |
| RIGHT, orders on right | A with its order; C's order with no customer |
| FULL OUTER | A's match, B without an order, and C's unmatched order |

To find customers without orders:

```sql
SELECT c.customer_id
FROM customers AS c
LEFT JOIN orders AS o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

The filter works when a matched `order_id` cannot itself be null. It returns B in this example. `NOT EXISTS` is another clear way to express “no matching order.” Be careful with filters: putting a condition on `o` in the `WHERE` clause can remove null-extended rows and unintentionally undo the left join's purpose. Always inspect matching keys and expected row counts.

### How matching changes the result

A **key** is a value used to identify or relate records; here `customer_id` relates an order to a customer. The `ON` condition is tested for pairs of rows, and only pairs for which it is true match. If A has two orders, the join produces two A/order pairs: a join does not automatically return one row per customer. If the customer table also has duplicate A keys, each A customer row can match both orders. Check the intended **grain**, or what one result row represents, before counting or summing.

An outer join represents a missing side with `NULL`, SQL's marker for an unknown or absent value. For the example, the left join produces `(A, A's order)` and `(B, NULL)`; the full join additionally produces `(NULL, C's order)`. A `NULL` join key does not match another `NULL` using ordinary `=` because that comparison is unknown, not true.

The same unmatched-customer question can be expressed without depending on a non-null order ID:

```sql
SELECT c.customer_id
FROM customers AS c
WHERE NOT EXISTS (
  SELECT 1 FROM orders AS o
  WHERE o.customer_id = c.customer_id
);
```

`NOT EXISTS` asks whether the correlated subquery finds *any* order for each customer; it returns B. For a customer with a null key, ordinary equality finds no match, so decide whether such records should be reported separately. Avoid assuming `NOT IN` is interchangeable: a `NULL` in its result set can make comparisons unknown and unexpectedly exclude rows.

### Filtering the optional side

To retain every customer while matching only completed orders, put `o.status = 'complete'` in the `ON` condition. Moving that condition into `WHERE` removes null-extended customers, since `NULL = 'complete'` is not true. Conversely, put it in `WHERE` when you deliberately want only customers with a completed order. Choose the condition based on the question, not just join syntax.

### Practice: calculate a charge without changing the asset grain

North and South each have an asset numbered 1. The rate belongs to the pair `(jurisdiction, asset_id)`, not to the number alone. Assume at most one eligible rate row per pair. Keep both assets, and calculate the charge as units times rate when the rate is known.

```sql
WITH assets(jurisdiction, asset_id, units) AS (
  VALUES ('North', 1, 10), ('South', 1, 20)
), rates(jurisdiction, asset_id, rate) AS (
  VALUES ('North', 1, 3)
)
SELECT a.jurisdiction, a.asset_id, a.units * r.rate AS charge
FROM assets AS a
LEFT JOIN rates AS r
  ON a.jurisdiction = r.jurisdiction AND a.asset_id = r.asset_id
ORDER BY a.jurisdiction, a.asset_id;
```

North returns `(North, 1, 30)` and South returns `(South, 1, NULL)`. Joining on `asset_id` alone would incorrectly charge South 60. A second eligible North rate would create a second North result. If rates change over time, include the asset's record date in the match condition and check that validity periods cannot produce two eligible rates. Don't use `DISTINCT` to hide conflicting matches.

**Interview follow-up: How can you tell a missing rate row from a matched row whose rate is null?** Both yield a null charge. Check a right-hand column that cannot be null on a match, such as `r.asset_id` in this equality join. A known zero rate is different: it produces zero for a known quantity.

**Performance:** A hash join typically builds a lookup from one input and probes it with the other. For an equality join with a well-behaved hash and enough memory, this can take roughly O(n + m) work before emitting results or sorting, where n and m are the input sizes. An index can be better for a small set of lookups. In a distributed join, workers may have to move rows between machines (a **shuffle**) to bring matching keys together. Check the actual plan; none of these choices fixes duplicate matches.

**Key takeaway:** Choose a join by which unmatched rows must survive, then check how many matches each row can have.

## Further reading

- [PostgreSQL table expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html) — matching conditions and the difference between `ON` and `WHERE`.
- [PostgreSQL tutorial: joins between tables](https://www.postgresql.org/docs/current/tutorial-join.html) — worked SQL join examples.
