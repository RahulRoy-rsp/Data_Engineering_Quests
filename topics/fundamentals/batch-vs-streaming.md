# How do batch and streaming pipelines differ?

## Interview-ready answer

A **batch pipeline** processes a bounded collection of data together, often on a schedule. A **streaming pipeline** processes an ongoing flow of events as they arrive, often to provide results more quickly.

For example, a shop may calculate yesterday's sales each morning using batch processing, but watch payment events continuously for possible fraud. Batch is often simpler to operate and replay; streaming can improve freshness but requires careful handling of late events, duplicates, and recovery. Choose based on the actual time the business can wait, not on which approach sounds newer.

## Detailed explanation

An **event** is a record that something happened, such as “order 101 was paid.” A batch job might collect a day's events and calculate one daily total. A streaming job keeps consuming new events and updating a result over time.

### Example: 100 purchases during an hour

- **Batch:** At midnight, a job reads all the day's purchase files and produces the previous day's total. If the file set is complete, the report is straightforward to reproduce, but a manager waits until the next run.
- **Streaming:** A job consumes each purchase event and updates a rolling five-minute count. An alert can be raised quickly if purchases suddenly spike, but an event delayed by the network may arrive after its window was initially calculated.

Streaming systems therefore need rules for late and out-of-order data, state, duplicate delivery, and restarting after failures. Batch jobs still need validation and safe reruns. A streaming engine may process tiny internal batches; the distinction is continuous input and the freshness requirement, not whether it literally processes one row at a time.

### Follow a late purchase

A **bounded** input has a defined end, such as all files for a given date. A stream is an ongoing sequence with no known final event. **Latency** is the time between an event occurring and its result becoming available. Streaming often lowers latency, but an end-to-end system is only as fast as its slowest stages.

Suppose purchases A and B occurred at 10:01 and 10:04, while C occurred at 10:03 but arrives at 10:08 because its connection was interrupted.

| Approach | Processing | Outcome |
|---|---|---|
| Daily batch | After the day's files arrive, count the purchases by their occurrence time. | The 10:00–10:05 count is 3 if all three events are present; the result waits for the batch. |
| Streaming | Update the 10:00–10:05 count as events arrive. | An initial count may be 2; if late C is accepted, the result is corrected to 3. |

The **event time** is when the purchase happened; processing or arrival time is when the system handles or receives it. A **window** groups events into a time interval. A **watermark** is a system's estimate of event-time progress used in deciding when to finalize or clean up windows; its exact late-data behavior depends on the engine and configured policy. A team must choose whether to revise results, route very late events for later correction, or drop them under an explicit rule.

A stream processor also keeps **state**, such as the current count, and may save a **checkpoint**, a recovery position and possibly associated state, so it can resume after failure. Checkpointing alone does not guarantee that an external destination avoids duplicates: the source, processor, and sink must be designed together. Batch can also receive late or duplicate records and needs a correction and rerun policy.

### Choosing a fit

Start with the business's acceptable delay and correctness requirements. A daily financial report may favor batch's simpler bounded inputs and lower operational overhead; an operational alert may justify streaming's continuously running infrastructure and more complex recovery. Small scheduled batches can meet a minutes-level requirement without a streaming platform. Both can coexist: streaming supplies preliminary alerts and a later batch reconciles final totals.

**Key takeaway:** Choose the simplest pipeline that delivers data before the business needs it.

## Further reading

- [Microsoft Learn: ETL and streaming data](https://learn.microsoft.com/en-us/azure/architecture/data-guide/relational-data/etl) — compares scheduled data pipelines with streaming use cases.
