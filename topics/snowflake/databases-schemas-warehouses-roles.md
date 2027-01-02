# What are Snowflake databases, schemas, warehouses, and roles?

## Interview-ready answer

A Snowflake **database** contains schemas; a **schema** organizes objects such as tables and views. A virtual **warehouse** supplies compute for work such as queries and loads. A **role** groups privileges that determine what a user can access or do.

For example, a reporting role may be allowed to read `SALES.MART.ORDERS` and use an analytics warehouse. Snowflake separates storage from warehouse compute, so different compute warehouses can use the same stored data and be sized independently. That flexibility helps workload isolation, but storage and compute still have costs and access must be configured correctly.

## Detailed explanation

Think of a database and schema as the address of the data, the warehouse as the engine doing the work, and the role as the set of permissions available to the user.

### Example: reporting and loading

1. A table is stored at `SALES.MART.ORDERS`: `SALES` is the database, `MART` is the schema, and `ORDERS` is the table.
2. A scheduled load uses one virtual warehouse for compute. Analysts use another warehouse to query the same stored table, subject to their roles' permissions.
3. The team can resize or suspend a warehouse without deleting the table. Separate warehouses may reduce compute contention between workloads, although they do not eliminate every shared-service constraint.

An analyst typically needs suitable privileges on the data objects and permission to use the relevant warehouse. Different warehouse sizes and running times affect compute charges; stored data has its own charges. Exact behavior and pricing depend on the account and service features.

### Follow a query from name to result

A **table** stores rows and columns; a **view** is a named query that presents data. The three-part name `SALES.MART.ORDERS` tells Snowflake which database, schema and object to look up. It is a namespace, not the name of the machine that runs the query. A session can have current database and schema settings, making shorter names possible, but fully qualified names make the intended object clear.

A **virtual warehouse** is a configurable set of compute resources. When an analyst runs a query, an available warehouse supplies the compute to read and process the data, and Snowflake returns the result. A loading warehouse and an analytics warehouse can independently process the same stored table; resizing or suspending either does not remove the stored data. Separate warehouses can reduce contention for their own compute, but do not guarantee that every other service or workload bottleneck disappears.

### Permissions and practical choices

A **privilege** grants an operation on an object; a **role** collects privileges and can inherit privileges through a role hierarchy. For a straightforward table query, an appropriately granted role typically needs `USAGE` on the warehouse, database and schema and `SELECT` on the table. For example, an administrator might grant those privileges to a reporting role and grant that role to an analyst. Exact effective access also depends on the active roles, hierarchy, and policies; being able to name a table is not the same as permission to read it.

Use separate warehouses when workload isolation or independent sizing justifies their cost; sharing a warehouse can be simpler and cheaper for modest workloads but may cause queueing when concurrency grows. Suspension helps avoid idle compute charges, while resuming takes time and may involve minimum billing; storage is billed separately. Grant the least access needed, and confirm actual account-specific billing and settings rather than assuming a warehouse is free because it is not executing a query.

**Key takeaway:** A database and schema say where the table lives, a warehouse runs the work, and a role grants permission.

## Further reading

- [Snowflake: Virtual warehouses](https://docs.snowflake.com/en/user-guide/warehouses-overview) — compute, sizing, and warehouse operations.
