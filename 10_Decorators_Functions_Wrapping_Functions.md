# 10 - Decorators: Functions Wrapping Functions

## Prerequisite

To properly understand decorators, you should already understand:

```text
1. Functions are Objects

2. Functions can be passed as arguments

3. Functions can be returned from functions

4. Closures

5. LEGB Name Resolution
```

Decorators are not a new concept.

They are simply:

```text
Functions as Objects
+
Functions Returning Functions
+
Closures
```

combined together.

---

# The Problem Decorators Solve

Suppose we have:

```python
def add(a, b):
    return a + b


def multiply(a, b):
    return a * b
```

Business logic:

```text
add()       -> adds numbers

multiply()  -> multiplies numbers
```

Now a new requirement arrives:

```text
Before every function:
    Log Start

After every function:
    Log End
```

Desired behavior:

```text
Start
Function Execution
End
```

for every function.

---

# Naive Solution

Modify each function manually.

```python
def add(a, b):

    print("Start")

    result = a + b

    print("End")

    return result
```

and

```python
def multiply(a, b):

    print("Start")

    result = a * b

    print("End")

    return result
```

---

# Problems With This Approach

```text
1. Code Duplication

2. Logging Logic mixed with Business Logic

3. Hard to maintain

4. Every function must be modified
```

---

# Better Question

Instead of modifying:

```python
add()
```

Can we create something around it?

Conceptually:

```text
          Before
             │
             ▼

         add()

             │
             ▼

           After
```

without touching `add()` itself.

---

# Key Observation

From previous lessons:

```text
Functions are objects.
```

Therefore:

```text
Functions can be passed to other functions.
```

This leads to a powerful idea:

```text
Pass a function in

Return a modified function out
```

---

# First Decorator

```python
def logger(fn):

    def wrapper():

        print("Start")

        fn()

        print("End")

    return wrapper
```

---

# Understanding the Signature

```python
logger(fn)
```

takes:

```text
Function Object
```

and returns:

```text
Function Object
```

Mental Model:

```text
Input

Function
   │
   ▼

logger()

   │
   ▼

Modified Function
```

---

# Why Do We Need wrapper()?

The wrapper is responsible for adding behavior.

```python
def wrapper():

    print("Start")

    fn()

    print("End")
```

Wrapper executes:

```text
Before

Original Function

After
```

This is precisely the behavior we wanted.

---

# Step-by-Step Execution

Example:

```python
def hello():
    print("Hello")
```

Memory:

```text
hello
 │
 ▼
Function Object
```

---

Apply decorator manually:

```python
hello = logger(hello)
```

Let's trace exactly what happens.

---

# Step 1: Pass Function Into Decorator

```python
logger(hello)
```

Inside decorator:

```python
fn
```

references the same function object.

Mental Model:

```text
hello Function
        │
        ▼

logger(fn)

fn ─────► hello Function
```

---

# Step 2: Create wrapper

```python
def wrapper():
```

creates:

```text
wrapper Function Object
```

---

# Step 3: Closure Creation

Inside wrapper:

```python
fn()
```

uses:

```text
fn
```

which belongs to the enclosing scope.

According to LEGB:

```text
Local?
No

Enclosing?
Yes
```

Therefore Python creates a closure.

Conceptually:

```text
wrapper Function

Closure:

fn ─────► hello Function
```

---

# Step 4: Return wrapper

Decorator returns:

```python
return wrapper
```

Result:

```text
wrapper Function Object
```

---

# Step 5: Reassign Name

This line:

```python
hello = logger(hello)
```

becomes:

```text
hello
 │
 ▼
wrapper Function
```

Important:

The original function still exists.

The wrapper remembers it through its closure.

---

# Before Decoration

```text
hello
 │
 ▼
Original Function
```

---

# After Decoration

```text
hello
 │
 ▼
wrapper Function

Closure
   │
   ▼
Original Function
```

---

# What Happens When hello() Is Called?

Now:

```python
hello()
```

