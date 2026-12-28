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

## Further reading

- [AWS Step Functions overview](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) — workflow types, service integrations, parallelism, and error handling.
- [Source-to-target reconciliation](../data-reliability/source-target-reconciliation.md) — key and field-level validation.
