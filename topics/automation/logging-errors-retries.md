# How would you structure logging, exception handling, and retries for a CLI automation script?

## Interview-ready answer

Use logs—records of program events—to record the operation, a run identifier, a non-sensitive connector identifier, and the outcome. Catch expected errors where the program can handle them, report failures clearly, and return a nonzero exit code so the scheduler or shell knows the run failed. Retry temporary failures with a limit and increasing delay, not permanent configuration errors.

For example, a temporary service timeout may justify a retry, but a missing required field should be fixed first. A timeout can occur after the service has already created the connector, so safe retries require a supported idempotency key or reliable reconciliation of remote state. Never log credentials.

## Detailed explanation

A command-line interface (CLI) runs a program through a shell or scheduler. An **exception** is Python's signal that an operation failed; a **timeout** means the caller stopped waiting, not necessarily that the remote service stopped working. A **retry** repeats an attempt. Without careful handling, a batch can leave some connectors created and others missing while appearing successful.

Imagine a command creates three connectors and the second request times out:

1. Log the run ID, connector name, action, attempt number, and error category—without tokens or sensitive payloads. A run ID groups events from one execution; it is not necessarily a unique identifier for each operation. Record enough to investigate which operations succeeded.
2. The server might have created the second connector even though the response was lost. An **idempotent** operation has the same intended effect when repeated. If the API supports idempotency keys, use one stable key for all attempts at the same logical creation, within the API's documented scope and retention period.
3. Otherwise reconcile by querying remote state using a reliable identity and comparing the existing resource with the intended configuration. An absent result may be inconclusive if reads are delayed. A simple check-then-create can also race with another caller; use service-enforced uniqueness or atomic creation where available. If the result remains uncertain, stop and investigate rather than blindly repeat.
4. If retrying is safe and the failure is transient, use a bounded number of attempts, increasing delays (**backoff**), and some randomness (**jitter**) to avoid many clients retrying together. Respect documented rate limits and retry instructions. Report authentication and validation errors instead of repeatedly sending the same invalid request.
5. Summarize successful, failed, and uncertain operations and exit unsuccessfully when requested work did not complete. Catch specific expected exceptions at a boundary that can act on them; unexpected exceptions should still make the run fail. Preserve useful diagnostics without exposing secrets.

For example, a policy might allow three total attempts with waits near one and two seconds between them. That is a design choice, not a guarantee: a long outage can outlast the policy, and waiting increases total runtime. Retry rules depend on the API, failure category, and whether repeating the operation is safe.

Logs are valuable, but raw requests, responses, exception messages, and tracebacks may contain confidential data. Avoid logging them indiscriminately, redact sensitive fields, and restrict log access. See [configuration validation](connector-configuration.md), [secrets management](secrets-management.md), and [testing without real connectors](testing-without-real-connectors.md).

**Interview follow-up: The create request timed out. Is it safe to send again?** Not by default. Reuse the same service-supported idempotency key, or check remote state against the intended configuration before deciding what to do.

**Key takeaway:** Log enough to explain what happened, and retry only when the failure is temporary and repeating the operation is safe.

## Further reading

- [Python logging HOWTO](https://docs.python.org/3/howto/logging.html) — log levels, configuration, and exception logging.
- [Microsoft Learn: Idempotent processing](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer) — handling repeated operations safely.
