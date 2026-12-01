# Appendix - Two Different __new__() Calls: Class Creation vs Object Creation

## Common Confusion

After learning:

```python
__new__()

__init__()
```

and

```python
type
```

a very common question is:

```text
When does __new__() run?

Does every class have __new__()?

When I write:

p = Person()

which __new__() gets called?

Is Person() calling the constructor?
```

The confusion comes from the fact that there are actually:

```text
Two Different Creation Processes
```

in Python.

---

# The Big Picture

Python creates:

```text
Classes
```

and

```text
Objects
```

These are two separate operations.

---

# Class Creation

Example:

```python
class Person:
    pass
```

Question:

```text
Who creates the Person class object?
```

Answer:

```text
type
```

---

Mental Model:

```text
type.__new__()

↓

Person Class Object
```

---

# Object Creation

Later:

```python
p = Person()
```

Question:

```text
Who creates the Person instance?
```

Answer:

```text
Person.__new__()
```

---

Mental Model:

```text
Person.__new__()

↓

Person Instance
```

---

# Two Different __new__ Calls

This is the key insight.

---

## Class Level

When Python executes:

```python
class Person:
    pass
```

it eventually performs something similar to:

```python
Person = type(
    "Person",
    (),
    {}
)
```

Internally:

```text
type.__new__()
```

creates:

```text
Person Class Object
```

---

## Object Level

When Python executes:

```python
p = Person()
```

it performs:

```text
Person.__new__(Person)
```

which creates:

```text
Person Instance
```

---

# Visual Model

```text
type.__new__()
        ↓
     Person
        ↓
Person.__new__()
        ↓
        p
```

---

# Does Every Class Have __new__()?

Yes.

Every normal Python class ultimately inherits from:

```python
object
```

---

The base class:

```python
object
```

provides:

```python
object.__new__()

object.__init__()
```

---

Therefore:

```python
class Person:
    pass
```

still has:

```python
__new__()

__init__()
```

available.

---

# Example

```python
class Person:
    pass
```

Conceptually:

```python
class Person:

    __new__ = inherited_from_object

    __init__ = inherited_from_object
```

---

You usually don't see them because they are inherited.

---

# What Happens During p = Person()?

Example:

```python
class Person:
    pass

p = Person()
```

Python roughly performs:

```python
obj = object.__new__(Person)

object.__init__(obj)

p = obj
```

---

Since you did not override:

```python
__new__()

__init__()
```

Python uses the inherited implementations.

---

# Important Distinction

Many tutorials say:

```text
__init__ is the constructor.
```

This is a simplification.

Technically:

```text
__new__ creates the object.
```

---

and

```text
__init__ initializes the object.
```

---

A more accurate table:

| Method | Responsibility |
|----------|----------|
| `__new__()` | Create object |
| `__init__()` | Initialize object |

---

# Why Do Beginners Rarely Notice __new__()?

Because:

```python
class Person:

    def __init__(self, name):

        self.name = name
```

works perfectly.

The inherited:

```python
object.__new__()
```

already knows how to create instances.

Most classes only customize:

```python
__init__()
```

---

# Object Creation Pipeline

Example:

```python
class Person:

    def __init__(self, name):

        self.name = name

p = Person("Dedeepya")
```

Internal Flow:

```text
Person()

↓

Person.__new__(Person)

↓

Create Instance

↓

Return Instance

↓

Person.__init__(
    instance,
    "Dedeepya"
)

↓

Initialization Complete
```

---

# Why __new__ Receives cls

Example:

```python
def __new__(cls):
```

At that moment:

```text
No instance exists yet.
```

Therefore:

```text
self cannot exist.
```

Only:

```text
cls
```

is available.

---

# Why __init__ Receives self

When:

```python
__init__()
```

runs:

```text
The instance already exists.
```

because:

```python
__new__()
```

created it.

Therefore:

```python
self
```

can be passed.

---

# Class Creation vs Object Creation

## Class Creation

Example:

```python
class Person:
    pass
```

Pipeline:

```text
Build Namespace

↓

type.__new__()

↓

Create Class Object

↓

Person Exists
```

---

## Object Creation

Example:

```python
p = Person()
```

Pipeline:

```text
Person.__new__()

↓

Create Instance

↓

Person.__init__()

↓

Initialize Instance

↓

p Exists
```

---

# Complete Mental Model

```text
Class Creation

type.__new__()

↓

Person
```

---

```text
Object Creation

Person.__new__()

↓

Person Instance

↓

Person.__init__()

↓

Ready-To-Use Object
```

---

# Golden Mental Models

## Mental Model 1

```text
There are two different creation processes:

Class Creation

and

Object Creation.
```

---

## Mental Model 2

```text
type.__new__()

creates classes.
```

---

## Mental Model 3

```text
Class.__new__()

creates instances.
```

---

## Mental Model 4

```text
Every class has __new__() and __init__(),

either inherited or overridden.
```

---

## Mental Model 5

```text
__new__()

creates

__init__()

configures
```

---

## Mental Model 6

```text
Person()

does not directly invoke __init__().

It first invokes __new__().
```

---

## Mental Model 7

```text
If __new__ does not return an instance,

__init__ never runs.
```

---

# Ultimate Picture

```text
type.__new__()
        ↓
     Person
        ↓
Person.__new__()
        ↓
   Instance
        ↓
Person.__init__()
        ↓
 Ready Object
```

---

# Golden Rule

```text
Python performs class creation and object
creation as two separate processes.

type.__new__() creates class objects.

Class.__new__() creates instance objects.

Every class has a __new__() method
(inherited from object unless overridden).

When Person() is executed, Python first
calls __new__() to create the instance and
then calls __init__() to initialize it.
```
