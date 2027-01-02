# How do Kafka Connect source and sink connectors work, and what do JDBC source modes assume?

## Interview-ready answer

Kafka Connect runs connectors that move data between Kafka and external systems. A source connector reads an external system into Kafka; a sink reads Kafka into an external target. In the Confluent JDBC source connector, bulk mode rereads the whole table, incrementing mode discovers new rows using a strictly increasing column, and timestamp-plus-incrementing mode uses a changing timestamp plus an increasing ID to detect inserts and updates. For example, polling orders every minute can emit the same row again after a restart, so consumers need a safe deduplication or upsert strategy. Polling also has assumptions and does not automatically capture deletes.

## Detailed explanation

A **connector** configures an integration; a **task** does a share of its work on a Connect worker. A source such as a database is where data originates; a sink such as a search index is where it lands. Connect tracks progress, but a checkpoint cannot make an external target and Kafka automatically one atomic transaction.

For the Confluent JDBC source connector specifically:

| Mode | Poll behavior and assumptions |
|---|---|
| `bulk` | Reads all selected rows on every poll; simple snapshots, potentially expensive and repeatedly emits unchanged rows. |
| `incrementing` | Selects newly inserted rows after a strictly increasing, non-null numeric column. It does not detect ordinary updates or deletes to older IDs. |
| `timestamp+incrementing` | Uses an updated timestamp and incrementing ID as a combined position. The timestamp must advance on writes, the ID must satisfy connector requirements, and the pair breaks ties between rows sharing a timestamp. It can detect inserts and updates but not physical deletes. |

Example: poll one returns `(id=10, updated=10:00, amount=5)` and `(11, 10:00, 7)`; the combined position distinguishes the two same-time rows. After ID 10 changes to amount 9 with timestamp 10:05, a later poll can emit its updated row. A timestamp that does not change on update, insufficient precision, out-of-order commits, or inconsistent time-zone interpretation can miss changes. A timestamp delay can allow transactions time to complete, but no finite delay is a universal correctness guarantee. Polling observes table state, not necessarily every intermediate update; use log-based change data capture when the source and requirements demand a change history, subject to its own operational constraints.

A restart resumes from persisted source offsets or sink consumer-group offsets, not necessarily from the very last action already performed. For instance, a sink may write an order and crash before its offset is committed; after restart it can write the order again. Use stable keys and version-aware idempotent writes or transactional mechanisms actually supported by the connector and destination. Exactly-once features are conditional on the connector, worker configuration, and system boundary; do not assume an end-to-end guarantee from a label.

Monitor connector and task status, worker errors, source polling failures, per-partition consumer lag, throughput, and target errors. Configure error handling and dead-letter queues where supported, alert on failed or stalled tasks, and reconcile source and target. A running task or zero lag does not prove values are correct. Restarting a connector is distinct from resetting offsets; resetting may replay or skip data and requires an explicit recovery plan. See [Kafka partitioning](topics-partitions-consumers.md) and [change capture versus watermarks](../data-reliability/cdc-vs-watermark.md).

### Practice: keep source progress separate from record identity

Suppose asset 7 arrives at version 2, then reappears at version 1. The source watermark limits what the poll reads; it does not decide what the sink writes. At the sink, match on asset ID 7 and update only when the incoming version is newer. The final table still has one row, at version 2. Treat an identical replay as a no-op and flag equal versions with conflicting payloads unless there is an explicit rule to resolve them.

**Interview follow-up: How could a late commit cause a miss?** A poll might advance beyond a timestamp while a transaction with an older timestamp is still uncommitted. The next poll can miss that row even though it has committed by then. A configured timestamp delay can help with bounded delays; target deduplication cannot recover a row that was never emitted. Conversely, crashing after delivery but before saving progress can replay a row, which the sink needs to handle. An index that matches the polling filter and order can reduce scans but adds write cost; verify with the source query plan.

**Key takeaway:** The source position says where to resume; the target key and version say which row to change and whether the change should win.

## Further reading

- [Confluent JDBC source overview](https://docs.confluent.io/kafka-connectors/jdbc/current/source-connector/overview.html) — explains polling modes and delivery guarantees.

- [Confluent JDBC source configuration](https://docs.confluent.io/kafka-connectors/jdbc/current/source-connector/source_config_options.html) — modes, timestamp delay, and column requirements for this connector.
- [Apache Kafka Connect user guide](https://kafka.apache.org/42/kafka-connect/user-guide/) — workers, task operation, offsets, and exactly-once prerequisites.
