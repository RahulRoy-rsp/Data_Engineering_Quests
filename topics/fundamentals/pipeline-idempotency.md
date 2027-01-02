# What makes a data pipeline idempotent, and why does it matter?

## Interview-ready answer

A pipeline is **idempotent** when repeating the same operation with the same input leaves the same final result as running it once. This matters because jobs can fail halfway through or be retried after a timeout.

For example, if a daily file contains 100 orders, a safe rerun should still leave 100 orders—not 200. One approach is to replace the complete day's data; another is to update records using stable keys. The trade-off is additional design work: keys, replacement boundaries, and side effects all need clear rules.

## Detailed explanation

A timeout does not always mean nothing happened. A job might successfully write data and then lose the confirmation. If an operator retries an append-only job, the same records can be inserted twice.

### Example: a daily load

1. A file has orders 1 through 100. The first attempt writes them, but the process crashes before marking the load complete.
2. A naive retry appends the same 100 rows again. A report now counts 200 orders.
3. A safer design validates that the retry contains the **complete** day's data and atomically replaces that day's partition, where the platform supports it. The final table contains the same 100 orders after either one run or two.
4. Alternatively, merge deduplicated rows by a stable order key with deterministic version rules. See [merge keys and safe reruns](../snowflake/merge-keys-safe-reruns.md).

Replacing a partition with a partial file can lose data; merging without unique keys or handling deletes can still produce wrong results. Consider external side effects too: sending the same notification twice is not fixed merely because the table is correct. Idempotency makes retries safer, but it does not replace completeness and quality checks.

### Compare the outcomes

A **retry** is another attempt at the same unit of work. **Append** adds rows to existing data; a **key** identifies a logical record, such as an order ID; a **partition** is a defined slice of a dataset, such as one order date. **Atomic replacement** means readers see the old slice or the complete new slice, not a partially written mixture, when the storage system supports that guarantee.

| Attempt | Append all 100 rows again | Replace the complete day's slice |
|---|---:|---:|
| First successful write | 100 rows | 100 rows |
| Same input retried | 200 rows | 100 rows |

The second approach is safe only if the input is complete for exactly that slice, replacement is atomic, and concurrent writers cannot overwrite one another unexpectedly. Stage and validate the replacement before committing it; arrange locking or other concurrency control according to the platform. An empty but valid day must be distinguishable from a missing file.

### Keyed updates and side effects

A **merge** matches incoming rows to existing rows by key, then updates or inserts as appropriate. For example, order 101 with total $20 can be inserted on the first run and set to $20 again on retry. But if two incoming rows share key 101, decide which version wins using a deterministic rule, such as a source version plus a documented tie-breaker. Updates and deletes need explicit handling; a merge is not automatically safe merely because it uses a key. A newer correction is a changed input, not the same-input retry, and should be processed according to the version rules.

The same protection must cover the entire observable operation. If writing the table succeeds but sending an email is repeated after a crash, the overall workflow still has duplicate side effects. Stable operation identifiers and a destination that honors them can help; where an external service cannot join the database transaction, reconcile uncertain outcomes rather than assume a timeout means failure. For event consumers, record the processed identifier and database changes atomically, and enforce uniqueness so concurrent retries cannot both apply the change.

Idempotency makes failures and backfills easier to recover from; it does not prove the data is complete or correct. Test first run, identical rerun, partial failure, concurrent runs, changed input, and deletion behavior.

### Practice: publish a complete lookup load after a retry

Suppose stage one publishes asset data as version 42 and stage two prepares a rate lookup for it. Configuration names approved sources and targets; the job validates those choices and gets credentials separately. Terraform can deploy the job, but [the runtime workflow](orchestration-dependencies.md) waits for stage one's completion signal and passes the published version to stage two.

