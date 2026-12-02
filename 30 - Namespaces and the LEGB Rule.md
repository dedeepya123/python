# 30 - Namespaces and the LEGB Rule

## Prerequisite

From previous lessons:

```text
Objects live on the heap.

Variables store references.

Functions create stack frames.

Closures remember variables from enclosing scopes.
```

Natural Question:

```text
When Python sees a variable name,

how does it find the corresponding object?
```

Example:

```python
x = 10

print(x)
```

How does Python find:

```text
x
```

---

Another example:

```python
x = 10

def fn():

    print(x)
```

How does Python find:

```text
x
```

inside the function?

---

The answer is:

```text
Namespaces

and

The LEGB Rule
```

---

# The Big Idea

A namespace is simply:

```text
A mapping from names to objects.
```

Think:

```text
Dictionary
```

---

Example:

```python
x = 10

name = "Dedeepya"
```

Conceptually:

```python
{
    "x": 10,

    "name": "Dedeepya"
}
```

---

Mental Model:

```text
Namespace

=

Name

↓

Object
```

---

# What Is Stored In A Namespace?

Example:

```python
x = 10
```

Namespace:

```text
"x"

↓

10 Object
```

---

Example:

```python
name = "Dedeepya"
```

Namespace:

```text
"name"

↓

String Object
```

---

Important:

```text
Namespaces store references.

Not copies of objects.
```

---

# Python Has Multiple Namespaces

Common namespaces:

```text
Local

Enclosing

Global

Builtins
```

Python searches them in a specific order.

---

# The LEGB Rule

LEGB stands for:

```text
L = Local

E = Enclosing

G = Global

B = Builtins
```

---

Mental Model:

```text
Python sees a name

↓

Search Local

↓

Search Enclosing

↓

Search Global

↓

Search Builtins

↓

NameError
```

---

# Local Namespace

Local namespace belongs to:

```text
Current Function Call
```

---

Example:

```python
def fn():

    x = 10

    print(x)
```

---

When:

```python
fn()
```

executes:

A stack frame is created.

Inside that frame:

```python
{
    "x": 10
}
```

exists.

---

Mental Model:

```text
Stack Frame

↓

Local Namespace
```

---

# Variable Lookup In Local Scope

Example:

```python
def fn():

    x = 10

    print(x)
```

Lookup:

```text
Search Local Namespace

Found x

Return Value
```

---

# Global Namespace

Variables defined outside functions belong to:

```text
Global Namespace
```

---

Example:

```python
x = 10
```

Conceptually:

```python
Global Namespace

{
    "x": 10
}
```

---

# Local Then Global

Example:

```python
x = 10

def fn():

    print(x)
```

Lookup:

```text
Local Namespace

↓

Not Found

↓

Global Namespace

↓

Found
```

---

Result:

```text
10
```

---

# Enclosing Namespace

This appears with nested functions.

Example:

```python
def outer():

    y = 20

    def inner():

        print(y)

    inner()
```

---

Question:

```text
Where is y?
```

Not local to:

```text
inner
```

---

Not global either.

---

It belongs to:

```text
outer
```

This is called:

```text
Enclosing Scope
```

---

# Lookup Example

```python
def outer():

    y = 20

    def inner():

        print(y)
```

When:

```python
inner()
```

executes:

Search:

```text
Local

↓

Not Found

↓

Enclosing

↓

Found y
```

---

Result:

```text
20
```

---

# Connection To Closures

Remember closures.

Example:

```python
def outer():

    x = 10

    def inner():

        return x

    return inner
```

---

Even after:

```python
outer()
```

finishes,

```text
x
```

remains available.

Why?

Because:

```text
The closure preserves
the enclosing namespace.
```

---

Mental Model:

```text
Closure

↓

Captured Enclosing Variables
```

---

# Builtins Namespace

Suppose:

```python
print("Hello")
```

Question:

```text
Where is print defined?
```

You didn't define it.

---

Python eventually searches:

```text
Builtins Namespace
```

---

Examples:

