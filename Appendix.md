# Appendix - Python's Protocol-Based Design Philosophy

## A Common Misconception

When we learn about iterables and iterators, it is tempting to think:

```text
Python checks:

"Is this object an instance of Iterable?"
```

or

```text
"Is this object an instance of Iterator?"
```

This is NOT how Python typically thinks.

---

# The Python Way

Python focuses on:

```text
Behavior

not

Inheritance
```

Python usually asks:

```text
Can you provide the required behavior?
```

rather than:

```text
What class are you?
```

This design philosophy is called:

```text
Duck Typing
```

Famous quote:

```text
"If it walks like a duck
and quacks like a duck,
it is a duck."
```

Meaning:

```text
Python cares about what you can do,
not what you are.
```

---

# Iterable Protocol

When Python sees:

```python
for x in obj:
```

it does NOT primarily ask:

```text
Is obj an instance of Iterable?
```

Instead it asks:

```text
Can I call __iter__() ?
```

If yes:

```text
obj behaves like an iterable.
```

---

Example:

```python
class Numbers:

    def __iter__(self):

        return iter([1, 2, 3])
```

Usage:

```python
for x in Numbers():
    print(x)
```

Works.

Why?

Because:

```python
__iter__()
```

exists.

---

Mental Model:

```text
Iterable

=

Object that provides

__iter__()
```

---

# Iterator Protocol

Similarly:

```python
it = iter(obj)
```

returns an iterator.

Python does NOT primarily ask:

```text
Is this an Iterator class?
```

Instead:

```text
Can I call __next__() ?
```

If yes:

```text
it behaves like an iterator.
```

---

Mental Model:

```text
Iterator

=

Object that provides

__next__()
```

---

# What Python Actually Does

When Python executes:

```python
for x in obj:
```

Think:

```text
Step 1

obj.__iter__()

↓

Iterator
```

Then:

```text
Step 2

iterator.__next__()

↓

Next Value
```

Repeated until:

```python
StopIteration
```

is raised.

---

# The Key Distinction

Do NOT think:

```text
Iterable

IS-A

Iterable Class
```

Think:

```text
Iterable

Provides

__iter__()
```

---

Do NOT think:

```text
Iterator

IS-A

Iterator Class
```

Think:

```text
Iterator

Provides

__next__()
```

---

# Why collections.abc Exists

Python does provide:

```python
from collections.abc import Iterable
from collections.abc import Iterator
```

Example:

```python
isinstance([1, 2, 3], Iterable)
```

This is useful for:

```text
Documentation

Type Checking

Validation

Static Analysis
```

However:

```text
for loops do not fundamentally depend
on these inheritance checks.
```

Instead they use:

```python
__iter__()

__next__()
```

protocols.

---

# Python's General Philosophy

You've already seen this pattern multiple times.

## Callable Objects

```python
obj()
```

works because:

```python
__call__()
```

exists.

---

## Iterables

```python
for x in obj
```

works because:

```python
__iter__()
```

exists.

---

## Iterators

```python
next(obj)
```

works because:

```python
__next__()
```

exists.

---

## Descriptors

```python
obj.attr
```

can execute logic because:

```python
__get__()
```

exists.

---

## Context Managers

```python
with obj:
```

works because:

```python
__enter__()

__exit__()
```

exist.

---

# Ultimate Mental Model

Python frequently uses:

```text
Protocol

=

A set of special methods
that define behavior.
```

Examples:

```text
Callable Protocol

    __call__()
```

```text
Iterator Protocol

    __next__()
```

```text
Iterable Protocol

    __iter__()
```

```text
Descriptor Protocol

    __get__()
    __set__()
    __delete__()
```

```text
Context Manager Protocol

    __enter__()
    __exit__()
```

---

# Golden Rule

```text
Python primarily checks behavior,
not inheritance.

An object is considered iterable if it
provides __iter__().

An object is considered an iterator if it
provides __next__().

Protocols define behavior through
special methods.
```
