# What are orchestration and pipeline dependencies, and how do retries and scheduling affect them?

## Interview-ready answer

**Orchestration** coordinates the tasks in a pipeline: what runs, when it runs, and what happens after success or failure. A **dependency** says that one task must wait for another. A schedule starts work at a chosen time, while a retry repeats a failed task when a temporary problem might have cleared.

For example, a sales dashboard should refresh only after the orders file is loaded and checked. A retry can recover from a brief network error, but retrying a task that appends the same records again can create duplicates. The pipeline therefore needs both sensible ordering and safe reruns.

## Detailed explanation

Imagine these steps: `receive orders → validate → calculate sales → refresh dashboard`.

1. A scheduler starts the workflow at 1 a.m. The workflow must still verify that the expected file actually arrived; a scheduled time is not proof of data readiness.
2. The validation task depends on ingestion finishing successfully. The dashboard refresh depends on both validation and calculation succeeding.
3. If a temporary network error prevents the file from being read, the orchestrator can retry a limited number of times with a delay between attempts.
4. If the file has invalid data, repeated retries may not help. Stop or quarantine the data, alert an owner, and avoid publishing an incomplete report.

More frequent schedules improve freshness but can cost more and cause runs to overlap. Retries improve resilience but must be bounded and designed around idempotent operations: rerunning the same input should not change the final result unexpectedly. See [pipeline idempotency](pipeline-idempotency.md).

### How a run is coordinated

A **task** is one unit of work, such as loading an orders file. A **workflow** groups tasks, and a dependency specifies the condition under which a later task may start. A common representation is a directed acyclic graph (DAG): arrows show prerequisite relationships and no path loops back to itself. The orchestrator coordinates work; the task may run in a separate database or processing service.

For the 1 a.m. workflow, consider this sequence:

| Step | Condition | Result |
|---|---|---|
| Check file | Scheduled run begins | Confirm the expected date's file and completion signal are present; otherwise wait up to a deadline or alert. |
| Load and validate | Expected file is ready | Load its rows, check required fields and expected completeness. |
| Calculate sales | Validation passes | Produce the new sales totals. |
| Refresh dashboard | Required calculations succeed | Publish or refresh the report. |

A clock trigger starts a run; it does not guarantee that upstream data is complete. If there are two independent sources, their loads may run in parallel, but a combined report should wait for both and for their required checks. If a task fails, the next task should not blindly use an old or partial result; explicitly define failure, skip, and alert behavior.

### Retries, scheduling, and trade-offs

A **transient** failure is temporary, such as a short network outage. Retry it with a bounded attempt count and increasing delays, often with randomized variation to avoid all jobs retrying together. A missing required field or invalid file is usually a data issue: repeated attempts on unchanged input are unlikely to fix it. Quarantine means isolating suspect data for investigation rather than silently publishing it.

Identify each run's data interval and time zone, including late data and daylight-saving changes, rather than assuming the clock time identifies the data. If a run takes longer than its schedule interval, prevent unsafe overlap or isolate each run's writes. A **backfill** intentionally processes earlier intervals; apply the same dependencies and safe-rerun rules to it. Frequent scheduling may improve freshness but increases resource and coordination costs. A retry policy does not itself prevent duplicate writes or repeated notifications; those effects must be made safe separately.

**Key takeaway:** A schedule says when to start; a dependency says what must be ready; a retry says what to try again safely.

## Further reading

- [Microsoft Learn: ETL and control flow](https://learn.microsoft.com/en-us/azure/architecture/data-guide/relational-data/etl) — explains coordinating tasks and their dependencies.
