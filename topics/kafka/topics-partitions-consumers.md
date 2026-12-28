# What are Kafka topics, partitions, offsets, producers, and consumer groups?

## Interview-ready answer

Apache Kafka is a system for storing and distributing streams of events. Producers publish events to topics, which are divided into ordered partitions. An offset identifies a position within one partition; consumers read events, and a consumer group shares a topic's partitions among its members. For example, events for one order can use its ID as a key so they normally go to the same partition and are read in partition order. This enables parallelism across partitions, but there is no global order across them, and changing partitioning can affect a key's ordering.

## Detailed explanation

An **event** is a record that something happened, such as an order changing status. A **topic** names a stream; a **partition** is one ordered portion of that stream. A Kafka broker stores partitions. A producer chooses a topic and partition, often using a key; a consumer reads records. An **offset** is a position in one partition, not a global event ID, and a consumer group tracks committed offsets as its progress.

Imagine two partitions:

```text
orders partition 0: offset 0 (order A, created), offset 1 (order A, paid)
orders partition 1: offset 0 (order B, created), offset 1 (order B, cancelled)
```

Within each partition, consumers observe the append order. There is no Kafka-wide order between A's payment and B's cancellation. If the producer consistently assigns A to partition 0, a group processing that partition can preserve A's sequence, provided application processing also preserves order. Keys, partitioner behavior, producer settings, retries, partition-count changes, and concurrent processing can affect that assumption; design and test ordering end to end.

Within a consumer group, each assigned partition is read by one member at a time; multiple members permit parallel processing across partitions. Separate groups can independently read the same topic. If a member leaves, assignments can be rebalanced. A committed offset reflects the group's recorded progress, not proof that every external side effect succeeded. Crashing after a database write but before committing the offset can replay a record; committing too early can lose processing. Use an appropriate processing/commit strategy, idempotent target writes, and monitoring. More partitions allow more parallelism but add operational overhead and do not make a single hot key parallel without sacrificing its simple ordering.

**Lag** is usually the difference between a partition's end position and a consumer group's committed position; it is an approximate backlog, not directly a time-to-completion measure. Monitor per-partition lag and its trend, throughput, consumer health, rebalances, and error rates; a blocked or skewed partition can hide behind an aggregate.

## Further reading

- [Apache Kafka introduction](https://kafka.apache.org/intro) — topics, partitioning, producers, consumers, and partition ordering.
