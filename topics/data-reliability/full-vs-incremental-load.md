# What is the difference between a full load and an incremental load?

## Interview-ready answer

A **full load** reads the entire chosen dataset each time; an **incremental load** reads only data identified as new or changed since a saved boundary. For example, I might refresh a small product list nightly but incrementally update a large customer table. The choice depends on source capabilities, volume, freshness, and recovery needs, not just table size.

Full loads are simpler to compare with the source but can consume more time and resources. Incremental loads avoid repeated work but need trustworthy change tracking, a way to apply changes without duplication, and a plan for late updates, deletes, and reruns. Either approach needs a consistent source view and safe publication; a full load is not automatically correct.

## Detailed explanation

A **source** is where records originate; the **target** is where the pipeline publishes them. A **snapshot** is a view of data at a defined point in time. A **progress marker** records the boundary already processed, such as a source change sequence. An **upsert** inserts a missing record or updates the matching one, usually using a stable key such as `customer_id`.

Imagine a shop has 10 million customer records and 1,000 change today.

### Full refresh, step by step

1. Choose the exact scope, such as all customers in the source at midnight. Read a consistent snapshot, so changes during the scan do not create a mixture of incompatible views.
2. Write all 10 million rows into a separate staging area rather than exposing a half-written target. Validate the row count, keys, and relevant business totals.
3. Publish the verified result using a swap or another controlled method supported by the platform. If validation fails, retain the previous published version and investigate.

This can naturally reflect source deletions if the *entire intended scope* is replaced. Simply appending a full extract every night instead creates duplicates. A smaller full load can be preferable when change tracking is unavailable or a simple rebuild is cheaper than maintaining incremental logic; a large refresh can strain the source, network and target and miss a freshness deadline.

### Incremental refresh, step by step

1. Start with a validated baseline, for example the full customer snapshot at source sequence 500. Store that boundary with the load's state.
2. Obtain changes after 500 through a defined upper boundary, say 600. If those include customer 7 changing address and a new customer 12, upsert their latest applicable versions into the target. The 1,000 changes need not correspond to exactly 1,000 distinct customers.
3. Apply deletes if the source provides them, validate the result, and advance the marker only in coordination with committed output. If a run fails, repeat safely rather than skipping or doubling changes.

A timestamp query may return the current state rather than every intermediate change, and an `updated_at` query alone cannot reveal a physically deleted row. Use a suitable change feed or periodic reconciliation where needed. Late-arriving or backdated updates, ties at the boundary, and source retention require explicit handling; see [CDC and watermarks](cdc-vs-watermark.md) and [late data and deletes](late-duplicates-updates-deletes.md).

Incremental loading is useful when a small proportion changes and frequent refreshes matter, but maintaining state and recovery adds complexity. Periodic full reconciliation or a rebuild can complement it. Neither strategy guarantees correctness without checking the source boundary, transformation rules, and published result.

**Key takeaway:** A full load asks for the whole dataset; an incremental load asks for changes and must know where it left off.

## Further reading

- [Microsoft Learn: Incrementally copy data](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-overview) — watermarks, change tracking, and incremental loading examples.
