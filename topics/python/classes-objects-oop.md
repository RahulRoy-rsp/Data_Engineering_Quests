# What are classes and objects in Python, and when is OOP useful?

## Interview-ready answer

A **class** describes a type of object, including its data and behavior. An **object** is an individual instance created from that class. Object-oriented programming (OOP) organizes programs around objects and can help when several operations need to work with the same related state—the values the object currently holds.

For example, a `Connector` class might describe a source name and provide a method to validate it. One object represents the orders source and another represents customers. Classes can keep richer behavior organized, but for a small stateless task, a simple function may be easier to read and test.

## Detailed explanation

Think of the class as a reusable recipe and the objects as individual things made using that recipe. An **attribute** is a value available through an object, such as its name; a **method** is a function associated with a class that can operate on an object. Each object can hold its own values while using the same methods.

```python
class Connector:
    def __init__(self, name):
        self.name = name

    def is_valid(self):
        return bool(self.name.strip())

orders = Connector("orders")
blank = Connector("  ")
print(orders.is_valid())  # True
print(blank.is_valid())   # False
```

Here is the sequence:

1. `Connector("orders")` creates an instance and calls `__init__` to initialize it. `self` refers to that particular instance; `self.name = name` stores `"orders"` on it.
2. Creating `blank` initializes another instance whose `name` contains two spaces. Its value is separate from `orders.name`.
3. `orders.is_valid()` calls the method with `orders` as `self`. `strip()` removes surrounding whitespace, and `bool(...)` converts the remaining string to `True` if nonempty. Thus the first call is `True`, the second `False`.

This example assumes names are strings; passing `None` would fail because it has no `strip` method. Real input should be checked before relying on that assumption. A class does not automatically validate its data or make attributes private.

This structure becomes useful if a connector also has related validation, status, and lifecycle behavior, such as opening and closing a connection. It may be excessive for a one-line validation used once; a function taking a name may be clearer. Classes introduce object construction and state to follow, while functions can keep data flow explicit. OOP is a tool for organizing code, not a requirement to wrap every operation in a class. See [functions versus classes](functions-vs-classes.md) and [method types](instance-class-static-methods.md).

**Key takeaway:** A class defines shared behavior; each object can hold its own state.

## Further reading

- [Python tutorial: Classes](https://docs.python.org/3/tutorial/classes.html) — instances, methods, attributes, and inheritance.
