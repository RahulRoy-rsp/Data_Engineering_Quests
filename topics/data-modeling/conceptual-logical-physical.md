# What is data modeling, and how do conceptual, logical, and physical models differ?

## Interview-ready answer

**Data modeling** is the process of deciding what data a system needs, how the pieces relate, and what rules they follow. A **conceptual model** describes the business ideas, a **logical model** adds their attributes and relationships, and a **physical model** describes how to implement them in a particular database.

For example, an online shop's conceptual model says customers place orders. Its logical model says one customer may have many orders and each order has an order date. Its physical model may implement those ideas as database tables with specific data types. More detail helps implementation, but models must be kept up to date as requirements change.

## Detailed explanation

Think of the three levels as different zoom settings on the same design—not three unrelated documents.

| Level | Main question | Shop example |
|---|---|---|
| Conceptual | What business things and relationships matter? | Customer places Order |
| Logical | What information and rules describe them? | Customer has an identifier; each Order belongs to one Customer |
| Physical | How will a chosen system store and access them? | `customers` and `orders` tables; `order_date` uses a `DATE` type |

### Walk through the design

1. A business user explains that customers can place multiple orders. The team agrees on what “customer” and “order” mean; this is the conceptual view.
2. The team identifies fields such as customer ID, order ID, and order date, and records the one-to-many relationship. This is the logical view.
3. An engineer selects table names, column types, constraints, and suitable performance settings for the chosen database. This is the physical view.

These levels can be lightweight and evolve together. Skipping the shared business definitions risks inconsistent data; over-designing every detail before understanding the problem can slow delivery. Platform features and constraint enforcement differ, so verify physical decisions for the target system.

### From a business idea to working tables

A **model** is a description of something; it is not necessarily the database itself. An **entity** is a thing the business cares about, such as a customer. An **attribute** describes it, such as its name. A **relationship** connects things, such as a customer placing orders.

Imagine customer 17 places orders 101 and 102. At the conceptual level, we only need “customers place orders.” At the logical level, we agree each order belongs to one customer, and one customer may have several orders. We also specify what identifies each customer and order. At the physical level, we might implement this as two tables—collections of rows and columns—with `customer_id` on each order row:

| order_id | customer_id | order_date |
|---|---:|---|
| 101 | 17 | 2026-03-01 |
| 102 | 17 | 2026-03-02 |

The repeated 17 relates both order rows to the same customer; it does not mean there are two customer records. A physical design might specify `order_id` as a key and `order_date` as a date type, depending on platform support. A **constraint** is a rule the database may enforce, such as a required value. An **index** is an access structure that can speed certain lookups but costs storage and maintenance.

Before implementing, ask: Can an order belong to multiple customers? Can a customer exist without an order? The answers determine the relationship and must come from business rules, not assumptions. Models are useful communication tools, but their diagrams become misleading if the implementation changes and the model is not updated.

**Key takeaway:** Conceptual is what the business talks about, logical is how it fits together, and physical is how the database stores it.

## Further reading

- [Microsoft Learn: Understand data store models](https://learn.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/understand-data-store-models) — how different data models fit different access patterns.
