# What is change data capture, and how does it differ from a timestamp or watermark?

## Interview-ready answer

**Change data capture (CDC)** is a family of techniques for capturing changes to source data, such as inserts, updates, and, depending on the implementation, deletes. A **watermark** is a saved progress boundary, such as the latest update time a pipeline has processed. They answer different questions: how changes are identified versus how far processing has progressed. A CDC pipeline can also use a progress marker.

For example, querying customer rows updated after a timestamp can find a changed address, but cannot return a physically deleted row. A CDC feed that includes deletes can report that deletion. Timestamp polling can be simpler where a trustworthy update column exists; CDC can provide richer information, but adds setup, retention, ordering, and recovery concerns.

## Detailed explanation

A **source table** stores the current records; a **target** is the destination copy. A timestamp such as `updated_at` describes a row's recorded update time. A watermark is the boundary saved by the pipeline, not necessarily a timestamp: it can also be a source sequence or log position. **Polling** means asking the source for changes at intervals. **CDC** can use a database change log or another mechanism; not every implementation exposes the same events or history.

### Following a concrete change

1. The target is synchronized through 10:00, its saved watermark. At 10:05 customer A's address changes; at 10:10 customer B is physically deleted.
2. A later query for current rows with `updated_at > 10:00` can find A if the source maintains that field correctly. B is absent, so the query cannot return B. Multiple updates to A between polls may appear only as A's current state, not every intermediate address.
3. A CDC feed configured to capture deletes can instead emit A's update and a deletion event for B. The target applies each event using the customer key and the feed's ordering/version rules. Whether it removes B or keeps a deletion marker depends on the agreed retention and privacy policy.
4. After output is committed, the pipeline durably advances its watermark or CDC checkpoint. A failure before that point may cause replay, so applying the same work must be safe.

### Boundaries and practical choices

A timestamp poll commonly processes a fixed interval such as `(old_watermark, new_watermark]`, where the upper boundary is captured before extraction. This avoids a gap *only if* the source provides a consistent view and its timestamp behavior supports that assumption. Rows sharing a timestamp must not be split across pages and skipped: process the whole boundary or use a stable tie-breaker, such as `(updated_at, id)`, with suitable source guarantees. A lookback overlap plus version-aware deduplication helps with late visibility, but cannot detect a hard delete or a change backdated beyond the overlap.

Choose timestamp polling when the source reliably maintains the column, current state is sufficient, and periodic queries are acceptable. Choose an appropriate CDC mechanism when deletes, lower latency, or change history matter and the source supports it. Check whether it supplies before/after values, per-key ordering and deletes rather than assuming it does. CDC also needs a baseline coordinated with its starting position, durable checkpoints, duplicate-safe consumers, and monitoring of retention: if a reader falls behind retained changes, recovery may require a new snapshot. See [full versus incremental loads](full-vs-incremental-load.md) and [reconciliation](source-target-reconciliation.md).

**Key takeaway:** Change capture tells you what changed; a watermark or checkpoint tells you how far you got.

## Further reading

- [Microsoft Learn: Incremental copy using watermarks and change tracking](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-overview) — compares two ways of identifying changed data.
