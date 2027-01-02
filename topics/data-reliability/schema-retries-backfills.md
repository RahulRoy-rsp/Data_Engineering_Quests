# How can schema changes, retries, and backfills be handled without corrupting data?

## Interview-ready answer

A **schema** describes fields and their types, so I treat a schema change as a potential contract change: detect it, check whether consumers can handle it, and test the updated transformation. A **retry** repeats failed work; make it safe to repeat. A **backfill** reprocesses a defined historical range, so run it with controlled scope, validation, and publication.

For example, after a source adds an optional customer field, I would test missing values and replay January into staging, compare the result, and coordinate publication with scheduled jobs. This reduces corruption risk but costs compute and coordination, and it still needs a recovery or rollback plan.

## Detailed explanation

A **contract** is the agreement about fields, types, meanings and expected behavior between a producer and its consumers. A **transformation** turns input data into the intended output. A **staging table** is a separate working area not yet published to consumers. A **partition** is a manageable subset of data, often organized by date. A change that appears harmless to one consumer can break another: an added optional field may be tolerated, while a rename, type change, or changed meaning can break existing logic. Compatibility depends on the format, tools, and consumer assumptions.

### Example: adding a field and replaying January

1. **Detect and assess.** The source adds `loyalty_tier`. Agree whether it is optional, what a missing value means, which values are valid, and whether downstream reports must change. Test old files without the field and new files with it. Reject or quarantine incompatible data instead of silently coercing it into a wrong value.
2. **Define the backfill.** Fix the exact input window—for example, `2025-01-01 00:00 UTC` inclusive through `2025-02-01 00:00 UTC` exclusive—plus source snapshot, transformation version, target scope, and expected output. This avoids ambiguity around month boundaries and makes the run reproducible where the historical inputs remain available.
3. **Build separately.** Write January's result into staging, not directly into the live report. Prevent a scheduled run and backfill from concurrently publishing conflicting versions of the same range, using the platform's locking or orchestration facilities.
4. **Validate and publish.** Compare keys, row counts, quality rules, rejected rows and business totals with the expected result. For instance, if the prior report has 100 valid January customers, investigate why the replay has 99 before publishing; a documented new filter may explain it. Publish with an atomic swap or another controlled method the platform actually supports, verify consumers, and retain a tested rollback or recovery path.

### Make failure and retry safe

An **idempotent** operation has the same intended result when repeated. Suppose a job writes January's 100 rows and crashes before recording completion. A blind append on retry can produce 200 rows. Instead, use a deterministic replacement of the scoped partition, or an upsert based on a stable key and version, and coordinate the progress marker with committed output. If both can be written in one transaction, commit them together; otherwise design an explicit recovery protocol for the gap. Atomic means all the intended change becomes visible together or none does; do not assume unrelated storage systems share a transaction.

An upsert alone does not necessarily undo rows that are no longer in the recomputed result, protect external side effects, or prevent a stale version from winning. For external calls, use a supported idempotency key or reconcile uncertain outcomes. Retain enough input and version metadata to replay, while observing privacy and deletion requirements. Backfills can change already-published totals, so tell consumers, monitor resource usage, and compare results after publication. See [late data and deletes](late-duplicates-updates-deletes.md) and [reconciliation](source-target-reconciliation.md).

**Key takeaway:** Reprocess a known slice, validate it before publishing, and keep live runs from overwriting it.

## Further reading

- [Microsoft Learn: Idempotent processing](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer) — retry-safe design principles.
