# How would you test connector automation without creating real connectors or exposing credentials?

## Interview-ready answer

Separate the logic that decides what to create from the network client that performs the creation. In tests, supply a **fake** or **mock** client—a substitute for the real service—and synthetic configuration, then check what the script would have done without contacting the real service.

For example, a fake client can record a request for an `orders` connector and return a simulated success or timeout. Use dummy secrets and verify they are not logged. These tests are fast and safe, but a controlled integration test is still useful to check assumptions against the real API.

## Detailed explanation

A **unit test** checks a small piece of behavior in isolation. A **mock** is useful for checking calls and simulating responses; a **fake** is a small working substitute, such as an in-memory dictionary of connectors. Passing the client into the function, often called dependency injection, lets the same logic use a fake in tests and a real client in production.

This executable example uses a fake with a call record, not a real network connection:

```python
class FakeClient:
    def __init__(self):
        self.created = []

    def create(self, name):
        self.created.append(name)
        return {"name": name, "status": "created"}

def create_connector(client, config):
    name = config.get("name")
    if not isinstance(name, str) or not name.strip():
        raise ValueError("name is required")
    return client.create(name.strip())

fake = FakeClient()
result = create_connector(fake, {"name": " orders "})
assert result == {"name": "orders", "status": "created"}
assert fake.created == ["orders"]

try:
    create_connector(fake, {"name": " "})
except ValueError:
    pass
else:
    raise AssertionError("expected validation error")
assert fake.created == ["orders"]  # invalid input made no additional call
```

The valid input is trimmed, then the fake records one call and returns a simulated result. The blank input raises an error before `create` is called, so the record remains unchanged. The assertions are checks that fail the test when behavior differs from expectations. This example does not implement retries or model a real service's response format.

The same technique applies to an Amazon Web Services (AWS) client or database connection: inject a client with a small interface, simulate its result or exception, and assert the transformed output and calls. For example, a fake object-store client could return synthetic file bytes, while a fake database writer records rows instead of writing them. If using `unittest.mock.patch`, patch the name where the code under test looks it up, not automatically where the dependency was originally defined. Avoid asserting every internal call if the behavior can be tested through a stable result. A mock cannot prove an SQL statement is valid for the real database or that AWS permissions are correct.

### Testing external commands

For a shell script, put an executable fake command in a temporary directory at the front of `PATH`. Have it record each received argument separately, return a chosen exit code, and optionally write to standard error. Invoke the script with a filename such as `daily orders.csv` and assert that the fake received one argument, the script propagated failure, and no real database command ran. Use a disposable temporary directory, fixed executable names, synthetic values, and cleanup; never rely on a fake if a script calls an absolute path to the real command.

For Python, inject or patch the subprocess runner at the name used by the code under test. For instance, a fake runner returning exit code 2 can verify that a database-comparison command reports failure rather than declaring two tables equal. An integration test in a disposable database should separately verify real SQL syntax, transaction behavior, and permissions. A fake checks how the caller responds, not whether the external program actually behaves as assumed.

### Broader test plan

1. Cover missing names, wrong types, duplicate names, and any source-specific settings. Check both the error and the absence of unintended calls.
2. Simulate a timeout **after** a fake has recorded creation. Verify the real orchestration checks existing state or uses a service-supported idempotency mechanism before retrying, rather than blindly creating a duplicate. Also test an unresolved or conflicting remote state.
3. Supply a clearly fake token, capture logs and errors, and assert that the token is absent. Block unexpected network access in unit tests where practical. Do not commit real tokens or sensitive API responses as fixtures, meaning reusable test inputs.
4. Separately run approved integration tests in a non-production environment with narrowly scoped credentials, cleanup, and cost controls. These contact the actual service and check assumptions about authentication, response formats, and failure modes that a fake may get wrong.

Fakes make tests fast and deterministic but can drift from the service; mocks can become brittle if tests assert irrelevant implementation details rather than observable behavior. Neither replaces real API validation. See [logging and retries](logging-errors-retries.md) and [secrets management](secrets-management.md).

**Key takeaway:** Replace the boundary that makes network calls, not the logic you want to test.

## Further reading

- [Python: unittest.mock](https://docs.python.org/3/library/unittest.mock.html) — mocks, call assertions, and simulated errors.
