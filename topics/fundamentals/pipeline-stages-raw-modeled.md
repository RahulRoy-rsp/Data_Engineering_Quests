# What are the stages of a data pipeline, and why separate raw and modeled data?

## Interview-ready answer

A data pipeline usually **collects** data, stores it in a raw or source-like form, **validates and transforms** it, and then makes a modeled version available for reports or other users. Scheduling and monitoring support the whole process.

For example, a shop can keep its original daily order file separately from a cleaned sales table. If the revenue calculation is later corrected, the team can reprocess the retained file instead of asking the source to send it again. The benefit is traceability and recovery; the trade-off is extra storage, processing, and responsibility for securing raw data.

## Detailed explanation

A **raw layer** preserves data close to what arrived, often with metadata such as filename and arrival time. A **modeled layer** applies agreed business rules and structures the data so consumers can use it consistently.

### Example: a daily orders file

1. **Ingest:** Receive a file containing order ID, quantity, and unit price; record which file arrived.
2. **Store raw:** Retain the permitted original rows so the team can trace a reported number back to its input.
3. **Validate:** Check that order IDs are present and quantities follow the business rules. Record rejected rows rather than silently losing them.
4. **Transform and model:** Calculate line amount as quantity × price, join product information, and prepare a sales table.
5. **Serve and monitor:** Publish the table for a dashboard and alert if a file is missing or the load is incomplete.

Suppose the team mistakenly multiplied by an outdated price. After correcting the transformation, it can rerun the affected raw data and compare the new totals. This works only if retention and rerun policies were designed for it. Raw does not mean “keep everything forever”: privacy requirements, deletion requests, and storage costs still apply.

### Follow one record through the layers

A **pipeline** is a sequence of steps that moves and prepares data. To **ingest** is to bring it in; **metadata** is information about that data, such as its source and arrival time. A **model** is an organized representation chosen for a use, with explicit business definitions. The exact number and names of layers vary between teams.

Imagine the raw file has `(order 101, product P1, quantity 2, unit price $10)` and `(order 102, product P2, quantity missing, unit price $15)`.

1. Ingest the file and record its name, arrival time, and processing run. Preserve only data the team is permitted to retain.
2. Validate the records. Order 101 passes; order 102 fails a required-quantity rule. Keep a secure rejection record with a reason and route it for correction instead of silently counting it as zero.
3. Calculate order 101's amount: `2 × $10 = $20`. Join means match its product ID `P1` to a product table to add the product name. Define what to do if `P1` is absent rather than accidentally dropping the order.
4. Publish a modeled sales table with the $20 line, but expose the rejected-record count and apply the agreed completeness policy. If complete daily reporting is mandatory, do not publish the partial result as final.
5. When a corrected row arrives, reprocess the affected period safely and reconcile the totals before updating the dashboard.

### Why keep stages separate?

A source-like layer helps trace a result to its input and replay corrected logic; a modeled layer gives consumers shared definitions and simpler queries. This costs storage, compute, and maintenance, and copies can multiply privacy exposure. Restrict access separately, encrypt where appropriate, enforce retention and deletion across copies, and document which layer is authoritative for each use. Raw data is not necessarily pristine, complete, or allowed to be retained indefinitely. See [pipeline idempotency](pipeline-idempotency.md) for safe reprocessing.

**Key takeaway:** Keep raw data for an approved replay window; publish modeled data so people can use it consistently.

## Further reading

- [Microsoft Learn: What is a data lake?](https://learn.microsoft.com/en-us/azure/architecture/data-guide/scenarios/data-lake) — explains raw, cleansed, and curated layers.