```python
print

len

range

sum

int

str

list
```

are all builtins.

---

Lookup:

```text
Local

↓

Enclosing

↓

Global

↓

Builtins
```

---

Found:

```text
print
```

---

# NameError

Example:

```python
print(foo)
```

Search:

```text
Local

↓

Enclosing

↓

Global

↓

Builtins

↓

Not Found
```

---

Result:

```python
NameError
```

---

Mental Model:

```text
LEGB Exhausted

↓

NameError
```

---

# Shadowing

Suppose:

```python
x = 10
```

---

Then:

```python
def fn():

    x = 20

    print(x)
```

---

Lookup:

```text
Local

↓

Found x = 20
```

Result:

```text
20
```

---

Global:

```text
x = 10
```

is hidden.

This is called:

```text
Shadowing
```

---

# Global Keyword

Suppose:

```python
x = 10

def fn():

    x = 20
```

Question:

```text
Did we modify the global x?
```

No.

---

We created:

```text
A New Local Variable
```

---

To modify global:

```python
x = 10

def fn():

    global x

    x = 20
```

---

Now:

```text
Assignments affect
global namespace.
```

---

# nonlocal Keyword

Used for:

```text
Enclosing Variables
```

---

Example:

```python
def outer():

    x = 10

    def inner():

        nonlocal x

        x = 20
```

---

Without:

```python
nonlocal
```

Python creates a new local variable.

---

With:

```python
nonlocal
```

Python updates:

```text
Enclosing Variable
```

instead.

---

# The Famous Error

Example:

```python
x = 10

def fn():

    print(x)

    x = 20
```

---

Result:

```python
UnboundLocalError
```

---

Why?

Because Python sees:

```python
x = 20
```

and decides:

```text
x is local
```

for entire function.

---

Now:

```python
print(x)
```

tries to access:

```text
Local x
```

before assignment.

---

Error.

---

Mental Model:

```text
Assignment

↓

Local Variable

↓

Local Used Before Assignment

↓

UnboundLocalError
```

---

# Attribute Lookup vs Variable Lookup

You already know:

```python
obj.attr
```

Lookup Chain:

```text
Instance Dictionary

↓

Class

↓

MRO

↓

AttributeError
```

---

Variable names follow:

```text
Local

↓

Enclosing

↓

Global

↓

Builtins

↓

NameError
```

---

Notice:

```text
Both Are Search Chains
```

---

# Quick Summary

## Namespace

```text
Mapping:

Name

↓

Object
```

---

## Local

```text
Current Function Scope
```

---

## Enclosing

```text
Outer Function Scope
```

---

## Global

```text
Module Scope
```

---

## Builtins

```text
Python Built-In Names
```

---

# LEGB Rule

```text
Local

↓

Enclosing

↓

Global

↓

Builtins
```

---

# Golden Mental Models

## Mental Model 1

```text
A namespace is a mapping
from names to objects.
```

---

## Mental Model 2

```text
Variables are looked up.

They are not stored inside code.
```

---

## Mental Model 3

```text
LEGB defines variable lookup order.
```

---

## Mental Model 4

```text
Stack Frames provide
local namespaces.
```

---

## Mental Model 5

```text
Closures preserve
enclosing namespaces.
```

---

## Mental Model 6

```text
global modifies names
in the global namespace.
```

---

## Mental Model 7

```text
nonlocal modifies names
in enclosing namespaces.
```

---

## Mental Model 8

```text
NameError occurs when
all LEGB levels fail.
```

---

# Complete Lookup Chain

Example:

```python
print(x)
```

Python performs:

```text
Local

↓

Enclosing

↓

Global

↓

Builtins

↓

NameError
```

---

# Golden Rule

```text
Python resolves variable names using
the LEGB rule:

Local
Enclosing
Global
Builtins

Each level is a namespace that maps
names to objects.

Functions create local namespaces,
closures preserve enclosing namespaces,
modules provide global namespaces,
and Python supplies builtins.

If a name cannot be found in any of
these namespaces, Python raises a
NameError.
```
