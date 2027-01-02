# What is a data warehouse, and how does it differ from an OLTP database?

## Interview-ready answer

A **transactional database**, also called an online transaction processing (OLTP) database, supports the day-to-day actions of an application: creating an order, updating inventory, or recording a payment. A **data warehouse** brings data together for analysis, often keeping history so people can compare results over time.

For example, an online shop uses its transactional database to confirm one customer's order immediately. It can load those orders into a warehouse to answer, “How did monthly sales change across regions over the last two years?” Keeping these workloads separate can protect the checkout experience, but the warehouse may lag behind the live system and requires another pipeline to maintain.

## Detailed explanation

Think of the transactional database as the shop's **working counter** and the warehouse as its **reporting room**. They serve different questions:

| | Transactional database (OLTP) | Data warehouse |
|---|---|---|
| Typical question | Did order 104 get paid? | Which products sold best last quarter? |
| Usual work | Many small inserts, updates, and lookups | Reading and summarizing large amounts of data |
| Typical data | Operational records needed by the application | Integrated, often historical data shaped for analysis |

### Walk through an example

1. A customer buys two notebooks. The order system records the order and reduces available inventory in a transaction—a group of changes that should succeed or fail together.
2. A pipeline later copies permitted order data, along with product and store information, into the warehouse.
3. An analyst groups the warehouse records by month and product. They can compare notebook sales across stores without asking the checkout database to run a large report during a busy sale.

The warehouse answer is only as current as its latest successful load. In exchange for easier, less disruptive analysis, the team must manage ingestion, quality checks, access controls, and potentially two copies of data. These are common workload patterns, not hard product boundaries: some systems can support both transactional and analytical workloads.

### What changes between the two workloads?

**OLTP** means online transaction processing: the application records current business actions while customers and staff are using it. A transaction can group an order insert and an inventory update so both database changes commit (become permanent) together or neither does. If a separate payment service is involved, however, its action is not automatically covered by that database transaction.

A warehouse supports **analytics**: looking across many records to answer a broader question. It commonly combines data from multiple sources and retains snapshots or change history; history is not automatic merely because a database is called a warehouse. A report might read millions of order lines but only their date, region, and amount. Warehouses often use column-oriented storage or other optimizations for such scans; OLTP systems often use indexes to find a small set of rows quickly. These are typical choices, not universal rules.

For a concrete comparison, suppose the operational system has orders `(101, East, $20)` and `(102, West, $15)`. Looking up order 101 answers one checkout question. After the permitted rows are copied and validated in the warehouse, grouping by region yields East $20 and West $15; later loads can add other dates and stores. A late or corrected order changes the result only after the warehouse receives and processes that change.

### Choosing and interpreting the result

- Choose an operational database for an application that must reliably record and retrieve individual changes with low response time. Choose a warehouse when repeated cross-source, historical analysis justifies separate analytical storage and processing.
- Separation reduces competition for resources, but introduces costs, data access responsibilities, and **freshness lag**: the delay between a source change and its appearance in the report. Agree on an acceptable delay and monitor it.
- Do not assume an OLTP database cannot run reports or that a warehouse cannot update rows. Small reports, read replicas, and hybrid systems can be appropriate; test the actual workload. Define a consistent sales rule and protect customer data in every copy.

**Key takeaway:** Run the business in the transactional database; study the business in the warehouse.

## Further reading

- [Microsoft Learn: Online transaction processing](https://learn.microsoft.com/en-us/azure/architecture/data-guide/relational-data/online-transaction-processing) — how transactional systems work and why large analytical queries can be challenging for them.
