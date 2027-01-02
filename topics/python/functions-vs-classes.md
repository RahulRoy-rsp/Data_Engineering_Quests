# When is a simple function or script preferable to classes?

## Interview-ready answer

A function or small script is often the clearest choice when a task has straightforward inputs and outputs and does not need a shared object lifecycle, such as opening, using, and closing a connection. For example, `validate_name(name)` can check a connector name without a one-method `Validator` class.

Classes become useful when related state—the values retained between operations—and behavior need to stay together, or when several implementations share a meaningful interface, meaning a set of operations callers can rely on. The goal is not fewer lines at any cost: choose the structure that is easiest to understand, test, and change.

## Detailed explanation

A **function** is a named operation called with inputs (arguments) that can return an output or raise an error. A **script** is a program run to perform a task; it can call functions and use classes. Neither necessarily excludes the other.

Suppose an automation script needs to ensure a connector has a nonblank name:

```python
def validate_name(name):
    if not isinstance(name, str) or not name.strip():
        raise ValueError("name must be a non-empty string")
    return name.strip()

print(validate_name("  orders  "))  # orders
```

1. The caller supplies `"  orders  "`. `isinstance` checks that the input is a string; `strip()` removes whitespace at its edges.
2. The stripped value is nonempty, so the function returns `"orders"`. For `"  "` or a non-string input, it raises `ValueError` instead of returning an invalid name. Python's `or` short-circuits, so `strip()` is not called on a non-string.
3. A test can call the function directly and compare the result, or check the exception, without constructing an object. A small command-line entry point can load settings and call it.

A **module** is a Python file containing reusable definitions; a **package** groups related modules under an importable name. For example, put `validate_name` in `pipeline.validation` and import it from both the job entry point and its tests. This avoids copying the rule across jobs, though extra modules can be unnecessary for a tiny one-off script. Imports can execute module-level code, so avoid making network calls or loading secrets just by importing a helper.

Later, the script may need to manage a network client's connection, configuration, and cleanup across several operations. A class could group that state and behavior, making the intended lifecycle easier to find. The trade-off is more structure and indirection: the reader must follow object creation and retained state. Adding a class too early can make a simple flow harder to follow.

Functions are not necessarily stateless or automatically easier to test: they can access global state or perform network calls. Keep dependencies explicit where practical. Equally, a class is not required just because there are several functions: functions can also be combined with data classes or injected dependencies—values or clients passed in by the caller. See [classes and objects](classes-objects-oop.md) and [testing connector automation](../automation/testing-without-real-connectors.md).

**Key takeaway:** Start with a function for a clear input and output; add a class when shared state or a lifecycle earns it.

## Further reading

- [Python tutorial: Defining functions](https://docs.python.org/3/tutorial/controlflow.html) — function inputs, outputs, and behavior.
