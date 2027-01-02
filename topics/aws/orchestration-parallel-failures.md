# How do Step Functions, Lambda, Glue, and EventBridge coordinate a data workflow?

## Interview-ready answer

EventBridge routes events or schedules a trigger; Step Functions coordinates a workflow; Lambda runs short pieces of application code; and Glue runs data-integration jobs. For example, a scheduled event can start a workflow that runs two target loads in parallel, retries safe transient failures, and reports each target's outcome. Parallelism reduces elapsed time, but one target can fail after another succeeds, so record per-target progress and do not claim the whole run succeeded until the chosen completion policy is met.

## Detailed explanation

**Orchestration** controls the order and outcome of work rather than performing every transformation itself. A **target** is a destination for processed data; a **retry** is another attempt after an error. The services have overlapping integrations, but distinct common roles:

- EventBridge delivers matching events or schedules invocations; it is not the detailed state machine for the workflow.
- Step Functions manages states, branching, service calls, errors, and execution history according to workflow type.
- Lambda executes code for tasks such as validating a small request; it has execution limits and is not a replacement for every large processing job.
- Glue executes data-integration processing, often using distributed processing for larger datasets.

Suppose an event starts a workflow for processing date D. Validate input, then run target A and B as separate branches or items, with a controlled concurrency limit. A completes and B times out. B's timeout does not prove the underlying job did nothing: inspect its status and reconcile output before re-execution. Retry only classified transient failures with bounded attempts and backoff, and make each write idempotent using stable run and target identifiers. Use explicit task and workflow timeouts and monitor jobs that can outlive the orchestrator's wait.

Catch failures at the branch or item level when the requirement is to retain individual outcomes; otherwise a failed parallel state may fail the overall state. Record `A=success` and `B=failed/unknown`, alert, and mark the overall run partial or failed. A later controlled retry should target B without blindly redoing A. If the requirement instead demands a single publication boundary, stage both results and publish only after both validate; cross-service writes are not automatically one transaction, so design cleanup and recovery explicitly.

Finally reconcile output keys and values, not only counts. Limit concurrency to downstream capacity, apply least privilege, emit run identifiers, and test failure after a successful side effect. Standard and Express workflows differ in supported integration patterns, execution behavior, limits, and pricing; choose and verify against the current service documentation.

### Practice: Hudi commits, but PostgreSQL times out

1. Before running batch `B17`, save the exact input range or file manifest. Track Hudi and PostgreSQL outcomes separately. A Step Functions failure does not undo a Hudi commit.
2. Treat the PostgreSQL timeout as **unknown**, not as proof of rollback. Look for a durable batch marker written in the same PostgreSQL transaction as the data, or reconcile the expected changes. Verify that the original attempt is no longer writing before starting another one.
3. If PostgreSQL did not commit, replay the same input to PostgreSQL only. Match by the destination's stable key, skip stale versions, and record the successful batch with its writes. Do not use a moving cutoff: the retry could pick up different input.
4. Compare each destination with the expected result for `B17` at the same logical boundary. Mark the batch complete only after both are verified. A per-target marker tracks recovery; it does not make the two commits atomic. Check the deployed Glue version for supported Hudi features.

### Practice: run 100 table jobs without overloading the warehouse

Start with a shared limit on unfinished jobs, not just a delay between submissions. At one submission per minute, jobs that take ten minutes from submission to completion leave roughly ten in flight once the flow steadies. If they take twenty minutes, roughly twenty overlap. With four shared slots, a fifth job waits until an earlier one finishes. Four slots per workflow execution are not four globally: two overlapping runs can use eight. One table job can also submit multiple queries, so track warehouse queries separately.

In AWS Step Functions, an Inline `Map` repeats steps for each table, and `MaxConcurrency` limits active iterations within that Map. It only limits downstream work if the iteration stays active until that work finishes. A `Wait` state pauses the workflow; it does not check completion. A Lambda invocation with `InvocationType: Event` acknowledges acceptance, not completion, and asynchronous delivery can produce duplicates. Amazon Elastic Container Service (ECS) `RunTask.sync` waits for the task lifecycle in a supported workflow. Design the worker and its status check so that success means the intended write committed, not merely that a container stopped.

For a limit across overlapping runs, use a shared dispatcher or queue with bounded consumers that hold their slots until completion. A callback or status poll can confirm the outcome. If a wait times out, check whether the original query is still running or has committed before releasing its slot and replaying it. Bounded retries with increasing delays and random variation help with transient failures, not bad schema or invalid inputs. A shared queue smooths bursts but adds work to track stuck jobs and reconcile failures.

Redshift workload management (WLM) schedules warehouse queries; it does not limit how many jobs the orchestrator submits. Measure submission-to-start time, warehouse queue time versus query execution time, in-flight jobs and queries, failure rates, throughput, and report latency. If queues grow without more jobs finishing, try lowering overlap. If execution dominates, inspect plans for excess scans, data movement, uneven work, or waits on locks. Distribution affects where rows live and whether joins move them; sort keys can help skip blocks for range filters. Check the actual workload before changing either.

**Key takeaway:** Dispatch is not completion. Bound unfinished work, verify what each target committed, and retry only what is missing.

## Further reading

- [Step Functions Inline Map](https://docs.aws.amazon.com/step-functions/latest/dg/state-map-inline.html) and [Wait states](https://docs.aws.amazon.com/step-functions/latest/dg/state-wait.html) — limits on active iterations and how pauses work.
- [Step Functions Lambda integration](https://docs.aws.amazon.com/step-functions/latest/dg/connect-lambda.html) and [Lambda async error handling](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html) — asynchronous invocation, retries, and duplicate delivery.
- [Step Functions ECS integration](https://docs.aws.amazon.com/step-functions/latest/dg/connect-ecs.html) — running a task and waiting with `.sync`.
- [Redshift workload management](https://docs.aws.amazon.com/redshift/latest/dg/c_workload_mngmt_classification.html) — how the warehouse classifies and queues queries.
- [AWS Step Functions: Parallel state](https://docs.aws.amazon.com/step-functions/latest/dg/state-parallel.html) — branch failures and the limits of cancellation.
- [AWS Glue: Apache Hudi](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-format-hudi.html) — supported versions and integration details.

- [AWS Step Functions overview](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) — workflow types, service integrations, parallelism, and error handling.
- [Source-to-target reconciliation](../data-reliability/source-target-reconciliation.md) — key and field-level validation.
