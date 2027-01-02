# How would you monitor a pipeline and investigate a failed or incomplete load?

## Interview-ready answer

Monitor more than whether a job says “success.” Check **freshness** (how recent the data is), expected files and row counts, rejected records, quality rules, and whether downstream tables were actually updated. Use alerts that tell an owner what needs attention.

For example, a load may finish successfully after receiving only 90 of an expected 100 files. Compare the incoming files with a trusted expected list, investigate the missing ten, and check whether any partial data was published. Retry only after understanding the failure and whether the operation is safe to repeat.

## Detailed explanation

A practical monitoring record includes a run ID, source and time window, start and end times, file or record counts, rejected rows, validation results, and the target update status. The run ID helps connect logs across multiple pipeline steps.

### Example investigation

Suppose yesterday's report is missing sales from two stores:

1. Check the run's status and timestamps. Was the load late, failed, or marked successful?
2. Compare the expected file list with received files. If two store files are missing, contact or inspect the upstream source; a green job status alone did not establish completeness.
3. If all files arrived, inspect validation failures, transformation logs, and target counts for the same time window. Check whether rejected rows or a failed commit explain the gap.
4. Once the cause is fixed, rerun the affected window using a safe strategy and reconcile the corrected output before refreshing downstream reports.

Set thresholds with the business: too many low-value alerts lead to alert fatigue, while a single “job succeeded” signal can miss silent data loss. See [source-to-target reconciliation](../data-reliability/source-target-reconciliation.md).

### What each signal tells you

A **run ID** identifies one execution; a **time window** identifies the data period it should cover. **Freshness** measures how recent the available data is, while **completeness** asks whether all expected data arrived. **Reconciliation** compares source and target measures for the same scope; a job can succeed yet still fail either check.

Suppose four stores should each send a file for Monday. A trusted manifest, a list of expected deliveries, names A, B, C, and D. The monitor finds A, B, and C: file completeness is 3/4, or 75%. The three files contain 95 source rows; validation accepts 93 and rejects 2. The target has 93 rows for that same period and scope. The row counts reconcile with accepted rows, but the load is still incomplete because D is absent and two records were rejected. Counts alone also cannot prove that the right records or amounts arrived.

### Investigate without making the situation worse

1. Confirm the report's time zone, business date, expected manifest, and latest successful publication. Determine whether users are seeing a stale version or a partial one; communicate impact to the owner.
2. Trace the run ID through file-arrival, validation, transformation, and target-write logs. Check whether the extract produced D’s file, whether delivery placed it at the expected path, and whether the connector picked it up. A missing extract, misnamed file, and connector rejection need different fixes. Inspect rejection reasons without exposing sensitive records in alerts.
3. Compare like with like: expected versus received files, source rows versus accepted plus rejected rows, and accepted rows versus target rows, accounting for intentional filters, duplicates, and joins. Check business totals and key-level differences where appropriate; equal counts can still hide errors.
4. Correct or obtain the missing input, then rerun only the affected scope using a documented [idempotent strategy](pipeline-idempotency.md). Verify both completeness and business totals before republishing or refreshing dependent reports. Record the cause and prevention action.

A **service-level objective** is an agreed target, for example, “all expected files available and validated by 08:00.” Alert on a missed objective or meaningful quality threshold with an owner, context, and a link to the runbook. A runbook is a documented response procedure. Tune thresholds to normal variation, and distinguish an empty-but-valid source from a missing delivery; avoid logging personal data or secrets.

**Key takeaway:** A green run says the job finished, not that the expected data arrived. Check extraction, delivery, ingestion, and publication separately before replaying.

## Further reading

- [Microsoft Learn: ETL pipelines](https://learn.microsoft.com/en-us/azure/architecture/data-guide/relational-data/etl) — background on pipeline stages and coordinating data flows.
