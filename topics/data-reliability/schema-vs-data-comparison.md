# How do schema comparison and data comparison differ?

## Interview-ready answer

A schema describes the structure and rules of a database, such as tables, column types, and constraints; data is the actual rows stored under that structure. Schema comparison might reveal that the target's `amount` column has lower precision, while data comparison can reveal that order 7 has the wrong amount even when both schemas match. Compare both, because compatible-looking structures do not prove equal values. Metadata comparisons are usually cheaper than scanning all rows, but permissions and database-specific features can hide or complicate differences.

## Detailed explanation

A **table** contains rows, each made of fields called columns. A **constraint** is a database rule, such as a primary key requiring a unique, non-null identifier. A **source** supplies data; a **target** is the copy or transformed result. Decide which differences are allowed before comparing: a curated target can intentionally rename fields or contain fewer rows.

Suppose source `orders` has `order_id integer` and `amount numeric(12,2)`, with a primary key on `order_id`. Target `orders` has the same columns but `amount numeric(8,2)` and no primary key. Even if both currently contain `(1, 10.00)`, a schema comparison should flag precision and constraint differences: larger future amounts may not fit and duplicate IDs may be allowed. Conversely, if both schemas match but source amount is 10 and target amount is 15, schema comparison alone will not detect the data mismatch.

1. Inventory table and view names in the intended schemas on each system. Normalize only documented naming differences and distinguish missing objects from insufficient permissions.
2. Compare columns by table and name: type, length, numeric precision and scale, nullability, defaults, and optionally ordinal position. Compare primary, foreign, unique, and check constraints by their definitions, not just names. Include indexes, generated columns, partitions, and vendor-specific properties when relevant; an index is not necessarily a constraint.
3. For PostgreSQL, query `information_schema.tables`, `columns`, and relevant constraint views on each database with appropriately equivalent permissions. Supplement with `pg_catalog` for PostgreSQL-specific features and definitions. A metadata row omitted because the account cannot see it does not prove the object is absent. Different database engines encode types and defaults differently; map semantic equivalences and document intentional differences.
4. Save versioned inventories from the same logical release or boundary, compare them, then separately compare row keys, multiplicities, nulls, and values at an aligned data snapshot. See [source-to-target reconciliation](source-target-reconciliation.md).

For a starting column inventory, run the same query on each PostgreSQL database:

```sql
SELECT table_schema, table_name, column_name, ordinal_position,
       data_type, udt_schema, udt_name, is_nullable, column_default,
       numeric_precision, numeric_scale, character_maximum_length
FROM information_schema.columns
WHERE table_schema = 'app'
ORDER BY table_name, ordinal_position;
```

A result with `numeric_precision=12` in one database and `8` in the other prompts a review. This query alone does not compare constraints, all type modifiers, collations, or PostgreSQL-specific objects, and type representation can vary. Inventory those separately; test migration and application compatibility rather than assuming identical text means identical behavior.

**Key takeaway:** Compare the database rules and the records separately. Matching column definitions and counts do not prove matching values.

## Further reading

- [PostgreSQL information schema](https://www.postgresql.org/docs/current/information-schema.html) — standardized metadata views, visibility, and limitations.
- [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) — primary, foreign, unique, and other database rules.
