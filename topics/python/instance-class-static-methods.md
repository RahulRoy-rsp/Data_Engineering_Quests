# How do instance, class, and static methods differ in Python?

## Interview-ready answer

An **instance method** receives a particular object as `self`, so it can use that object's data. A **class method**, marked `@classmethod`, receives the class as `cls` and is useful for alternative constructors—other ways to create an object. A **static method**, marked `@staticmethod`, receives neither automatically.

A decorator is a callable applied to a function or class at definition time, often to change or register its behavior. For example, a connector's instance method can return its name, a class method can create a connector from configuration, and a static method can check a proposed name. A static method is not mandatory: if a helper has no meaningful connection to the class, a normal module-level function may be clearer.

## Detailed explanation

A **method** is a function defined on a class. The `@...` lines below are **decorators**: they modify how the following function is made available as a method. The names `self` and `cls` are conventions; their binding behavior, not the names themselves, is what matters.

```python
class Connector:
    def __init__(self, name):
        self.name = name

    def label(self):                 # instance method
        return f"Connector: {self.name}"

    @classmethod
    def from_config(cls, config):    # class method
        return cls(config["name"])

    @staticmethod
    def valid_name(name):            # static method
        return bool(name.strip())

item = Connector.from_config({"name": "orders"})
print(item.label())                   # Connector: orders
print(Connector.valid_name("  "))     # False
```

1. `Connector.from_config(...)` supplies `Connector` as `cls`. The method reads the `name` key from the dictionary and calls `cls("orders")`, creating and returning an object. A missing key raises `KeyError`; this example does not validate configuration.
2. `item.label()` supplies `item` as `self`. The method reads that object's `name` and returns the label. Conceptually this call is like `Connector.label(item)`.
3. `Connector.valid_name("  ")` passes only the supplied string. `strip()` removes its whitespace; `bool("")` is `False`. The example assumes a string and does not change the object or class.

More generally, `@decorator` above `def f` is shorthand for assigning `f = decorator(f)` after defining it. For instance, a decorator can wrap a function to record its runtime; that extra behavior also adds overhead and should preserve metadata, commonly with `functools.wraps`. Decorators run when the definition executes, not on every call unless the returned wrapper does so.

The distinction matters with inheritance: if `ChildConnector` inherits `from_config` and calls it, `cls` is `ChildConnector`, so `cls(...)` attempts to construct a child instance. That works only if the child's constructor accepts the supplied arguments; inheritance does not guarantee compatible constructors. Class and static methods can also be accessed through an instance, but a static method still receives no implicit instance, while a class method receives its class.

Choose based on what the operation actually needs: per-object data suggests an instance method; class-dependent construction suggests a class method; a closely related helper needing neither can be static. Avoid class and static methods solely for style: extra structure can make a small script harder to navigate. See [classes and objects](classes-objects-oop.md).

**Key takeaway:** Choose based on what the method needs: an object, a class, or neither.

## Further reading

- [Python built-ins: classmethod and staticmethod](https://docs.python.org/3/library/functions.html) — their binding behavior and examples.
