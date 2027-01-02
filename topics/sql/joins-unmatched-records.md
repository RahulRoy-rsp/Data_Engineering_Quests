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

**Key takeaway:** Choose a join by which unmatched rows must survive, then check how many matches each row can have.

## Further reading

- [PostgreSQL tutorial: joins between tables](https://www.postgresql.org/docs/current/tutorial-join.html) — worked SQL join examples.
