# What is the difference between ETL and ELT, and when would you choose each?

## Interview-ready answer

Both approaches move data from a source to a destination. In **ETL**, you **extract** it, **transform** it in a separate processing step, and then **load** the result. In **ELT**, you extract and load first, then transform using the destination's processing capabilities.

For example, a company may remove sensitive fields before loading customer records using ETL. With ELT, it might instead load permitted raw orders into a warehouse and use SQL there to build a sales report. ETL gives more control before loading; ELT can make reprocessing easier but needs destination compute and strong protection for any raw data retained.

## Detailed explanation

A transformation is any change that makes data suitable for its next use: fixing date formats, removing duplicates, combining tables, or calculating a total.

### Example: preparing daily sales

The order system sends these rows: `(order 101, 2 items, $10 each)` and `(order 102, 1 item, $15)`.

- **ETL:** A processing service validates the rows and calculates totals of $20 and $15. It loads the cleaned result into the reporting destination. If regulations prohibit transferring a sensitive field, it can be removed before the transfer.
- **ELT:** The team loads the permitted source rows into a protected raw table first. A SQL transformation in the warehouse calculates the same totals and publishes a reporting table. If the calculation changes later, the retained raw rows can be processed again without requesting the original file.

Choose based on where data is allowed to reside, available processing capacity, the cost of transformations, and whether source-like data must be retained. ETL may require another engine; ELT may increase warehouse compute costs. Real pipelines often combine them—for example, remove restricted fields before loading, then use SQL for reporting transformations.

### Follow the data, not just the letters

**Extract** means read data from a source, such as an order database or file. **Load** means write it into a destination, such as a warehouse table. A processing engine is the software that performs the calculation; a warehouse's **compute** is the processing capacity available for its queries. The distinction is where the main transformation happens relative to loading into the chosen destination, not whether any temporary staging exists.

For the two example orders, a reporting table might look like this after either approach:

| order_id | quantity | unit_price | line_total |
|---|---:|---:|---:|
| 101 | 2 | 10 | 20 |
| 102 | 1 | 15 | 15 |

With ETL, an external service reads the source, checks the fields, computes `quantity × unit_price`, and loads these results. With ELT, the destination first receives permitted source-like rows; it then runs a query such as `SELECT order_id, quantity * unit_price AS line_total FROM raw_orders` to produce the derived values. If a later rule changes the calculation, retained inputs can support a rerun, provided they include the required fields and are still within the retention period.

### Making the choice safely

Choose ETL when sensitive fields must be removed **before crossing a particular boundary**, specialized processing is needed, or destination capacity is constrained. Choose ELT when the destination can efficiently process the permitted data and the team benefits from using its SQL and retaining source-like inputs. Compare transfer, storage, compute, licensing, and operations rather than assuming one is always cheaper. ETL may still temporarily store sensitive data in its processing environment, which must also be authorized and secured; ELT is not permission to load prohibited data. Both approaches need validation, access controls, monitoring, and safe reruns, and a hybrid is common.

**Key takeaway:** Ask where the transformation runs and whether the raw input is allowed to land there.

## Further reading

- [Microsoft Learn: Extract, transform, load](https://learn.microsoft.com/en-us/azure/architecture/data-guide/relational-data/etl) — ETL, ELT, orchestration, and selection considerations.