1. **Pin the inputs.** Record a stable run ID, version 42, and the cutoff or snapshot for any other input. A retry uses those same inputs even if stage one has since published version 43.
2. **Load out of sight.** Write to staging isolated from readers and other attempts. If the job stops after loading 50 of 100 expected rows, the live lookup stays unchanged. On retry, rebuild the staging slice or resume it using verified checkpoints. Before publishing, reconcile expected counts, rejected rows, and keys, and check for duplicate rates.
3. **Publish and record together.** In a database that supports the required operations in one transaction, apply the validated replacement and record the run ID and input version in that same transaction. Readers see the old lookup or the complete new one. Separate worker connections writing to staging do not automatically share a single transaction with each other or with the final publish. Prevent overlapping runs from publishing an older version over a newer one.
4. **Resolve a timeout before replaying.** Read the committed publication record from the target. A marker for this run and version proves that the publish committed, even if the response was lost. Staging rows alone prove only that some work happened. If the marker is absent but the original transaction might still be running, resolve that outcome or serialize attempts before republishing.

Staging takes extra space, and publication may hold locks. A keyed upsert can avoid replacing an entire table when only a few values change, but it still needs a stable key and explicit rules for stale versions and deletes. If readers must see all changes together, separate batch commits do not meet that requirement.

Log the run ID, input version and cutoff, input and output counts, rejected counts, and publication status without logging credentials. If the job reads a database in parallel, cap concurrent reads based on measured source capacity so the load does not crowd out application traffic.

**Interview follow-up: What distinguishes an incomplete load from a publish that timed out after committing?** An incomplete load can leave staging rows but no committed publication record. A committed publish leaves a matching record in the target transaction, even if the orchestrator reported a timeout.

### Practice: keep version writes and report publication consistent

For historical customer versions, identify the logical write by target, cutoff, and source revision. Retrying that identity uses the same input; a corrected revision is new work. Validate duplicate keys in staging, use explicit column mappings, and distinguish [changed attributes](../data-modeling/slowly-changing-dimensions.md#practice-compare-nullable-attributes-before-creating-a-version) from unchanged ones. For an in-order change from Standard to Premium, close the previous interval and insert the new version in one transaction, together with a completion record where supported. On an ambiguous commit, reconcile before replaying. A late change may need to split an older interval instead of closing the open one.

A per-period run key does not stop two different periods from writing conflicting history. Serialize same-target writers or use a conflict policy that re-reads state and retries the entire transaction; check the effective order as well. Serialization costs throughput. Amazon Redshift treats primary-key, unique, and foreign-key constraints as informational, though it enforces `NOT NULL`. Validate uniqueness and interval rules rather than relying on those declarations to reject bad writes.

For a March 10 report, suppose Customers commits but Orders fails. Store both outputs under a batch version and keep the previous complete batch visible until both new tables have passed validation. Then change the report-facing pointer to the new batch. Each report run must pin that batch ID across its reads; a readiness flag cannot hide partial changes already exposed through unversioned tables. Track worker status separately from publication readiness. In Power BI, Import needs a refresh against the published batch; DirectQuery sends queries to the source during use, so visibility and warehouse contention matter directly.

Test identical reruns, duplicate keys, null transitions, concurrent writers, late changes, schema drift, and failures both before commit and after commit but before acknowledgement. Check that the report stays on the old batch until the new one is complete. Log the stable run ID, table, cutoff, task or query ID, row counts, and outcome without sensitive data.

**Key takeaway:** A transaction makes related writes succeed or fail together. Idempotency makes replay safe. Publication makes a complete batch visible to readers.

## Further reading

- [Amazon Redshift constraints](https://docs.aws.amazon.com/redshift/latest/dg/t_Defining_constraints.html) — which declarations are informational and which are enforced.
- [Amazon Redshift isolation](https://docs.aws.amazon.com/redshift/latest/dg/c_serial_isolation.html) — concurrent transactions and isolation behavior.
- [Power BI DirectQuery](https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-directquery-about) — how querying the source differs from importing data.
- [AWS Glue JDBC connections](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-connect-jdbc-home.html) — connection settings and options for parallel reads.
- [Terraform introduction](https://developer.hashicorp.com/terraform/intro) — how Terraform declares and manages infrastructure.
- [Microsoft Learn: Idempotent consumer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer) — duplicate processing, stable keys, and safe side effects.
