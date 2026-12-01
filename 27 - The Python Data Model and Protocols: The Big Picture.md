# 27 - The Python Data Model and Protocols: The Big Picture

## Prerequisite

From previous lessons, you've repeatedly seen a pattern:

```text
Operation

↓

Special Method

↓

Behavior
```

Examples:

```python
obj()
```

↓

```python
__call__()
```

---

```python
a + b
```

↓

```python
__add__()
```

---

```python
for x in obj
```

↓

```python
__iter__()
__next__()
```

---

```python
with obj
```

↓

```python
__enter__()
__exit__()
```

---

Natural Question:

```text
Why does Python use these special methods
everywhere?

What is the unifying idea behind them?
```

The answer is:

```text
The Python Data Model
```

and

```text
Protocols
```

---

# The Big Idea

Python does not primarily care about:

```text
What class are you?
```

Python cares about:

```text
What behavior do you provide?
```

This is the philosophy behind:

```text
Duck Typing
```

---

Mental Model:

```text
Provide Behavior

↓

Python Uses You
```

---

# What Is A Protocol?

Definition:

```text
A protocol is a set of special methods
that define a behavior.
```

---

Example

Callable Protocol:

```python
__call__()
```

If an object provides:

```python
__call__()
```

Python allows:

```python
obj()
```

---

Python does not ask:

```text
Are you a function?
```

Instead:

```text
Can you behave like one?
```

---

# Example: Callable Protocol

Object:

```python
class Adder:

    def __call__(self, x, y):

        return x + y
```

---

Usage:

```python
a = Adder()

a(2, 3)
```

Output:

```python
5
```

---

Mental Model:

```text
obj()

↓

obj.__call__()
```

---

# Example: Iterable Protocol

To support:

```python
for x in obj
```

Python expects:

```python
__iter__()
```

---

Example:

```python
class Numbers:

    def __iter__(self):

        return iter([1,2,3])
```

Usage:

```python
for x in Numbers():
    print(x)
```

Works because:

```text
Iterable Protocol
```

is satisfied.

---

Mental Model:

```text
for x in obj

↓

obj.__iter__()
```

---

# Example: Iterator Protocol

To support:

```python
next(obj)
```

Python expects:

```python
__next__()
```

---

Mental Model:

```text
next(obj)

↓

obj.__next__()
```

---

# Example: Context Manager Protocol

To support:

```python
with obj:
```

Python expects:

```python
__enter__()

__exit__()
```

---

Mental Model:

```text
with obj

↓

obj.__enter__()

↓

Block Executes

↓

obj.__exit__()
```

---

# Example: Descriptor Protocol

To customize:

```python
obj.attr
```

Python expects:

```python
__get__()
```

---

Optional:

```python
__set__()

__delete__()
```

---

Mental Model:

```text
obj.attr

↓

descriptor.__get__()
```

---

# Example: Container Protocol

Question:

```python
len(obj)
```

How does Python know what to do?

Answer:

```python
__len__()
```

---

Example:

```python
class Bag:

    def __len__(self):

        return 5
```

Usage:

```python
len(Bag())
```

Output:

```python
5
```

---

Mental Model:

```text
len(obj)

↓

obj.__len__()
```

---

# Example: Indexing Protocol

Question:

```python
obj[0]
```

How does this work?

Answer:

```python
__getitem__()
```

---

Example:

```python
class Numbers:

    def __getitem__(self, index):

        return index * 10
```

Usage:

```python
nums[3]
```

Output:

```python
30
```

---

Mental Model:

```text
obj[index]

↓

obj.__getitem__(index)
```

---

# Example: Membership Protocol

Question:

```python
"value" in obj
```

How does Python evaluate this?

Answer:

```python
__contains__()
```

---

Example:

```python
class Numbers:

    def __contains__(self, item):

        return item == 10
```

Usage:

```python
10 in Numbers()
```

Result:

```python
True
```

---

Mental Model:

```text
value in obj

↓

obj.__contains__(value)
```

---

# Example: String Representation Protocol

Question:

```python
print(obj)
```

How does Python generate text?

Answer:

```python
__str__()
```

---

Example:

```python
class Person:

    def __str__(self):

        return "Person Object"
```

---

Usage:

```python
print(Person())
```

