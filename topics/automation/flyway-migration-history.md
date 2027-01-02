# Why shouldn't you edit an applied Flyway migration?

## Interview-ready answer

An applied migration is a change the database has already run, not a fresh copy of the desired schema. If version 3 added `orders.status` and I edit it to add `order_state` instead, a fresh database might get the new column while an existing database still has the old one. Flyway can flag the changed file, but that check doesn't tell me which columns exist today. I'd keep the applied file intact, add a new migration, and verify the live schema. That takes an extra release step, but gives both databases a consistent path forward.

## Detailed explanation

Flyway's schema history is a record of what it applied to a target, including versions, outcomes, and checksums (fingerprints of migration contents). In the normal versioned flow it applies each pending version once per configured history, in version order. A repeatable migration instead reruns when its checksum changes, after pending versioned migrations. That suits a view that can safely be recreated, not an unconditional insert that would duplicate data.

Suppose `analytics` records version 3 and `reporting` records version 1. That can be normal if they have separate tracks. For `analytics`, compare two incidents:

| Incident | What history validation can tell you | What to check next |
|---|---|---|
| Someone edits applied version 3 | The current file's checksum no longer matches the recorded one. | Recover the original file and use a new version for the intended change. |
| Someone manually drops `orders.status` | The files and checksums can still match. | Inspect the live catalog and run a representative consumer query to detect drift. |

Use `info` to inspect migration states and `validate` to compare available migrations with the recorded history. `repair` adjusts history metadata; it doesn't recreate objects or undo partially applied statements. Inspect and reconcile the actual database before changing history. `baseline` marks an existing target at an agreed version without running the older migrations or checking that their effects exist. Inventory the target first; a blank database normally needs the starting schema, not a marker that skips it.

Separate history tables for object changes and permission changes can simplify ownership, but Flyway does not infer dependencies across the histories: create the table before applying its grants. See [how deployment selects targets](github-actions-static-analysis.md#practice-route-by-git-and-migrate-by-target-history) and [how to test a compatible schema change](../data-reliability/schema-retries-backfills.md#practice-rename-a-column-without-breaking-readers).

**Key takeaway:** Migration history is a receipt, not an inspection. Fix the database with a corrective migration and verify what consumers can actually use.

## Further reading

- [Flyway schema history](https://documentation.red-gate.com/flyway/flyway-concepts/migrations/flyway-schema-history-table) — recorded checksums, migration states, and history repair.
- [Flyway versioned migrations](https://documentation.red-gate.com/flyway/flyway-concepts/migrations/versioned-migrations) — version ordering and why to roll forward instead of editing an applied version.
