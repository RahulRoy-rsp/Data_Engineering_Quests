# How should secrets be managed instead of placing passwords in source code or configuration files?

## Interview-ready answer

Keep passwords and tokens out of source code, committed configuration, logs, and command-line arguments. Prefer a workload identity—an identity assigned to the running program—or a managed secrets store, provide only the minimum access needed, and use short-lived credentials when supported.

For example, a scheduled connector script can use its service identity to retrieve only its own token from Vault or AWS Secrets Manager at runtime instead of storing a password in Git. These stores support access controls and secret lifecycle management; some configurations can issue or rotate credentials. This improves control, but requires properly configured permissions, monitoring, and a plan for store outages. Copying a secret between stores creates another sensitive copy that must be protected and kept in sync.

## Detailed explanation

A **secret** is a value that grants access, such as a password, API token, or private key. A **secret store** manages access to such values; an identity system establishes which workload is requesting access. Ordinary configuration can contain a secret's *reference*, not the secret value itself. A reference identifies which secret to retrieve, but should still be handled appropriately if it reveals sensitive internal names.

### Example: a scheduled connector job

1. A configuration file contains an identifier such as `orders-token`, not the actual token. Give the job its own workload identity and permission to retrieve only the credential it needs: this is **least privilege**.
2. At runtime, the job authenticates as that identity and retrieves the credential from the managed store over a secure connection. Where the destination supports identity-based access directly, the job may avoid a long-lived stored secret altogether. The identity still needs appropriate permissions and protection.
3. Supply the credential only to the client that needs it. Do not print it in logs, exceptions, command arguments, or test fixtures. Audit who accessed which secret and when without recording the secret value.
4. **Rotate** a credential by replacing it and updating consumers; **revoke** it by invalidating its access. Where supported, overlap old and new credentials long enough to verify the job uses the replacement, then revoke the old one. Test expiration, permissions failures, and store outages; decide whether and how the job should fail safely.

Consider a token accidentally committed to Git: removing it in a later commit does not invalidate it, and earlier history or copies may still expose it. Treat it as compromised, revoke or rotate it promptly, then address exposed copies and investigate access according to policy. Rewriting history alone is not a substitute for revocation.

HashiCorp Vault is one possible secrets-management system: workloads authenticate, policies restrict the operations they may perform, and supported secret engines can issue dynamic credentials, such as database credentials. For example, a read-only pipeline identity can be allowed to obtain only credentials for its reporting database, rather than an administrator password. Dynamic credentials reduce the lifetime of a leaked credential but require Vault availability, correct policy, and tested renewal and revocation procedures.

AWS Secrets Manager is another managed store: it retrieves secrets at runtime, encrypts them using AWS Key Management Service (KMS), supports configured rotation, and integrates with AWS CloudTrail for API audit events. Give the workload's IAM role access to only the required secret and, where applicable, permission to use its KMS key; resource policies and key policies also matter. A separate deployment role may need ECR push permissions, while Lambda image retrieval needs its own properly scoped ECR access. Avoid giving an application's execution role deployment privileges merely because both use the same image. Review current same-account and cross-account access rules.

### Transferring between secret stores

Suppose an authorized migration moves a database password from Vault to Secrets Manager. First establish the owner, destination, permitted region, identity permissions, encryption key, retention, and audit requirements. Prefer a managed integration or narrowly scoped transfer process over copying values into terminals, CI output, files, command arguments, or Terraform state. Authenticate both sides using short-lived workload identities; transmit over authenticated TLS and keep the value only in memory as far as practical. Verify destination access and consumer connectivity without displaying the value. Coordinate versioning and rotation: an old copied credential can become stale or outlive revocation, and the two stores do not automatically rotate in lockstep. After validating the approved cutover, revoke or remove obsolete copies according to policy and investigate any exposure. A transfer creates another sensitive copy and increases the access and incident-response surface.

Environment variables can deliver a secret to a process, but they are not automatically a secure vault; process inspection, diagnostics, child processes, or accidental logging can expose them. A secret manager also has trade-offs: access policy errors or an outage can prevent a job from running, and caching a secret reduces calls but can delay rotation or increase exposure. Choose a mechanism based on the platform's controls and the workload's needs. See [connector configuration](connector-configuration.md) and [testing without real connectors](testing-without-real-connectors.md).

**Interview follow-up: Why isn't scanning Lambda logs enough?** A credential can leak before the function ever runs. In a synthetic comparison service, let a setup identity copy one approved secret from Vault to Secrets Manager, a deployment identity push the image and configure the secret reference, and the function identity read only that secret. Give the database account separate read-only grants on the tables it compares. Check CI output, build artifacts, command arguments, and Terraform plans and state as well as runtime logs. Pass Terraform the secret reference rather than the value where possible: [`sensitive` redacts normal display but does not prevent persistence](terraform-alembic-migrations.md).

### Practice: deploy with a Vault credential and verify access

1. **Authenticate the runner to Vault.** A GitHub Actions job can use OpenID Connect (OIDC) to prove its identity without a stored Vault password. Restrict Vault trust to the intended job context and its policy to the required secret path. A short-lived Vault token does not shorten the lifetime of a stored database password. A database credential issued dynamically has its own lease and expiry.
2. **Authorize the database identity.** The migration identity may change `sales.orders` in one approved target without managing unrelated databases. Include only the access it needs to its migration history. For a permission change, the executor must have authority to grant access; the grantee receives only the rights needed, such as schema `USAGE` and table `SELECT` for a local Redshift table.
3. **Validate the target separately.** Resolve the database alias through an approved environment-to-target mapping and stop if it is missing or invalid. Flyway placeholders replace text; they do not bind SQL parameters. Use reviewed values and explicit identifier handling. Keep credentials out of migration SQL, traces, and artifacts.
4. **Check as the consumer.** After deployment, run a representative read with the intended reader identity. A migration can succeed while a report still cannot resolve its schema or read its table. See the [PostgreSQL privilege exercise](../security/least-privilege-data-masking.md#practice-check-schema-usage-and-table-read-access-separately).

A central store avoids hard-coded environment differences but adds a runtime dependency. Fail closed if authentication, retrieval, or target validation fails; log the approved target and outcome, not secret values.

**Key takeaway:** Vault supplies the credential; the database decides what the identity can do. Test the reader's access separately from the deployer's.

## Further reading

- [OWASP: Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — access, rotation, auditing, and incident response practices.
- [GitHub Actions OIDC with Vault](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-hashicorp-vault) — trusting a workflow identity rather than storing a Vault password.
- [Flyway migration placeholders](https://documentation.red-gate.com/flyway/flyway-concepts/migrations/migration-placeholders) — how Flyway substitutes configured values in migration scripts.
- [Redshift `GRANT`](https://docs.aws.amazon.com/redshift/latest/dg/r_GRANT.html) — schema and table privileges and who can grant them.
- [What is HashiCorp Vault?](https://developer.hashicorp.com/vault/docs/what-is-vault) — authentication, policies, and secret engines.
- [AWS Secrets Manager overview](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) — retrieval, rotation, encryption, and auditing.
- [Lambda image permissions](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html) — ECR image access for Lambda.
