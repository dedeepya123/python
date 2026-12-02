# 28 - Magic Methods and Operator Overloading

## Prerequisite

From the Python Data Model lesson:

```text
Python syntax often translates into
special method calls.
```

Examples:

```python
obj()
```

↓

```python
obj.__call__()
```

---

```python
for x in obj
```

↓

```python
obj.__iter__()
```

---

```python
with obj
```

↓

```python
obj.__enter__()
```

---

Natural Question:

```text
How does Python implement:

+

-

*

==

len()

[]

print()
```

The answer is:

```text
Magic Methods
```

also called:

```text
Special Methods

or

Dunder Methods
```

---

# What Are Magic Methods?

Magic methods are methods with names like:

```python
__add__

__len__

__getitem__

__str__
```

They allow Python syntax to interact with your objects.

---

Mental Model:

```text
Python Syntax

↓

Magic Method

↓

Object Behavior
```

---

# Example: Addition

Question:

```python
a + b
```

What actually happens?

Conceptually:

```python
a.__add__(b)
```

---

Example:

```python
print(
    10 .__add__(20)
)
```

Result:

```python
30
```

---

Mental Model:

```text
+

↓

__add__()
```

---

# Creating Our Own +

Example:

```python
class Vector:

    def __init__(self, x):

        self.x = x

    def __add__(self, other):

        return Vector(
            self.x + other.x
        )
```

Usage:

```python
v1 = Vector(10)

v2 = Vector(20)

v3 = v1 + v2
```

Python performs:

```python
v1.__add__(v2)
```

---

# Why This Is Called Operator Overloading

Normally:

```python
+
```

works for:

```python
int

float

str
```

---

We are extending:

```text
The Meaning Of +
```

to our own type.

This is called:

```text
Operator Overloading
```

---

# String Representation

Question:

```python
print(obj)
```

How does Python know what text to display?

---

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

Usage:

```python
print(Person())
```

Output:

```text
Person Object
```

---

Mental Model:

```text
print(obj)

↓

obj.__str__()
```

---

# __repr__()

Python provides another representation.

Example:

```python
repr(obj)
```

↓

```python
obj.__repr__()
```

---

Purpose:

```text
Developer-Friendly Representation
```

---

General Rule

```text
__str__()

Human Friendly
```

---

```text
__repr__()

Developer Friendly
```

---

Example:

```python
class Person:

    def __repr__(self):

        return "Person('Dedeepya')"
```

---

# Equality

Question:

```python
obj1 == obj2
```

How does Python compare objects?

Answer:

```python
__eq__()
```

---

Example:

```python
class Person:

    def __init__(self, name):

        self.name = name

    def __eq__(
        self,
        other
    ):

        return (
            self.name ==
            other.name
        )
```

---

Usage:

```python
Person("A") == Person("A")
```

Result:

```python
True
```

---

Mental Model:

```text
==

↓

__eq__()
```

---

# Less Than

Question:

```python
a < b
```

Answer:

```python
__lt__()
```

---

Example:

```python
class Score:

    def __init__(self, value):

        self.value = value

    def __lt__(
        self,
        other
    ):

        return (
            self.value <
            other.value
        )
```

---

Mental Model:

```text
<

↓

__lt__()
```

---

# Length Protocol

Question:

```python
len(obj)
```

Answer:

```python
__len__()
```

---

Example:

```python
class Team:

    def __len__(self):

        return 5
```

Usage:

```python
len(Team())
```

Output:

```python
5
```

---

# Indexing Protocol

Question:

```python
obj[0]
```

Answer:

```python
__getitem__()
```

---

Example:

```python
class Numbers:

    def __getitem__(
        self,
        index
    ):

        return index * 10
```

---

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

__getitem__()
```

---

# Assignment Through Indexing

Question:

```python
obj[0] = value
```

Answer:

```python
__setitem__()
```

---

Mental Model:

```text
obj[index] = value

↓

__setitem__()
```

---

# Membership Testing

Question:

```python
10 in obj
```

Answer:

```python
__contains__()
```

---

Example:

```python
class Numbers:

    def __contains__(
        self,
        item
    ):

        return item == 10
```

---

Usage:

```python
10 in Numbers()
```

Result:

```python
True
```

---

# Boolean Protocol

Question:

```python
if obj:
```

How does Python decide True or False?

Answer:

```python
__bool__()
```

---

Example:

```python
class User:

    def __bool__(self):

        return False
```

---

Usage:

```python
if User():
```

Result:

```text
False
```

---

Mental Model:

```text
if obj

↓

__bool__()
```

---

# Arithmetic Protocols

Common operators:

| Operator | Method |
|-----------|----------|
| `+` | `__add__()` |
| `-` | `__sub__()` |
| `*` | `__mul__()` |
| `/` | `__truediv__()` |
| `%` | `__mod__()` |

---

Example

```python
a * b
```

↓

```python
a.__mul__(b)
```

---

# Comparison Protocols

| Operator | Method |
|-----------|----------|
| `==` | `__eq__()` |
| `!=` | `__ne__()` |
| `<` | `__lt__()` |
| `<=` | `__le__()` |
| `>` | `__gt__()` |
| `>=` | `__ge__()` |

---

# Container Protocols

| Behavior | Method |
|----------|-----------|
| `len(obj)` | `__len__()` |
| `obj[i]` | `__getitem__()` |
| `obj[i]=x` | `__setitem__()` |
| `x in obj` | `__contains__()` |

---

# Relationship To Previous Lessons

You learned:

```text
Python Syntax

↓

Protocol

↓

Special Method
```

This lesson shows:

```text
Operators

Comparisons

Containers

Printing
```

are all implemented through special methods too.

---

# Quick Summary

## Magic Method

```text
Special method invoked by
Python syntax.
```

---

## Operator Overloading

```text
Customizing operator behavior
for user-defined classes.
```

---

## Examples

```python
+
```

↓

```python
__add__()
```

---

```python
==
```

↓

```python
__eq__()
```

---

```python
len()
```

↓

```python
__len__()
```

---

```python
[]
```

↓

```python
__getitem__()
```

---

# Golden Mental Models

## Mental Model 1

```text
Python syntax is often translated
into special method calls.
```

---

## Mental Model 2

```text
Magic methods implement behavior.
```

---

## Mental Model 3

```text
Operator overloading means
customizing operators for your types.
```

---

## Mental Model 4

```text
print(obj)

↓

__str__()
```

---

## Mental Model 5

```text
obj1 == obj2

↓

__eq__()
```

---

## Mental Model 6

```text
obj[index]

↓

__getitem__()
```

---

## Mental Model 7

```text
Most Python "magic"
is a special method.
```

---

# Complete Picture

```text
Python Syntax

↓

Special Method

↓

Object Behavior
```

Examples:

```text
a + b

↓

__add__()
```

---

```text
print(obj)

↓

__str__()
```

---

```text
len(obj)

↓

__len__()
```

---

```text
obj[i]

↓

__getitem__()
```

---

```text
obj1 == obj2

↓

__eq__()
```

---

# Golden Rule

```text
Magic methods allow Python syntax to
interact with user-defined objects.

Operator overloading is the process of
implementing these special methods to
customize how operators, comparisons,
indexing, printing, and other language
features behave for your classes.
```
