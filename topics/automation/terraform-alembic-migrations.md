# How do Terraform and Alembic manage infrastructure and database changes?

## Interview-ready answer

Infrastructure as code describes resources in version-controlled configuration; Terraform plans changes and keeps state linking configuration to real resources. Database migrations describe ordered schema changes; Alembic tracks revisions so a database can be upgraded through them. For example, Terraform can provision a database while an Alembic revision adds an `orders.status` column. Review both plans and protect Terraform state, which may contain secrets. A migration downgrade does not necessarily recover deleted data, so rollback requires a tested recovery plan.

## Detailed explanation

**Infrastructure as code** means expressing infrastructure such as networks and databases in files rather than relying only on manual setup. Terraform compares configuration, tracked **state**, and provider observations to propose a plan. Dependencies can often be inferred from references, while explicit dependencies are sometimes necessary. State maps resource addresses to real objects; it is sensitive and should be stored in a controlled remote backend with supported locking and access controls. State is not a substitute for backups or monitoring drift.

In Terraform, a **provider** is a plugin that communicates with an API; a **resource** describes an object it manages. Input **variables** parameterize configuration, and **outputs** expose selected results. For example, a database resource can refer to a network resource's ID, creating an inferred dependency; an output can expose the database endpoint. Keep credentials out of outputs and use separate accounts, state backends, identities, and explicit environment parameters where appropriate.

`terraform plan` proposes changes; review creations, updates, replacements, deletions, account, and target environment. `terraform apply` executes an approved plan or creates a fresh plan, depending on invocation. A saved plan is sensitive and is tied to its configuration and state; protect it and apply it through a controlled process, replan when stale. Backend locking prevents concurrent state writers only when the backend and configuration support it, and does not prevent all out-of-band changes. Use narrowly scoped deployment roles, approvals, audit logs, drift review, and independent backups.

Marking a variable or output `sensitive` redacts normal displays but does not prevent its value appearing in state or plan files; JSON/raw outputs and other tooling can reveal it. Avoid passing secret values through Terraform when a workload can retrieve them directly. Protect and restrict state and plan storage, including versions and logs. Terraform supports ephemeral values and provider-defined write-only arguments in newer versions and supported contexts, but they have restrictions and cannot be assumed to apply to every resource; consult the deployed Terraform and provider documentation. See [resource instance identities](terraform-count-for-each.md).

A **schema** defines a database's tables and columns. Alembic uses revision files with identifiers and parent links, and records the database's current revision. Suppose a release needs a `status` column:

1. Terraform proposes a database configuration change. Review the plan in the correct environment, check the state backend and access permissions, and apply only after required approval. A plan may change before apply if external resources change.
2. Create an Alembic revision adding a nullable `status`. Review generated operations manually; autogeneration cannot know every intent, such as whether a dropped and added column represents a rename.
3. Test upgrade on a representative database, backfill the value in controlled batches, deploy code compatible with both schema states, and only later add a non-null constraint if appropriate. This expand-and-contract approach avoids requiring simultaneous application and schema deployment.
4. Test recovery, including restore from backup and any downgrade on disposable data. Dropping a column on downgrade loses its contents; reversing structure is not the same as recovering data. Locks, transaction behavior, long-running migrations, and application compatibility depend on the database and operation.

Separate infrastructure plans from data migrations, limit deployment privileges, and record the applied revision. Concurrent deploys must coordinate both Terraform state access and migrations. See [safe deployment practices](github-actions-static-analysis.md).

### Practice: deploy a lower concurrency limit and test it

Suppose a workflow currently allows eight table jobs per run and you want to lower the limit to four. Review the configuration change and use `terraform plan` to check that the intended workflow is updated without replacing unrelated infrastructure. Apply the reviewed change through the deployment process, then run a **smoke test**, a small real run that checks whether the basic workflow works. With two synthetic tables, verify that both workers start, that expected rows commit, and that the run reports the correct status. Two tables cannot prove a four-job cap: test with more than four jobs and, for a shared cap, overlapping runs. Reverting the Terraform change does not undo any data already committed.

Keep deployment permissions separate from worker permissions. Before dispatch, validate the requested mode and map table identifiers to an approved list the caller is authorized to use. Define omission and `[]` separately: for example, omission selects the configured defaults, while an empty list runs nothing. When building database statements, bind values such as cutoffs as parameters. Schema and table names are identifiers, not values: resolve them from approved metadata and use the driver's identifier quoting. Quoting does not grant authorization.

**Key takeaway:** Review what Terraform will change, then test what the deployed pipeline actually does. Infrastructure rollback and data recovery are separate.

## Further reading

- [Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan) — previewing proposed changes and handling saved plans.
- [Terraform state](https://developer.hashicorp.com/terraform/language/state) — resource mapping and secure collaborative state.
- [Terraform sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) — redaction, state, ephemeral values, and write-only arguments.
- [Alembic tutorial](https://alembic.sqlalchemy.org/en/latest/tutorial.html) — revision chains, upgrade, and downgrade.
