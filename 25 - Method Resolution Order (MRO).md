# 25 - Method Resolution Order (MRO)

## Prerequisite

From previous lessons:

```text
Objects access methods through
attribute lookup.

Classes can inherit from other classes.

Methods can be inherited.
```

Example:

```python
class Animal:

    def speak(self):

        print("Animal")
```

```python
class Dog(Animal):
    pass
```

When:

```python
d = Dog()

d.speak()
```

Python finds:

```text
speak()
```

inside:

```text
Animal
```

because:

```text
Dog inherited from Animal.
```

---

# The Big Question

Inheritance is simple when there is:

```text
One Parent Class
```

But what happens when there are:

```text
Multiple Parent Classes?
```

Example:

```python
class A:

    def speak(self):
        print("A")
```

```python
class B:

    def speak(self):
        print("B")
```

```python
class C(A, B):
    pass
```

Now:

```python
C().speak()
```

Output:

```text
A
```

Question:

```text
Why A?

Why not B?
```

The answer is:

```text
Method Resolution Order (MRO)
```

---

# What Is MRO?

MRO stands for:

```text
Method Resolution Order
```

Definition:

```text
The order in which Python searches
classes while looking for attributes
and methods.
```

---

Mental Model:

```text
Lookup Roadmap

for

Methods
Attributes
Descriptors
super()
```

---

# Single Inheritance Example

```python
class Animal:

    def speak(self):

        print("Animal")
```

```python
class Dog(Animal):
    pass
```

Call:

```python
Dog().speak()
```

Python searches:

```text
Dog
```

No method found.

↓

```text
Animal
```

Found.

↓

Stop Searching.
```

---

# Search Order

Mental Model:

```text
Current Class

↓

Parent Class

↓

object
```

---

Example:

```python
Dog.__mro__
```

Output:

```text
(
 Dog,
 Animal,
 object
)
```

This is the actual search path.

---

# Multiple Inheritance

Now consider:

```python
class A:

    def speak(self):
        print("A")
```

```python
class B:

    def speak(self):
        print("B")
```

```python
class C(A, B):
    pass
```

Call:

```python
C().speak()
```

Output:

```text
A
```

---

Why?

Because:

```python
C.__mro__
```

returns:

```text
(
 C,
 A,
 B,
 object
)
```

---

Python searches:

```text
C
```

↓

```text
A
```

↓

```text
B
```

↓

```text
object
```

Method found in:

```text
A
```

Search stops.

---

# Inspecting MRO

Every class provides:

```python
__mro__
```

Example:

```python
print(C.__mro__)
```

or:

```python
print(C.mro())
```

Both show:

```text
The lookup order.
```

---

# Mental Model

Think:

```text
MRO

=

Python's Attribute Search Order
```

---

# Why MRO Exists

Suppose Python did not define a strict order.

Example:

```python
class A:

    def speak(self):
        print("A")
```

```python
class B:

    def speak(self):
        print("B")
```

```python
class C(A, B):
        pass
```

Which method should run?

```text
A.speak() ?

or

B.speak() ?
```

Without MRO:

```text
Behavior would be ambiguous.
```

---

# The Diamond Problem

This is the classic inheritance problem.

Example:

```python
class A:

    def speak(self):

        print("A")
```

```python
class B(A):
    pass
```

```python
class C(A):
    pass
```

```python
class D(B, C):
    pass
```

Inheritance diagram:

```text
      A
     / \
    /   \
   B     C
    \   /
     \ /
      D
```

This is called:

```text
Diamond Inheritance
```

---

Question:

```text
How should Python search?
```

---

Should it do:

```text
D

↓

B

↓

A

↓

C

↓

A
```

?

That would visit:

```text
A twice
```

which creates problems.

---

# Python's Solution

Python computes:

```text
A Linear Search Order
```

where:

```text
Every Class Appears Once
```

---

Check:

```python
D.__mro__
```

Result:

```text
(
 D,
 B,
 C,
 A,
 object
)
```

---

Search Order:

```text
D

↓

B

↓

C

↓

A

↓

object
```

No class is visited twice.

---

# C3 Linearization

The algorithm Python uses is:

```text
C3 Linearization
```

Its goals:

```text
Predictable

Consistent

No Duplicates

