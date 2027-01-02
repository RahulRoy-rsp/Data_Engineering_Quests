# How do Lambda resource limits, private networking, and monitoring affect a data job?

## Interview-ready answer

A Lambda function must finish within its configured timeout and available memory and temporary storage; concurrency determines how many invocations can run at once. For example, a database comparison that spawns too many concurrent functions can overwhelm database connections even if each invocation succeeds alone. Attach the function to appropriate private network subnets, permit only necessary database traffic, use encrypted connections and narrowly scoped credentials, and monitor errors, duration, throttles, and logs. Higher limits or parallelism can help throughput but also increase cost and downstream load.

## Detailed explanation

An **invocation** is one execution request. **Concurrency** is the number running at the same time; **ephemeral storage** is temporary disk space, typically `/tmp`, in an execution environment. A **virtual private cloud** (VPC) is an isolated AWS network, divided into subnets; security groups control allowed network traffic.

Imagine a comparison job divides a million rows into 20 ranges. A function reads and compares one range, then records a result:

1. **Bound the work.** Pick a timeout above the measured normal duration with a margin; a timeout can interrupt work after an external write, so a retry must reconcile or be idempotent. Memory affects available processing capacity as well as cost. `/tmp` has a configurable limit and is not durable shared storage; reused environments may retain files, so handle sensitive temporary data carefully. Split a job that cannot safely finish within current service limits.
2. **Protect the database.** Attach the function to VPC subnets with routes to the private database. Configure the Lambda security group and database security group to allow only required traffic and port, and check network access control lists and DNS. Use TLS with certificate validation, a least-privilege database user, and a workload role for secret retrieval. A VPC-connected function needs appropriate network access to Secrets Manager, for example a suitable VPC endpoint or other approved route. Placing it in a public subnet alone does not grant internet access.
3. **Control parallelism.** Bound concurrent invocations to database capacity, including connections used per invocation and other workloads. Reserved concurrency can protect downstream systems, but too low a setting causes throttling; queues and backpressure may smooth bursts. Choose retry and dead-letter or failure-destination behavior appropriate to the event source. A timeout or retry can produce duplicate side effects.
4. **Observe and diagnose.** Check CloudWatch `Errors`, `Duration`, `Throttles`, and `ConcurrentExecutions`, with alarms and the request or run identifier in sanitized logs. Throttled requests do not count as invocations or function errors. For a failure, inspect the log for timeout, out-of-memory, import error, access denied, or network error; compare memory and duration with limits, verify image architecture and permissions, and test DNS, route, security group, and database capacity. Don't log credentials or raw sensitive rows. Trace and metrics must be interpreted in the context of invocation mode and retries.

For example, if each invocation opens two database connections, 20 concurrent invocations may consume 40 connections. Restricting concurrency to five caps that workload at roughly ten simultaneous connections under this assumption, but lengthens the job. Measure actual connection behavior and account for retries, connection pools, and other clients; concurrency controls are not a substitute for database-side limits.

For a synchronous invocation, inspect both the Lambda response and the application's result. A successful request status alone does not establish that the handler succeeded: check `FunctionError`, then look for the structured comparison outcome in the payload. For example, `differences` with a completed run ID is usable output; a timeout with no completion record is not. Confirm completion in the destination or job ledger for asynchronous invocations rather than treating acceptance of the event as completion.

**Key takeaway:** Size Lambda for a bounded unit of work, cap parallelism for the database, and distinguish invocation health from the comparison result.

## Further reading

- [Lambda Invoke API](https://docs.aws.amazon.com/lambda/latest/api/API_Invoke.html) — request status, function errors, and invocation modes.

- [Lambda VPC configuration](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html) — private networking, security, and outbound access.
- [Lambda metric types](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) — errors, throttles, duration, and concurrency.
- [Lambda container image requirements](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html) — runtime and temporary filesystem requirements.
