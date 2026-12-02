# 29 - super() and Cooperative Multiple Inheritance

## Prerequisite

From the MRO lesson:

```text
Python uses Method Resolution Order (MRO)
to search for methods and attributes.
```

Example:

```python
class A:
    pass

class B(A):
    pass

class C(B):
    pass
```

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

We also learned:

```python
super()
```

follows the MRO.

Natural Question:

```text
What exactly is super()?

Does it mean:

"Call Parent Class"?

If not, why does it work?
```

---

# The Biggest Misconception

Most developers think:

```text
super()

=

Call Parent Class
```

This is not accurate.

---

More precise:

```text
super()

=

Continue Searching Along MRO
```

---

This distinction becomes important in:

```text
Multiple Inheritance
```

---

# First Example

```python
class A:

    def greet(self):

        print("A")
```

---

```python
class B(A):

    def greet(self):

        print("B")

        super().greet()
```

---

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

Many people conclude:

```text
super()

called parent class A
```

Looks true.

But that's only because:

```text
Parent Class

=

Next Class In MRO
```

in this example.

---

# What super() Really Means

MRO:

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

inside:

```python
B.greet()
```

it means:

```text
Continue searching after B
```

---

Python finds:

```text
A.greet()
```

and calls it.

---

Mental Model:

```text
super()

does not mean:

Call Parent

Instead:

Continue MRO Lookup
```

---

# Why This Difference Matters

Single inheritance hides the distinction.

Multiple inheritance reveals it.

---

# Multiple Inheritance Example

```python
class A:

    def greet(self):

        print("A")
```

---

```python
class B(A):

    def greet(self):

        print("B")

        super().greet()
```

---

```python
class C(A):

    def greet(self):

        print("C")

        super().greet()
```

---

```python
class D(B, C):

    def greet(self):

        print("D")

        super().greet()
```

---

# MRO

Check:

```python
D.__mro__
```

Result:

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

# Execution

Call:

```python
D().greet()
```

---

Output:

```text
D

B

C

A
```

---

Why?

Let's follow MRO.

---

Step 1

```text
D.greet()
```

prints:

```text
D
```

Then:

```python
super()
```

continues after:

```text
D
```

---

Step 2

Find:

```text
B.greet()
```

prints:

```text
B
```

Then:

```python
super()
```

continues after:

```text
B
```

---

Step 3

Find:

```text
C.greet()
```

prints:

```text
C
```

Then:

```python
super()
```

continues after:

```text
C
```

---

Step 4

Find:

```text
A.greet()
```

prints:

```text
A
```

---

Done.

---

# Visual

```text
MRO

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

Each:

```python
super()
```

means:

```text
Continue Down This Path
```

---

# Why Not Call Parent Directly?

Many beginners write:

```python
class B(A):

    def greet(self):

        A.greet(self)
```

Works in simple inheritance.

---

Problem:

```text
Breaks Cooperative Inheritance
```

---

# Example

```python
class D(B,C):
    pass
```

Suppose:

```python
B.greet()
```

calls:

```python
A.greet(self)
```

directly.

---

Then:

```text
C.greet()
```

may never execute.

---

You have bypassed:

```text
MRO
```

and hardcoded:

```text
Jump Directly To A
```

---

# The Cooperative Model

Every class should do:

```python
super().method()
```

never:

```python
Parent.method(self)
```

unless you intentionally want to bypass MRO.

---

Mental Model:

```text
Each Class

does its work

↓

passes control

to next class in MRO
```

---

Like a relay race.

---

# Relay Race Analogy

Imagine:

```text
D

↓

B

↓

C

↓

A
```

Each runner:

```text
Do Your Part

↓

Pass Baton
```

using:

```python
super()
```

---

If one runner jumps directly:

```text
B

↓

A
```

then:

```text
C gets skipped
```

---

# super() Is Dynamic

Another powerful feature.

Suppose:

```python
class X:
    pass

class Y:
    pass
```

---

```python
class Z(X,Y):
    pass
```

MRO:

```text
Z

↓

X

↓

Y
```

---

Change inheritance:

```python
class Z(Y,X):
    pass
```

Now MRO:

```text
Z

↓

Y

↓

X
```

---

The same:

```python
super()
```

call automatically follows the new order.

---

Direct parent calls cannot do that.

---

# Constructors And super()

Most common usage:

```python
class Person:

    def __init__(self,name):

        self.name = name
```

---

```python
class Employee(Person):

    def __init__(
        self,
        name,
        employee_id
    ):

        super().__init__(name)

        self.employee_id = employee_id
```

---

Call:

```python
Employee(
    "Dedeepya",
    101
)
```

---

Execution:

```text
Employee.__init__()

↓

Person.__init__()

↓

Return

↓

Employee Continues
```

---

This ensures:

```text
Base Class Initialization

still happens.
```

---

# object And super()

Remember:

```text
Every Class

ultimately inherits

object
```

---

MRO always ends with:

```text
object
```

---

Example:

```python
Person

↓

object
```

---

Eventually:

```python
super()
```

reaches:

```text
object
```

and lookup stops.

---

# super() And __new__()

Works for:

```python
__new__()
```

too.

---

Example:

```python
class Person:

    def __new__(cls):

        return super().__new__(cls)
```

---

This calls:

```python
object.__new__()
```

through MRO.

---

# Relationship To Previous Lessons

MRO lesson:

```text
MRO determines search order.
```

---

This lesson:

```text
super()

navigates that order.
```

---

Mental Model:

```text
MRO

creates path
```

---

```text
super()

travels path
```

---

# Quick Summary

## super()

```text
Continue lookup along MRO.
```

---

NOT:

```text
Call Parent Class
```

---

## Cooperative Inheritance

```text
Every class does work

then calls super().
```

---

## Benefit

```text
Works correctly with
multiple inheritance.
```

---

# Golden Mental Models

## Mental Model 1

```text
super()

means:

Continue Searching Along MRO.
```

---

## Mental Model 2

```text
MRO defines path.

super() follows path.
```

---

## Mental Model 3

```text
Direct parent calls bypass MRO.
```

---

## Mental Model 4

```text
Multiple inheritance is the reason
super() exists.
```

---

## Mental Model 5

```text
Every class should cooperate
by calling super().
```

---

## Mental Model 6

```text
super() is dynamic.

ParentClass.method(self)
is static.
```

---

## Mental Model 7

```text
In relay-race terms:

Do your work.

Pass baton.

super() passes the baton.
```

---

# Complete Picture

```python
class D(B,C):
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

Execution:

```text
D.greet()

↓

super()

↓

B.greet()

↓

super()

↓

C.greet()

↓

super()

↓

A.greet()

↓

Done
```

---

# Golden Rule

```text
super() does not mean
"call the parent class."

It means:

"continue method lookup using the
next class in the Method Resolution Order."

MRO defines the path and super()
moves along that path.

This allows multiple inheritance to work
correctly through cooperative method calls.
```
