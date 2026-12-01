# 16 - Context Managers and the with Statement

## Prerequisite

From previous lessons:

```text
Python frequently implements behavior
through protocols.

Examples:

Callable Protocol
    __call__()

Descriptor Protocol
    __get__()

Iterable Protocol
    __iter__()

Iterator Protocol
    __next__()

Generator Protocol
    yield
```

Natural Question:

```text
How can Python automatically clean up
resources even when exceptions occur?
```

Examples:

```text
Files

Database Connections

Network Sockets

Thread Locks

GPU Resources
```

The answer is:

```text
Context Managers
```

implemented through:

```python
__enter__()

__exit__()
```

---

# The Problem

Consider:

```python
f = open("data.txt")

data = f.read()

f.close()
```

This works.

Question:

```text
What happens if an exception occurs
before close() executes?
```

Example:

```python
f = open("data.txt")

raise Exception("Boom")

f.close()
```

Result:

```text
File remains open.
```

Cleanup never occurs.

---

# The Resource Lifecycle Pattern

Many resources follow:

```text
Acquire Resource

↓

Use Resource

↓

Release Resource
```

Examples:

```text
Open File

Read File

Close File
```

or

```text
Acquire Lock

Run Critical Section

Release Lock
```

or

```text
Connect Database

Execute Query

Close Connection
```

---

# Manual Solution

We can write:

```python
f = open("data.txt")

try:

    data = f.read()

finally:

    f.close()
```

Now:

```text
f.close()
```

always executes.

Even during exceptions.

---

# The Python Solution

Python provides:

```python
with
```

Example:

```python
with open("data.txt") as f:

    data = f.read()
```

No explicit:

```python
f.close()
```

yet cleanup still happens.

Question:

```text
How?
```

---

# What Is A Context Manager?

A context manager is:

```text
An object that manages the lifecycle
of a resource.
```

It provides:

```python
__enter__()

__exit__()
```

This is called:

```text
The Context Manager Protocol
```

---

# The Context Manager Protocol

To participate in:

```python
with obj:
```

an object implements:

```python
__enter__()

__exit__()
```

---

# __enter__()

Responsible for:

```text
Resource Acquisition
```

Examples:

```text
Open File

Acquire Lock

Start Connection
```

---

# __exit__()

Responsible for:

```text
Resource Cleanup
```

Examples:

```text
Close File

Release Lock

Close Connection
```

---

# First Example

```python
class Resource:

    def __enter__(self):

        print("Acquire Resource")

        return self

    def __exit__(
        self,
        exc_type,
        exc_value,
        traceback
    ):

        print("Release Resource")
```

Usage:

```python
with Resource() as r:

    print("Using Resource")
```

Output:

```text
Acquire Resource

Using Resource

Release Resource
```

---

# What Actually Happens?

Many beginners think:

```text
with is magic.
```

It isn't.

Python approximately transforms:

```python
with Resource() as r:

    print("Using Resource")
```

into:

```python
resource = Resource()

r = resource.__enter__()

try:

    print("Using Resource")

finally:

    resource.__exit__(
        None,
        None,
        None
    )
```

---

# Huge Insight

The primary purpose of:

```python
with
```

is:

```text
Automatic try/finally
```

---

# Understanding "as"

Example:

```python
with open("data.txt") as f:
```

Question:

```text
What exactly is f?
```

Answer:

```text
Whatever __enter__()
returns.
```

---

# Important Mental Model

Do NOT think:

```text
with obj as x

means

x = obj
```

Think:

```text
with obj as x

means

x = obj.__enter__()
```

---

# Example Returning Itself

```python
class Resource:

    def __enter__(self):

        return self
```

Result:

```text
x
 │
 ▼
Resource Object
```

---

This is how file objects behave.

Conceptually:

```python
with open(...) as f:
```

means:

```text
f = file.__enter__()
```

and the file object returns itself.

---

# Example Returning Something Else

```python
class Resource:

    def __enter__(self):

        return "HELLO"

    def __exit__(self, *args):
        pass
```

Usage:

`*`python
with Resource() as x:

   *print(x)