does NOT call:

```text
Original Function
```

directly.

Instead:

```python
wrapper()
```

is executed.

Inside wrapper:

```python
print("Start")

fn()

print("End")
```

where:

```text
fn → Original Function
```

Output:

```python
Start

Hello

End
```

---

# Definition of a Decorator

A decorator is:

```text
A function that accepts a function object,
adds behavior by wrapping it inside another
function, and returns the new function.
```

Typical Signature:

```python
decorator(fn) -> function
```

---

# The @ Syntax

Manually:

```python
def hello():
    print("Hello")

hello = logger(hello)
```

Python provides cleaner syntax:

```python
@logger
def hello():
    print("Hello")
```

---

# What Python Actually Does

Python translates:

```python
@logger
def hello():
    print("Hello")
```

into:

```python
def hello():
    print("Hello")

hello = logger(hello)
```

Always.

No exceptions.

No magic.

---

# Why Closures Are Essential

Question:

```text
How does wrapper know
which function to execute?
```

Answer:

```text
Closure
```

Example:

```python
def logger(fn):

    def wrapper():

        fn()

    return wrapper
```

Here:

```text
wrapper captures fn
```

through a closure.

Mental Model:

```text
wrapper Function

Closure

fn ─────► Original Function
```

Without closures, decorators cannot work.

---

# Decorators With Arguments

Example:

```python
def repeat(n):

    def decorator(fn):

        def wrapper():

            for _ in range(n):
                fn()

        return wrapper

    return decorator
```

Usage:

```python
@repeat(3)
def hello():
    print("Hello")
```

Output:

```text
Hello
Hello
Hello
```

---

# Why Does It Work?

Closures capture:

```text
n
```

and

```text
fn
```

Mental Model:

```text
wrapper

Closure

n  = 3

fn = hello
```

The wrapper remembers both.

---

# Real Examples Of Decorators

Python:

```python
@property

@staticmethod

@classmethod
```

---

PyTorch:

```python
@torch.no_grad()

@torch.inference_mode()
```

---

Dataclasses:

```python
@dataclass
```

All of these fundamentally follow:

```text
Function In

↓

Function Out
```

---

# Decorator Mental Model

Think:

```text
Original Function
        │
        ▼

Decorator

        │
        ▼

Wrapper Function

        │
        ▼

Original Function
```

through a closure.

---

# Relationship With Closures

A decorator works because:

```text
wrapper
```

captures:

```text
fn
```

from its enclosing scope.

Therefore:

```text
Decorators are built on top of closures.
```

---

# Quick Summary

```text
Decorator

A function that takes another function,
wraps additional behavior around it,
and returns a new function.
```

---

```text
Input:
    Function

Output:
    Function
```

---

```text
Decorators work using closures.
```

---

# Golden Mental Models

## Mental Model 1

```text
Decorator

=

Function In
+
Function Out
```

---

## Mental Model 2

```text
Decorators allow behavior to be added
without modifying the original function.
```

---

## Mental Model 3

```text
@decorator

is simply shorthand for

fn = decorator(fn)
```

---

## Mental Model 4

```text
wrapper remembers the original function
through a closure.
```

---

## Mental Model 5

```text
After decoration:

Function Name

        │
        ▼

Wrapper Function

        │
        ▼

Original Function
```

through captured closure variables.

---

# Complete Picture

Before:

```text
hello
 │
 ▼
Original Function
```

After:

```text
hello
 │
 ▼
Wrapper Function

Closure

fn ─────► Original Function
```

Calling:

```python
hello()
```

results in:

```text
wrapper()

    ↓

Before Logic

    ↓

Original Function

    ↓

After Logic
```

---

# Golden Rule

```text
Decorators are not a new language feature.

They are a natural consequence of:

1. Functions being objects

2. Functions being passed as arguments

3. Functions being returned

4. Closures remembering state
```

```text
Decorator

=

Wrapper Function

+

Closure

+

Function Reassignment
```
