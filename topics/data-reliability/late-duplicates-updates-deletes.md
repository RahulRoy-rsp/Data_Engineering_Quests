# How would you handle late data, duplicate files, updates, and deletes?

## Interview-ready answer

I would define a policy for each case: allow **late data** with a replay or correction process, identify **duplicate files** using a stable identity, apply **updates** by a reliable key and version, and propagate **deletes** using delete events or reconciliation. A replay means processing an earlier period again; it must not create a second copy of the same logical result.

For example, re-reading the previous two days might catch a late order, while a version-aware write prevents an older resend from overwriting a newer correction. A wider replay window catches more delays but costs more and still needs an escalation path for data arriving outside it. Privacy-related deletions must also reach retained copies according to policy.

## Detailed explanation

A **business key** identifies the entity being changed, such as `order_id`; a **version** or source sequence identifies which change is newer. **Event time** is when the business event happened, while **arrival time** is when the pipeline received it. An **idempotent** operation has the same intended effect if repeated; see [idempotency](../fundamentals/pipeline-idempotency.md).

Imagine a shop sends daily order files and its target stores one current row per order:

| Arrival | Input | Handling and result |
|---|---|---|
| Tuesday | Order 101, version 1, $20 | Insert order 101 at $20. |
| Thursday | Tuesday correction, order 101, version 2, $25 | Replay the relevant period; compare versions and update 101 to $25. Refresh affected aggregates too. |
| Thursday | Identical resend of Tuesday's original file | The file identity and manifest show it was already processed; do not add another copy. |
| Friday | Old version 1 appears again in another file | The order key matches but version 1 is older than 2, so it cannot replace $25. |
| Later | Delete event for order 101, version 3 | Apply the agreed delete or tombstone policy, including downstream effects. |

A **manifest** records which source files or versions were successfully processed. A source-provided immutable file ID/version is useful; a suitable content checksum plus relevant metadata can help when there is no such ID. A filename alone is unsafe if the sender reuses it. Checksum design must account for collision risk and whether byte-identical files can legitimately be separate deliveries. A changed file with the same name needs a new identity, not automatic suppression. Coordinate the manifest's committed status with the target write so a crash cannot mark an unprocessed file complete.

For late data, choose an overlap based on observed delays and business deadlines. If a Tuesday correction arrives on Thursday, a two-day replay catches it only if its exact boundary includes Tuesday and the source can return it. Alert and use a targeted correction or backfill for arrivals outside that range. Recompute dependent daily totals; correcting only the detailed row can leave reports stale.

Updates require a source-defined ordering rule. A timestamp alone may tie or arrive out of order; if there is no trustworthy version, resolve ambiguity with the source owner instead of assuming arrival order is truth. A **tombstone** is a retained marker that a record was deleted; it can prevent a stale update resurrecting it, but retaining identifiers may itself be regulated. A hard-deleted source row cannot be found by an ordinary current-table update query. Use a supported deletion feed or compare suitably aligned source and target key sets. Apply deletion and privacy requirements to staging, downstream datasets, backups, and logs as applicable, with an explicit recovery policy.

Each approach has costs: manifests take storage, replay uses compute, and ordering may not be reliable. Monitor late arrivals, duplicates, failed writes, and deletes; test retries and out-of-window corrections rather than silently discarding questionable records.

**Key takeaway:** Track file identity for delivery, row identity for matching, and version for deciding what wins.

## Further reading

- [Microsoft Learn: Incremental loading and change tracking](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-overview) — source boundaries and change tracking approaches.