Respects Inheritance Rules
```

---

Important:

```text
You do NOT need to memorize
the algorithm.
```

---

Just remember:

```text
Python computes a deterministic
search order.
```

---

# MRO Is Not Only About Methods

Example:

```python
class A:

    species = "Animal"
```

```python
class B(A):
    pass
```

Access:

```python
B().species
```

Python searches using:

```text
MRO
```

not just for methods.

---

Therefore MRO affects:

```text
Methods

Class Attributes

Descriptors

Properties

Class Variables
```

Anything resolved through class lookup.

---

# The Biggest super() Misconception

Many developers believe:

```text
super()

means

Parent Class
```

Not exactly.

---

More accurate:

```text
super()

means

Continue Searching Along MRO
```

---

# Example

```python
class A:

    def greet(self):

        print("A")
```

```python
class B(A):

    def greet(self):

        print("B")

        super().greet()
```

Call:

```python
B().greet()
```

Output:

```text
B

A
```

---

Why?

Because MRO is:

```text
B

↓

A

↓

object
```

---

When Python executes:

```python
super().greet()
```

it means:

```text
Continue lookup after B.
```

Python finds:

```text
A.greet()
```

and executes it.

---

# super() In Multiple Inheritance

Example:

```python
class A:

    def greet(self):

        print("A")
```

```python
class B(A):

    def greet(self):

        print("B")

        super().greet()
```

```python
class C(B):

    def greet(self):

        print("C")

        super().greet()
```

Call:

```python
C().greet()
```

Output:

```text
C

B

A
```

---

MRO:

```text
C

↓

B

↓

A

↓

object
```

Each class cooperates using:

```python
super()
```

---

# Why super() Is Important

Without:

```python
super()
```

multiple inheritance can become messy.

Methods may:

```text
Run Multiple Times

or

Be Skipped
```

---

With:

```python
super()
```

every class follows the MRO chain.

---

# Relationship To Attribute Lookup

Earlier we learned:

```text
obj.attr

↓

__getattribute__()
```

Now we can refine the model.

---

Attribute Lookup:

```text
Check Instance Dictionary

↓

Check Current Class

↓

Check Parent Classes
using MRO

↓

Check object

↓

AttributeError
```

---

MRO is therefore a major part of:

```text
Attribute Resolution
```

---

# Relationship To Previous Lessons

Previous Lessons:

```text
Descriptors

Attribute Lookup

Classes

Inheritance
```

This lesson explains:

```text
How Python walks through
the inheritance hierarchy.
```

---

# Quick Summary

## MRO

```text
Method Resolution Order
```

---

Purpose:

```text
Define lookup order for
methods and attributes.
```

---

## Inspect MRO

```python
Class.__mro__
```

or

```python
Class.mro()
```

---

## Search Pattern

```text
Current Class

↓

Parent Classes

↓

object
```

according to MRO.

---

## super()

```text
Continue lookup using MRO.
```

Not simply:

```text
Call Parent Class
```

---

# Golden Mental Models

## Mental Model 1

```text
MRO

=

Python's attribute search path.
```

---

## Mental Model 2

```text
MRO affects methods,
attributes,
descriptors,
properties,
and class variables.
```

---

## Mental Model 3

```text
Multiple inheritance requires
a predictable lookup order.
```

---

## Mental Model 4

```python
Class.__mro__
```

shows the exact order Python uses.
```

---

## Mental Model 5

```text
super()

does not mean:

Parent Class

It means:

Next Class In MRO
```

---

## Mental Model 6

```text
Diamond inheritance is the reason
MRO exists.
```

---

## Mental Model 7

```text
Python uses C3 Linearization
to compute MRO.
```

---

## Mental Model 8

```text
Python stops searching as soon as
the requested attribute is found.
```

---

# Complete Picture

Example:

```python
class D(B, C):
    pass
```

MRO:

```text
D

↓

B

↓

C

↓

A

↓

object
```

---

Attribute Lookup:

```python
obj.attr
```

becomes:

```text
Instance Dictionary

↓

D

↓

B

↓

C

↓

A

↓

object
```

---

Method Lookup:

```python
obj.method()
```

uses exactly the same search order.

---

# Golden Rule

```text
Method Resolution Order (MRO) defines the
exact order Python follows when searching
for methods and attributes.

MRO is especially important in multiple
inheritance and controls the behavior of
attribute lookup and super().

super() means "continue searching using
the next class in the MRO", not simply
"call the parent class".
```
