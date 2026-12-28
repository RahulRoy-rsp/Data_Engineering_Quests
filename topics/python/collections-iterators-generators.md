# How do Python collections, iterators, and generators differ?

## Interview-ready answer

A list is an ordered, changeable sequence; a tuple is an ordered sequence whose entries cannot be replaced. A dictionary maps unique keys to values, and a set holds distinct values for membership tests. An iterator produces values one at a time; a generator is a convenient way to create an iterator with `yield`. For example, use a list for a small batch of rows and a generator to process a large file one line at a time. A generator can save memory, but it is normally exhausted after one pass and cannot provide arbitrary indexing like a list.

## Detailed explanation

A **collection** holds values; an **iterable** is something a `for` loop can request values from. A row might represent one order, and its fields might include an identifier and amount.

| Type | Behavior | Useful for |
|---|---|---|
| List | Ordered, mutable; duplicates allowed | A batch you need to inspect or change by position |
| Tuple | Ordered; its references cannot be replaced | A fixed pair such as `(order_id, amount)` |
| Dictionary | Mutable mapping from unique hashable keys to values; preserves insertion order | Looking up a row by ID |
| Set | Mutable collection of distinct hashable values; do not rely on iteration order | Finding unique IDs or testing membership |
| Iterator | Maintains a position and produces the next item on request | Consuming input once without storing all results |
| Generator | An iterator made with `yield` or a generator expression | Transforming a stream lazily |

A tuple can contain a mutable list: tuple immutability does not make nested values immutable. Dictionary keys and set elements must be hashable; ordinary lists are not. An empty set is `set()`, not `{}`, which creates a dictionary.

```python
rows = [(1, 10), (2, 20), (1, 10)]
ids = {row[0] for row in rows}       # {1, 2}
by_id = {row[0]: row[1] for row in rows}  # {1: 10, 2: 20}
amounts = (amount for _, amount in rows)
print(next(amounts))                  # 10
print(list(amounts))                  # [20, 10]
print(list(amounts))                  # []
```

The set removes the repeated ID; the dictionary retains one value per key, with a later value replacing an earlier one. That replacement is not a safe deduplication policy unless it is explicitly intended. The generator does not calculate all amounts when created. `next` consumes the first, the first `list` consumes the remainder, and the second sees an exhausted iterator. A list itself is iterable: `iter(rows)` creates a separate iterator, and a fresh iterator can start again. Once an iterator ends, `next` raises `StopIteration`; a `for` loop handles this automatically.

Lazy processing can reduce peak memory but does not guarantee it: sorting or converting to a list materializes values, and underlying libraries may buffer. A generator tied to an open file must be consumed while that file is open. Use a list when repeated passes, indexing, or an in-memory snapshot matter more than memory.

## Further reading

- [Python tutorial: data structures](https://docs.python.org/3/tutorial/datastructures.html) — lists, tuples, sets, and dictionaries.
- [Python tutorial: iterators and generators](https://docs.python.org/3/tutorial/classes.html#iterators) — iteration protocol, `yield`, and exhaustion.