Output:

```text
Person Object
```

---

# Operator Protocols

Python operators are implemented through protocols.

---

Question:

```python
a + b
```

What happens?

Answer:

```python
a.__add__(b)
```

---

Question:

```python
a - b
```

Answer:

```python
a.__sub__(b)
```

---

Question:

```python
a * b
```

Answer:

```python
a.__mul__(b)
```

---

Mental Model:

```text
Operators

↓

Method Calls
```

---

# The Core Pattern

Everything you've learned follows the same principle.

---

Behavior:

```python
obj()
```

↓

Protocol:

```python
__call__()
```

---

Behavior:

```python
obj.attr
```

↓

Protocol:

```python
__getattribute__()
```

---

Behavior:

```python
next(obj)
```

↓

Protocol:

```python
__next__()
```

---

Behavior:

```python
with obj
```

↓

Protocol:

```python
__enter__()
__exit__()
```

---

Behavior:

```python
len(obj)
```

↓

Protocol:

```python
__len__()
```

---

# Python's Design Philosophy

Many languages ask:

```text
What class are you?
```

Python often asks:

```text
What behavior do you support?
```

---

Example:

Python does not ask:

```text
Are you a list?
```

for:

```python
for x in obj
```

---

Instead:

```text
Do you provide __iter__() ?
```

---

This idea appears everywhere.

---

# Protocol Thinking

When you see:

```python
something(...)
```

Think:

```text
Which protocol is being used?
```

---

Example:

```python
for x in obj
```

Think:

```text
Iteration Protocol

↓

__iter__()

↓

__next__()
```

---

Example:

```python
with obj
```

Think:

```text
Context Manager Protocol

↓

__enter__()

↓

__exit__()
```

---

# Relationship To Everything Learned

Descriptors:

```text
A Protocol
```

---

Context Managers:

```text
A Protocol
```

---

Iterators:

```text
A Protocol
```

---

Generators:

```text
Iterator Protocol
implemented automatically.
```

---

Methods:

```text
Descriptor Protocol
in action.
```

---

Everything is really one idea:

```text
Behavior Through Protocols.
```

---

# Common Protocols

| Behavior | Special Method |
|-----------|-------------|
| `obj()` | `__call__()` |
| `obj.attr` | `__getattribute__()` |
| `a + b` | `__add__()` |
| `len(obj)` | `__len__()` |
| `obj[i]` | `__getitem__()` |
| `x in obj` | `__contains__()` |
| `for x in obj` | `__iter__()` |
| `next(obj)` | `__next__()` |
| `with obj` | `__enter__()`, `__exit__()` |
| `print(obj)` | `__str__()` |

---

# Quick Summary

## Protocol

```text
A collection of special methods that
define a behavior.
```

---

## Python Data Model

```text
The set of protocols that define how
objects behave inside Python.
```

---

## Core Principle

```text
Behavior

↓

Protocol

↓

Special Methods
```

---

# Golden Mental Models

## Mental Model 1

```text
Python behavior is implemented
through protocols.
```

---

## Mental Model 2

```text
Protocols are implemented using
special methods.
```

---

## Mental Model 3

```text
Python focuses on behavior,
not inheritance.
```

---

## Mental Model 4

```text
Whenever you see Python syntax,

ask:

Which special method is being called?
```

---

## Mental Model 5

```text
Most Python magic is actually
protocol dispatch.
```

---

## Mental Model 6

```text
Protocols unify functions,
operators,
iterators,
descriptors,
context managers,
and classes.
```

---

# Complete Picture

```text
Python Syntax

↓

Protocol

↓

Special Method

↓

Object Behavior
```

Examples:

```text
obj()

↓

Callable Protocol

↓

__call__()
```

---

```text
for x in obj

↓

Iterable Protocol

↓

__iter__()
```

---

```text
with obj

↓

Context Manager Protocol

↓

__enter__()
__exit__()
```

---

```text
obj.attr

↓

Attribute Lookup Protocol

↓

__getattribute__()
```

---

# Golden Rule

```text
The Python Data Model is the collection
of protocols that define object behavior.

Python syntax is largely translated into
special method calls.

Understanding the corresponding protocol
behind an operation explains how Python
implements that behavior and allows you
to customize it in your own classes.
```
