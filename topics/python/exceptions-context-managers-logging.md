# How do exceptions, context managers, and logging improve pipeline reliability?

## Interview-ready answer

Exceptions signal failures, context managers arrange resource cleanup, and logs record what happened. For example, a pipeline reading an orders file can use `with` to close it even if a row is invalid, log the failing row number, and report failure instead of silently producing incomplete output. Catch only errors you can handle and avoid logging sensitive row contents; cleanup and logs alone do not undo a partial database write.

## Detailed explanation

A pipeline reads from a **source**, transforms records, and writes to a **target**. Files, network connections, and database transactions can fail partway through. An **exception** interrupts normal execution until a matching handler catches it; a **context manager** defines entry and exit behavior for a `with` block; a **log** records events for operators.

```python
import logging

log = logging.getLogger(__name__)

def total_amount(path):
    total = 0
    try:
        with open(path, encoding="utf-8") as source:
            for line_number, line in enumerate(source, 1):
                try:
                    total += int(line.strip())
                except ValueError as exc:
                    log.error("Invalid amount at line %s", line_number)
                    raise ValueError(f"Invalid amount at line {line_number}") from exc
    except OSError:
        log.exception("Unable to read input file")
        raise
    return total
```

For input lines `10`, `20`, the result is `30`. For `10`, `bad`, the code logs line 2 and raises an error instead of returning the misleading partial total `10`. If the file opened successfully, leaving the `with` block closes it even on the exception. If opening fails, the `OSError` handler logs and re-raises; entry failed, so there is no successfully entered file context to exit. A context manager can suppress an exception, depending on its implementation; do not assume every `with` block propagates errors.

Distinguish errors at a deliberate boundary: a malformed geometry for one identifiable row may be a recoverable data error if policy permits quarantining it with its source key and reason; a missing CRS for the whole feed, database outage, or code bug may require failing the job. Do not catch every exception and label it a bad row, and do not advance a checkpoint as if quarantined records were accepted without an explicit accounting policy.

At an outer boundary, a caller can map known errors to an unsuccessful job status. Catch specific exceptions where recovery is meaningful, preserve the cause, and let unexpected errors fail visibly. Classify transient errors separately from invalid data before retrying, and ensure repeated writes are safe. Database cleanup and rollback semantics depend on the driver and transaction context; file closure does not roll back a target. Logs should include a run identifier, step, and outcome but exclude credentials and sensitive data. Exception traces and messages may themselves contain secrets; redact and restrict access. Excessively verbose logging costs storage and can obscure useful signals.

See [logging and safe retries](../automation/logging-errors-retries.md) and [testing without real connectors](../automation/testing-without-real-connectors.md).

## Further reading

- [Python `with` statement](https://docs.python.org/3/reference/compound_stmts.html#the-with-statement) — entry, exit, and exception behavior.
- [Python logging HOWTO](https://docs.python.org/3/howto/logging.html) — logging levels and configuration.
