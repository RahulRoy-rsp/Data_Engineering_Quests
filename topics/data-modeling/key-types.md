# What are primary, foreign, natural, and surrogate keys?

## Interview-ready answer

A **primary key** identifies a row in its table. A **foreign key** links a row to a key in another table. A **natural key** is an identifier with business meaning; a **surrogate key** is an artificial identifier created for the data system.

For example, a customer table might use a generated customer ID as its primary key, and an order stores that ID as a foreign key. The shop’s existing account number could be a natural key if it reliably identifies the customer. Natural keys are meaningful but may change; surrogate keys provide stable internal references but need mapping and duplicate checks.

## Detailed explanation

Imagine these two tables:

| customers.customer_id | name |
|---|---|
| 17 | Sam |

| orders.order_id | customer_id |
|---|---:|
| 101 | 17 |

- `customers.customer_id` is the **primary key** for the customer row: it should uniquely identify that row and not be null.
- `orders.customer_id` is a **foreign key** pointing to the customer. Whether and how the database enforces such constraints depends on the platform.
- A business-issued account number is a **natural key** if it identifies the customer in that domain.
- The generated number `17` is a **surrogate key** if it has no business meaning and exists to identify the row internally.

These categories are not mutually exclusive: a primary key may be natural or surrogate, and a key can contain multiple columns. Email is often a poor stable identifier because it can change or be shared. A surrogate key helps with changes but does not, by itself, prevent two rows from representing the same real customer.

### Why identifiers matter in practice

A **row** represents one record, such as a customer; a **table** collects related rows. Two customers can both be named Sam, so a name alone is not a reliable identifier. If customer 17 changes their name, orders linked to 17 can still refer to the correct customer without changing every order's customer reference.

A primary key is the chosen unique, non-null identifier for rows of its table. It can be **composite**: for an order-line table, `(order_id, line_number)` can identify a row when neither value alone is enough. A foreign key expresses a relationship to a referenced key; if the system enforces it, it can prevent an order from referring to a nonexistent customer. Platform and table type matter: some analytical systems do not enforce every declared constraint.

A natural key and surrogate key answer a different question: where does the identifier come from? A shop's assigned account number may be natural; a generated internal number is surrogate. Before picking a natural key, check whether it can change, be reused, or be missing. Before picking a surrogate, decide how to recognize the same real entity arriving twice. A nullable foreign key may intentionally represent an unknown or optional relationship, depending on database rules and business requirements.

**Key takeaway:** Primary and foreign describe what a key does; natural and surrogate describe where it comes from.

## Further reading

- [PostgreSQL: Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) — primary and foreign keys, uniqueness, and null behavior in PostgreSQL.
