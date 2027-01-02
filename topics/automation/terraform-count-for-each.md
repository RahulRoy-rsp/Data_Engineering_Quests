# How do Terraform `count` and `for_each` affect resource identity?

## Interview-ready answer

Both create multiple instances of a resource. `count` identifies them by numeric index; `for_each` identifies them by a stable map key or set value. For example, two buckets indexed `[0]` and `[1]` can receive different configuration if their input list is reordered, while `for_each` keys such as `"logs"` and `"reports"` remain attached to their instances regardless of ordering. Stable keys reduce accidental churn, but renaming a key changes the address and needs a planned migration; neither method guarantees that an attribute change avoids replacement.

## Detailed explanation

Terraform **state** associates a resource address in configuration with a real object. An **instance address** is Terraform's identity for a particular managed object, not necessarily its cloud name.

Suppose `count = 2` and `names = ["logs", "reports"]`. Configuration assigns `names[count.index]`:

| Address | Original name | After list becomes `["reports", "logs"]` |
|---|---|---|
| `example.bucket[0]` | logs | reports |
| `example.bucket[1]` | reports | logs |

The addresses stay `[0]` and `[1]`; Terraform sees changed attributes at those addresses. Depending on the provider and attribute, the plan may update or replace objects. Removing the first list entry can similarly shift later values. `count` is useful for interchangeable instances or an optional zero-or-one resource, but positional identity is fragile for distinct named objects.

With `for_each = { logs = {...}, reports = {...} }`, addresses are `example.bucket["logs"]` and `example.bucket["reports"]`. Reordering the map does not change these identities. Removing `logs` proposes its removal; renaming `logs` to `audit` changes the address and normally looks like removal plus creation unless a supported state migration, such as an appropriate `moved` block, tells Terraform the intended relationship. Verify the plan and provider behavior before applying: a moved address does not prevent replacement required by changed immutable attributes.

`for_each` keys must be known before apply and cannot be sensitive, because keys appear in resource addresses and user interfaces. Do not use secret values as keys; if a map contains sensitive values, derive and use only non-sensitive identifiers where appropriate. Avoid unstable generated keys. Review state and plan storage, locking, and separate environments; see [Terraform state and migrations](terraform-alembic-migrations.md).

**Key takeaway:** Use `count` when position or quantity is the identity; use `for_each` when each instance has a stable name. Review the plan when that name changes.

## Further reading

- [Terraform `for_each`](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each) — key-based addresses and limitations.
- [Terraform `count`](https://developer.hashicorp.com/terraform/language/meta-arguments/count) — indexed addresses and use cases.
