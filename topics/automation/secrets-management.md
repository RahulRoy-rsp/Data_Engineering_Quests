# How should secrets be managed instead of placing passwords in source code or configuration files?

## Interview-ready answer

Keep passwords and tokens out of source code, committed configuration, logs, and command-line arguments. Prefer a workload identity—an identity assigned to the running program—or a managed secrets store, provide only the minimum access needed, and use short-lived credentials when supported.

For example, a scheduled connector script can use its service identity to retrieve only its own token at runtime instead of storing a password in Git. This makes access and rotation easier to control, but it also requires properly configured permissions, monitoring, and a plan for secret-store outages.

## Detailed explanation

A **secret** is a value that grants access, such as a password, API token, or private key. A **secret store** manages access to such values; an identity system establishes which workload is requesting access. Ordinary configuration can contain a secret's *reference*, not the secret value itself. A reference identifies which secret to retrieve, but should still be handled appropriately if it reveals sensitive internal names.

### Example: a scheduled connector job

1. A configuration file contains an identifier such as `orders-token`, not the actual token. Give the job its own workload identity and permission to retrieve only the credential it needs: this is **least privilege**.
2. At runtime, the job authenticates as that identity and retrieves the credential from the managed store over a secure connection. Where the destination supports identity-based access directly, the job may avoid a long-lived stored secret altogether. The identity still needs appropriate permissions and protection.
3. Supply the credential only to the client that needs it. Do not print it in logs, exceptions, command arguments, or test fixtures. Audit who accessed which secret and when without recording the secret value.
4. **Rotate** a credential by replacing it and updating consumers; **revoke** it by invalidating its access. Where supported, overlap old and new credentials long enough to verify the job uses the replacement, then revoke the old one. Test expiration, permissions failures, and store outages; decide whether and how the job should fail safely.

Consider a token accidentally committed to Git: removing it in a later commit does not invalidate it, and earlier history or copies may still expose it. Treat it as compromised, revoke or rotate it promptly, then address exposed copies and investigate access according to policy. Rewriting history alone is not a substitute for revocation.

Environment variables can deliver a secret to a process, but they are not automatically a secure vault; process inspection, diagnostics, child processes, or accidental logging can expose them. A secret manager also has trade-offs: access policy errors or an outage can prevent a job from running, and caching a secret reduces calls but can delay rotation or increase exposure. Choose a mechanism based on the platform's controls and the workload's needs. See [connector configuration](connector-configuration.md) and [testing without real connectors](testing-without-real-connectors.md).

## Further reading

- [OWASP: Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — access, rotation, auditing, and incident response practices.
