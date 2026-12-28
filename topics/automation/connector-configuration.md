# How would you read and validate configuration for a script that creates many connectors?

## Interview-ready answer

Parse JSON or YAML configuration using an appropriate parser, then validate every entry's required fields and types, check for duplicate connector names, and report useful errors before making remote changes. For untrusted YAML, use a safe loader and separately validate the parsed data. A connector is a configured integration with a source or destination; a secret reference identifies a credential without putting the credential itself in the file.

For example, if a file lists 50 connectors and entry 12 has no source type, the script can report that error and stop before creating any connectors. A dry run, which reports intended actions without performing them, helps review the plan, although validation cannot guarantee that later remote API calls will all succeed.

## Detailed explanation

**Configuration** is input that changes a program's behavior without changing its code. Suppose a JSON file contains:

```json
{
  "connectors": [
    {"name": "orders", "source_type": "database", "secret_ref": "orders-token"},
    {"name": "customers", "source_type": "file"}
  ]
}
```

JSON represents objects as key-value mappings and arrays as ordered lists. YAML is another configuration format that can represent mappings and lists; when using PyYAML with untrusted input, use `yaml.safe_load` rather than an unrestricted loader that can construct arbitrary Python objects. Parsing either format does not validate the application's requirements. Limit input size and nesting as appropriate, even with a safe loader.

Here `orders-token` is an illustrative identifier in a secret store, not a token value. In this example, a database connector requires a secret reference; a file connector does not. Actual requirements depend on the service.

1. **Parse:** Read the file using a JSON parser. A missing comma is a syntax error, so report the file and location without dumping sensitive contents. Parsing only produces Python values; it does not prove that required fields exist or are valid.
2. **Validate structure and fields:** Check that the top level is an object, `connectors` is a list, and each entry is an object. Check a nonblank string name, an allowed source type, source-specific required settings, and the expected format of any secret reference. Use the entry number and field name in errors.
3. **Check the whole batch:** Reject duplicate names according to the remote service's rules, including case or whitespace normalization if applicable. If entry 2 lacks `source_type`, report that entry and stop before sending any creation request; optionally collect multiple errors in one pass.
4. **Plan and execute:** Apply documented defaults only to omitted fields where appropriate—not to invalid values. Show a dry-run plan, excluding secret values. During execution track outcomes so partial work can be reconciled before a restart.

For a compact example of the difference between parsing and validation:

```python
import json

entry = json.loads('{"name": "orders"}')  # valid JSON, incomplete configuration
required = ("name", "source_type")
missing = [field for field in required if field not in entry]
print(missing)  # ['source_type']
```

This snippet checks only presence; production validation must also check types, values, duplicates, and dependencies. Even a valid configuration may fail later due to permissions, a service outage, or a conflicting remote name. A dry run may not discover those problems, and validating the batch does not make subsequent remote calls atomic: some creations can succeed before another fails. Use reconciliation and [safe retries](logging-errors-retries.md); see also [secrets management](secrets-management.md).

## Further reading

- [Python: json module](https://docs.python.org/3/library/json.html) — reading JSON and parser behavior; application-specific validation remains necessary.
- [PyYAML documentation](https://pyyaml.org/wiki/PyYAMLDocumentation) — YAML parsing and `safe_load`.
