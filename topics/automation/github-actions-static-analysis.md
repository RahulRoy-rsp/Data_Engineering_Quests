# How can GitHub Actions and static analysis support safe deployment?

## Interview-ready answer

A GitHub Actions workflow can test a proposed change, build a versioned artifact, and promote that same artifact through controlled environments with approvals and least-privilege access. Static analysis tools such as SonarQube inspect code for potential bugs, security issues, and maintainability problems before it runs. For example, a failing unit test or quality gate can stop a production deployment. These checks reduce risk but can miss defects or report false positives; they do not replace review, integration testing, monitoring, or a tested rollback.

## Detailed explanation

A **workflow** is an automated sequence of jobs. An **artifact** is a built output, such as a package or container image, identified by a version or digest. Static analysis inspects source or compiled code without executing the application as a full end-to-end system; rules flag patterns that may warrant action.

For an illustrative pipeline change:

1. On a pull request, check formatting, run unit tests with fake cloud clients, scan dependencies and code, and validate configuration. Report failures to the author; keep untrusted pull-request code away from privileged deployment credentials.
2. After review and merge, build an immutable artifact and record its identity. Deploy that same artifact to a test environment; run integration and migration tests against representative services and synthetic data.
3. Require environment protection and appropriate approval before production. Use GitHub's OpenID Connect (OIDC) integration where supported to exchange a job identity for short-lived cloud credentials. Restrict the cloud trust policy to the intended repository and environment and restrict the role's actions and resources. Protect workflow definitions and pin third-party actions appropriately.
4. Apply a reviewed infrastructure plan and compatible migration, deploy, run smoke checks and reconciliation, and monitor. If checks fail, stop promotion and use a practiced rollback or forward-fix plan; rolling back code may not reverse a destructive schema migration.

### Container and infrastructure delivery

For an image-based Lambda, the workflow can build for the function's single target architecture, run unit and container tests, scan dependencies and the built image, authenticate to ECR using a short-lived deployment role, and push an immutable release. Record the digest and use that same digest in the Terraform deployment after the image exists; a mutable tag alone does not ensure that the approved bytes are deployed. Test in a separate account or environment, review the Terraform plan, obtain production approval, apply, and run a smoke test. Retain the image while Lambda depends on it. Image scans are time-specific and may miss unknown vulnerabilities; rebuild and rescan when dependencies or base images change.

Prevent conflicting deploys with GitHub Actions environment-specific concurrency groups, a backend that supports and uses Terraform state locking, and separate state and cloud roles for each environment. For example, two production runs in the same repository can use the same production concurrency group while development uses a different group. GitHub concurrency is repository-scoped, is not a cross-repository or external-deployer lock, and its pending-run and cancellation rules must be selected deliberately. Do not automatically cancel an in-progress infrastructure apply: interruption can leave partial external changes and require recovery. State locking and repository concurrency address different scopes and neither prevents out-of-band console changes. Confirm the cloud account, state location, plan, and environment before apply; protect approvals and branch rules.

For example, a static rule might flag a possible null dereference even if the existing unit tests pass. Investigate the actual control flow; a finding is not automatically a real defect, and no finding does not prove correctness. Quality gates can enforce agreed thresholds but can also block releases on false positives or miss data-dependent runtime failures. Configure rules, review findings, and combine them with human review and real service integration tests.

### Practice: route by Git and migrate by target history

Release A adds migration 2 to `analytics`, but deployment fails before it runs. Release B adds migration 3. The diff from A to B lists only migration 3. Use that diff to select `analytics`, then point Flyway at the **full configured migration set** from release B. It can see that both 2 and 3 are pending and apply them in order. A scheduled or manual reconciliation of approved targets can catch a missed database that no later diff selects. See [Flyway history and schema drift](flyway-migration-history.md).

- Choose the diff base and head for the workflow trigger and ensure both commits are available in the checkout. Review deletions and renames of applied files; they do not undo database changes. Map changed paths to approved environment and database pairs. No affected targets can be a valid no-op; an unknown or unauthorized target is an error.
- In Bash, use arrays and quoted expansions rather than `eval`. Check Flyway's actual exit status and propagate failure instead of printing success unconditionally. See [shell arguments and exit status](bash-arguments-exit-status.md).
- Coordinate writes to each environment/database pair. Independent targets can run in parallel; dependent ones need explicit ordering. Check GitHub's pending-run and cancellation rules: a run may be replaced or canceled without stopping or rolling back the database work. Reconcile actual target state before retrying and record the target, release revision, migration state, and failure category without secrets.

Successful writes in one database do not roll back when another database fails. Even within one target, verify transaction support for each statement. For example, Redshift `CREATE DATABASE` cannot run inside a transaction block, and external-table definitions can have special transaction rules. Provision the database before Flyway connects to it and creates its local history.

**Key takeaway:** Build once and promote the same artifact after each environment's checks pass. Static analysis flags suspicious code; integration tests verify that the deployed pieces work together.

## Further reading

- [GitHub Actions OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect) — exchanging job identity for short-lived cloud access.
- [GitHub Actions concurrency](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency) — concurrency groups and pending-run behavior.
- [Flyway Redshift support](https://documentation.red-gate.com/flyway/reference/database-driver-reference/redshift) — Redshift-specific migration behavior and transaction limitations.
- [Redshift `CREATE DATABASE`](https://docs.aws.amazon.com/redshift/latest/dg/r_CREATE_DATABASE.html) — database creation and its transaction restriction.
- [SonarQube rules overview](https://docs.sonarsource.com/sonarqube-server/user-guide/rules/overview) — rule types, findings, and limitations.