```

Output:

```text
HEL*O
```

So:

```text
x receives the*return value of __enter__()
```

n*t necessarily the context manager *bject.

---

# Why __exit__ Receiv*s Arguments

Signature:

```python*def __exit__(
    self,
    exc_ty*e,
    exc_value,
    traceback
):*```

These are exception details.
*---

# No Exception Case

```text
*xc_type      = None

exc_value    *= None

traceback     = None
```

*--

# Exception Case

Example:

``*python
raise ValueError("Bad")
```*
Then:

```text
exc_type

↓

Value*rror


exc_value

↓

ValueError("B*d")
```

---

# Why Is This Useful*

Context managers can inspect:

`*`text
What exception occurred?
```*
and make decisions.

---

# Suppr*ssing Exceptions

Example:

```pyt*on
class Resource:

    def __exit*_(
        self,
        exc_type,*        exc_value,
        traceba*k
    ):

        return True
```
*Usage:

```python
with Resource():*
    raise ValueError()
```

No ex*eption reaches the caller.

Why?

*ecause:

```text
Returning True fr*m __exit__()
suppresses the except*on.
```

---

# Real Example: File*

```python
with open("data.txt") *s f:

    data = f.read()
```

Men*al Model:

```text
Open File

↓

_*enter__()

↓

Use File

↓

__exit_*()

↓

Close File
```

---

# Real*Example: Locks

```python
from thr*ading import Lock

lock = Lock()

*ith lock:

    critical_section()
*``

Mental Model:

```text
Acquire*Lock

↓

Execute Code

↓

Release *ock
```

Even if an exception occu*s.

---

# Real Example: Database *onnections

```python
with sqlite3*connect("db.sqlite") as conn:

   *conn.execute(...)
```

Mental Mode*:

```text
Open Connection

↓

Exe*ute Queries

↓

Close Connection
`*`

---

# Connection To Previous L*ssons

This is another protocol.

*xactly like:

```text
Callable Pro*ocol

__call__()
```

---

```text
Iterable Protocol

__iter__()
__next__()
```

---

```text
Descriptor Protocol

__get__()
```

---

Context Manager Protocol:

```python
__enter__()

__exit__()
```

---

# Context Managers Using Generators

Generators and context managers are connected.

Example:

```python
from contextlib import contextmanager

@contextmanager
def resource():

    print("Acquire")

    yield "VALUE"

    print("Cleanup")
```

Usage:

```python
with resource() as x:

    print(x)
```

Output:

```text
Acquire

VALUE

Cleanup
```

---

# Generator Mental Model

Inside generator:

```text
Acquire Resource

↓

yield

↓

Execute with block

↓

Resume Generator

↓

Cleanup Resource
```

This is why context managers and generators are often taught together.

---

# Quick Summary

## Context Manager

```text
Object implementing:

__enter__()
__exit__()
```

---

## __enter__()

```text
Acquire resource.

Return value for "as".
```

---

## __exit__()

```text
Perform cleanup.

Runs whether block succeeds
or fails.
```

---

## with

```text
Automatic try/finally
```

---

# Golden Mental Models

## Mental Model 1

```text
Context Manager

=

Resource Lifecycle Manager
```

---

## Mental Model 2

```text
with

=

Automatic try/finally
```

---

## Mental Model 3

```python
with obj as x:
```

↓

```python
x = obj.__enter__()
```

---

## Mental Model 4

```text
Leaving a with block

↓

__exit__()
```

always executes.

---

## Mental Model 5

```text
Context Managers manage:

Acquire

Use

Release
```

---

## Mental Model 6

```text
__exit__()

receives exception information
if an exception occurred.
```

---

## Mental Model 7

```text
Returning True from __exit__()

suppresses exceptions.
```

---

# Complete Picture

```python
with resource() as r:

    do_work()
```

Conceptually:

```python
resource_obj = resource()

r = resource_obj.__enter__()

try:

    do_work()

finally:

    resource_obj.__exit__()
```

---

# Golden Rule

```text
A context manager is an object that
implements __enter__() and __exit__().

The with statement guarantees that
cleanup logic executes regardless of
whether execution succeeds or fails.

This makes resource management safe,
predictable, and exception-resistant.
```
