# What are encapsulation, inheritance, polymorphism, and composition?

## Interview-ready answer

**Encapsulation** keeps related data and behavior behind a clear interface, the operations callers are meant to use. **Inheritance** lets a class build on a base class. **Polymorphism** lets different objects be used through the same kind of operation. **Composition** builds behavior by combining objects.

For example, file and API connectors might both provide a `send()` method, while each receives a separate retry-policy object. The shared method illustrates polymorphism; the retry policy illustrates composition. Composition is often preferable when retry behavior needs to vary independently, though it requires wiring the objects together.

## Detailed explanation

Imagine an automation tool with a file connector and an API connector. A connector is code that communicates with a destination; an API is an interface through which software requests a service. These four ideas solve different design problems:

- **Encapsulation:** Each connector manages its own configuration and exposes operations such as `send()`; callers need not manipulate every internal detail. A leading underscore, as in `_destination`, signals an internal attribute by convention, but Python does not enforce absolute privacy.
- **Inheritance:** `ApiConnector` could extend a stable base connector, inheriting and optionally overriding its behavior. A **subclass** should honor the base class's contract—the expectations callers rely on—not just reuse convenient code.
- **Polymorphism:** A loop can call `send()` on different connectors, and each implements the operation appropriately. In Python, this need not require a common base class: compatible behavior can be enough, sometimes called duck typing.
- **Composition:** An API connector can hold a separate retry-policy object and ask it when to retry. A test can supply a different policy without creating another connector subclass.

```python
class NoRetry:
    def should_retry(self, attempt):
        return False

class LimitedRetry:
    def should_retry(self, attempt):
        return attempt < 2

class Connector:
    def __init__(self, name, policy):
        self.name = name
        self._policy = policy

    def retry_allowed(self, attempt):
        return self._policy.should_retry(attempt)

file_connector = Connector("file", NoRetry())
api_connector = Connector("api", LimitedRetry())
print(file_connector.retry_allowed(1))  # False
print(api_connector.retry_allowed(1))   # True
print(api_connector.retry_allowed(2))   # False
```

Each connector contains a policy, illustrating composition. Both policies respond to `should_retry`, illustrating polymorphism: the connector uses the same call without needing to know which policy it received. `_policy` communicates that callers should use `retry_allowed` rather than depend on that internal detail. This small example does **not** send a request, classify errors, or make retries safe; a real policy needs those considerations.

With composition, the policy can change without adding subclasses for every connector-and-policy combination, but callers must create and supply the collaborating objects. Inheritance can reduce duplication for a genuine, stable subtype relationship; deep hierarchies and a child that violates its parent's expectations make changes and debugging harder. Neither approach is automatically best. See [classes and objects](classes-objects-oop.md) and [safe retry considerations](../automation/logging-errors-retries.md).

**Key takeaway:** Use inheritance for a real subtype and composition for a behavior you want to swap independently.

## Further reading

- [Python tutorial: Classes and inheritance](https://docs.python.org/3/tutorial/classes.html) — Python objects, methods, and inheritance.
