# 24 - __new__ vs __init__ and Object Creation

## Prerequisite

From previous lessons:

```text
Classes create objects.

Objects are instances of classes.

Classes themselves are objects.

The default metaclass is type.
```

Natural Question:

```python
p = Person()
```

What exactly happens here?

Most developers know:

```python
__init__()
```

but there is another method that runs before it:

```python
__new__()
```

Understanding the difference is essential for understanding object creation.

---

# The Big Idea

Object creation happens in two phases.

---

## Phase 1

```text
Create Object
```

Responsible method:

```python
__new__()
```

---

## Phase 2

```text
Initialize Object
```

Responsible method:

```python
__init__()
```

---

Mental Model:

```text
Build House

↓

Furnish House
```

---

```text
__new__()

↓

Build House
```

---

```text
__init__()

↓

Furnish House
```

---

# The Biggest Misconception

Many beginners think:

```text
Person()

↓

__init__()

↓

Object Created
```

This is incorrect.

---

Actual Flow:

```text
Person()

↓

__new__()

↓

Object Created

↓

__init__()

↓

Object Initialized
```

---

# First Example

```python
class Person:

    def __new__(cls):

        print("__new__")

        return super().__new__(cls)

    def __init__(self):

        print("__init__")
```

Create:

```python
p = Person()
```

Output:

```text
__new__

__init__
```

---

# What Happens Internally?

Step 1:

```python
Person()
```

calls:

```python
Person.__new__(Person)
```

---

Step 2:

```python
__new__()
```

creates the instance.

---

Step 3:

The instance is returned.

---

Step 4:

Python calls:

```python
Person.__init__(instance)
```

---

Step 5:

Object becomes fully initialized.

---

# Visual Model

```text
Person()

↓

Person.__new__()

↓

Instance Created

↓

Person.__init__()

↓

Instance Initialized
```

---

# Understanding __new__()

Signature:

```python
def __new__(cls):
```

Notice:

```text
cls

not

self
```

---

Why?

Because:

```text
The instance does not exist yet.
```

Python cannot pass:

```python
self
```

until an object has been created.

---

# Understanding __init__()

Signature:

```python
def __init__(self):
```

Now:

```text
self exists
```

because:

```python
__new__()
```

already created it.

---

Mental Model

```text
__new__()

receives class

creates object
```

---

```text
__init__()

receives object

configures object
```

---

# What Must __new__ Return?

Very important:

```python
__new__()
```

must return:

```text
An Object
```

Usually:

```python
return super().__new__(cls)
```

---

Example:

```python
class Person:

    def __new__(cls):

        return super().__new__(cls)
```

Correct.

---

# If __new__ Returns None

Example:

```python
class Person:

    def __new__(cls):

        return None

    def __init__(self):

        print("Init")
```

Create:

```python
p = Person()
```

Result:

```python
None
```

and:

```text
__init__()
```

never executes.

---

Why?

Because:

```text
No instance was created.
```

---

# Important Insight

Technically:

```text
__init__()

is NOT the constructor.
```

---

Most tutorials simplify and call it:

```text
Constructor
```

but the more accurate statement is:

```text
__new__()

creates the object
```

---

```text
__init__()

initializes the object
```

---

Table:

| Method | Responsibility |
|----------|----------|
| `__new__()` | Create object |
| `__init__()` | Initialize object |

---

# Why Do Most Classes Only Define __init__()?

Because Python already provides:

```python
object.__new__()
```

which knows how to create ordinary objects.

---

Example:

```python
class Person:

    def __init__(self, name):

        self.name = name
```

This is enough for most programs.

---

Mental Model:

```text
Create Instance

↓

Default object.__new__()

↓

Initialize Instance

↓

Custom __init__()
```

---

# When Do We Override __new__()?

Rarely.

Usually only for advanced object-creation control.

---

# Use Case 1 - Immutable Types

Examples:

```python
int

str

tuple
```

These are immutable.

Their contents must be determined when the object is created.

---

Example:

```python
class UpperStr(str):

    def __new__(cls, value):

        return super().__new__(
            cls,
            value.upper()
        )
```

Usage:

```python
s = UpperStr("hello")
```

Result:

```python
HELLO
```

---

Why use:

```python
__new__()
```

instead of:

```python
__init__()
```

?

Because:

```text
The string value must be fixed
at creation time.
```

---

# Use Case 2 - Singleton Pattern

Suppose:

```text
Only one instance should ever exist.
```

Example:

```python
class Singleton:

    _instance = None

    def __new__(cls):

        if cls._instance is None:

            cls._instance = \
                super().__new__(cls)

        return cls._instance
```

---

Create:

```python
a = Singleton()

b = Singleton()
```

Check:

```python
a is b
```

Result:

```python
True
```

---

Why?

Because:

```text
__new__()

returned the existing object.
```

---

# Huge Insight

Unlike:

```python
__init__()
```

which receives an existing object,

```python
__new__()
```

can decide:

```text
Create New Object
```

or

```text
Return Existing Object
```

---

# Relationship To Class Creation

From the metaclass lessons:

```text
type.__new__()

creates classes
```

---

Current lesson:

```text
Class.__new__()

creates instances
```

---

Mental Model:

```text
Class Creation

type.__new__()

↓

Class Object
```

---

```text
Object Creation

Class.__new__()

↓

Instance Object
```

---

# Complete Object Creation Timeline

Example:

```python
p = Person("Dedeepya")
```

Python performs approximately:

```text
Call Person()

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

# Class Creation vs Object Creation

These are different processes.

---

## Class Creation

Example:

```python
class Person:
    pass
```

Flow:

```text
Build Namespace

↓

type.__new__()

↓

Class Object

↓

Person Exists
```

---

## Object Creation

Example:

```python
p = Person()
```

Flow:

```text
Person.__new__()

↓

Instance Created

↓

Person.__init__()

↓

Instance Initialized
```

---

# Quick Summary

## __new__()

```text
Creates object.

Receives class.

Returns object.
```

---

## __init__()

```text
Initializes object.

Receives instance.

Returns None.
```

---

## Order

```text
__new__()

↓

__init__()
```

---

# Golden Mental Models

## Mental Model 1

```text
Object Creation

=

Creation

+

Initialization
```

---

## Mental Model 2

```text
__new__()

Creates Object
```

---

## Mental Model 3

```text
__init__()

Initializes Object
```

---

## Mental Model 4

```text
__new__ runs before __init__.
```

---

## Mental Model 5

```text
If __new__ does not return an object,
__init__ never runs.
```

---

## Mental Model 6

```text
__init__ is not the true constructor.

__new__ is.
```

---

## Mental Model 7

```text
Most classes customize __init__.

Few classes customize __new__.
```

---

## Mental Model 8

```text
type.__new__()

creates classes.

Class.__new__()

creates instances.
```

---

# Complete Picture

```text
type.__new__()

↓

Person Class
```

---

```text
Person()

↓

Person.__new__()

↓

Instance Created

↓

Person.__init__()

↓

Instance Initialized
```

---

# Golden Rule

```text
Object creation in Python occurs in two phases.

__new__ creates and returns the object.

__init__ initializes the already-created object.

__new__ runs first and __init__ runs second.

Most classes only customize __init__, while
__new__ is used for advanced object-creation
control such as immutable types, singletons,
object caching, and custom instance creation.
```
