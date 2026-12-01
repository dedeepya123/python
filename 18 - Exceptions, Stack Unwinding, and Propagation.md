# 18 - Exceptions, Stack Unwinding, and Propagation

## Prerequisite

From previous lessons:

```text
Function Call

↓

Create Stack Frame

↓

Execute

↓

Return

↓

Destroy Frame
```

We also learned:

```text
Context Managers

↓

__enter__()
__exit__()
```

Natural Question:

```text
What happens when a function cannot
continue execution because of an error?

What does raise actually do?

How does Python find an exception handler?

Why does finally always execute?

Why does __exit__() get called even
during failures?
```

The answers come from understanding:

```text
Exception Propagation

and

Stack Unwinding
```

---

# The Big Idea

An exception changes the normal execution flow.

Normal execution:

```text
Call Function

↓

Execute

↓

Return

↓

Destroy Frame
```

Exception execution:

```text
Call Function

↓

Execute

↓

Raise Exception

↓

Search For Handler

↓

Unwind Stack Frames

↓

Find Handler

or

Terminate Program
```

---

# What Is An Exception?

An exception is:

```text
An object representing an error condition.
```

Examples:

```python
ValueError

TypeError

KeyError

ZeroDivisionError

RuntimeError
```

All exception types are classes.

---

Example:

```python
e = ValueError("Invalid Input")
```

Mental Model:

```text
e
 │
 ▼
ValueError Object
```

---

# Raising An Exception

Example:

```python
raise ValueError("Invalid Input")
```

Conceptually:

```text
Create Exception Object

↓

Start Exception Propagation
```

---

# Exception Objects

Example:

```python
raise ValueError("Age must be positive")
```

Conceptually:

```text
ValueError Object

message:

"Age must be positive"
```

The exception object travels through the call stack searching for a handler.

---

# First Example

```python
def divide(a, b):

    return a / b
```

Call:

```python
divide(10, 0)
```

Python raises:

```text
ZeroDivisionError
```

Question:

```text
What happens after the exception
is raised?
```

---

# Stack Frame Review

Consider:

```python
def c():

    raise ValueError()
```

---

```python
def b():

    c()
```

---

```python
def a():

    b()
```

---

Call:

```python
a()
```

---

Current Call Stack:

```text
Frame(c)

Frame(b)

Frame(a)
```

Top frame:

```text
Frame(c)
```

is running.

---

# Exception Occurs

Inside:

```python
raise ValueError()
```

Python asks:

```text
Can the current frame handle this exception?
```

Meaning:

```text
Is there a matching except block here?
```

---

Frame:

```text
Frame(c)
```

has no handler.

---

# Stack Unwinding Begins

Python destroys:

```text
Frame(c)
```

and moves upward.

---

Search:

```text
Frame(b)

Can you handle ValueError?
```

No.

Destroy:

```text
Frame(b)
```

---

Move upward:

```text
Frame(a)

Can you handle ValueError?
```

No.

Destroy:

```text
Frame(a)
```

---

No handler exists.

Python terminates execution and prints:

```text
Traceback
```

---

# Stack Unwinding

Definition:

```text
The process of removing stack frames
while searching for an exception handler.
```

Mental Model:

```text
Raise Exception

↓

Current Frame

↓

No Handler

↓

Destroy Frame

↓

Parent Frame

↓

Repeat
```

---

# First Handler Example

```python
def c():

    raise ValueError()
```

---

```python
def b():

    try:

        c()

    except ValueError:

        print("Handled")
```

Call:

```python
b()
```

Output:

```text
Handled
```

---

# What Happened?

Exception raised:

```text
Frame(c)
```

No handler.

Destroy:

```text
Frame(c)
```

---

Move upward:

```text
Frame(b)
```

Contains:

```python
except ValueError
```

Match found.

Handle exception.

Stop unwinding.

---

Mental Model:

```text
Raise

↓

Frame(c)

↓

Destroy

↓

Frame(b)

↓

Handler Found

↓

Execute Handler

↓

Continue
```

---

# Understanding try

Example:

```python
try:

    risky_code()
```

Mental Model:

```text
Protected Region

Exceptions may occur here.
```

---

# Understanding except

Example:

```python
except ValueError:

    handle()
```

Mental Model:

```text
Handle matching exception type.
```

---

# Multiple Handlers

Example:

```python
try:

    risky()

except ValueError:

    ...

except TypeError:

    ...

except Exception:

    ...
```

Python checks:

```text
Top To Bottom
```

until a match is found.

---

# Exception Hierarchy Matters

Example:

```python
except Exception
```

matches:

```python
ValueError

TypeError

KeyError

RuntimeError
```

because they derive from:

```python
Exception
```

---

Mental Model:

```text
BaseException
      │
      ▼

Exception
      │

 ┌────┼────┐

ValueError

TypeError

KeyError
```

---

# What Is A Traceback?

Example:

```python
a()

↓

b()

↓

c()

↓

raise
```

Python prints:

```text
Traceback
```

showing:

```text
a()

↓

b()

↓

c()

↓

Error
```

---

Mental Model:

```text
Traceback

=

Snapshot of the call stack
at failure time.
```

---

# finally

This is one of the most important concepts.

Example:

```python
try:

    risky()

finally:

    cleanup()
```

Question:

```text
When does finally execute?
```

Answer:

```text
Always.
```

---

# Case 1

Normal execution:

```python
try:

    work()

finally:

    cleanup()
```

Result:

```text
cleanup runs
```

---

# Case 2

Exception:

```python
try:

    raise ValueError()

finally:

    cleanup()
```

Result:

```text
cleanup runs
```

---

# Case 3

Return Statement:

```python
def fn():

    try:

        return 10

    finally:

        print("cleanup")
```

Output:

```text
cleanup

10
```

---

Mental Model:

```text
Frame cannot leave

until finally executes.
```

---

# Why finally Exists

Purpose:

```text
Reliable Cleanup
```

Examples:

```text
Close Files

Release Locks

Release GPU Resources

Close Database Connections
```

---

# Connection To Context Managers

Remember:

```python
with open(...) as f:
```

We learned:

```text
with

≈

try/finally
```

Now we understand why.

---

Context Manager:

```python
with resource:
```

Conceptually:

```python
resource.__enter__()

try:

    block

finally:

    resource.__exit__()
```

---

Even if exceptions occur:

```text
Stack Unwinding

↓

finally

↓

__exit__()

↓

Cleanup
```

---

# Re-Raising Exceptions

Example:

```python
try:

    risky()

except ValueError:

    print("log error")

    raise
```

Meaning:

```text
Partially Handle

↓

Continue Propagation
```

The exception continues moving upward.

---

# Creating Custom Exceptions

Example:

```python
class InvalidAge(Exception):
    pass
```

Usage:

```python
raise InvalidAge(
    "Age must be >= 0"
)
```

Mental Model:

```text
Custom Error Type
```

just like:

```python
ValueError

TypeError

KeyError
```

---

# Exception Flow Visualization

Example:

```python
def c():

    raise ValueError()
```

---

```python
def b():

    c()
```

---

```python
def a():

    try:

        b()

    except ValueError:

        print("Handled")
```

Execution:

```text
Raise Exception

↓

Frame(c)

No Handler

↓

Destroy Frame(c)

↓

Frame(b)

No Handler

↓

Destroy Frame(b)

↓

Frame(a)

Handler Found

↓

Execute except block
```

---

# Relationship To Stack Frames

Normal Execution:

```text
Create Frame

↓

Execute

↓

Return

↓

Destroy Frame
```

---

Exception Execution:

```text
Create Frame

↓

Execute

↓

Raise Exception

↓

Find Handler?

↓

No

↓

Destroy Frame

↓

Check Parent Frame

↓

Repeat
```

---

# Quick Summary

## Exception

```text
Object representing an error.
```

---

## raise

```text
Creates exception path.

Starts propagation.
```

---

## try

```text
Protected block where exceptions
may occur.
```

---

## except

```text
Handles matching exception.
```

---

## finally

```text
Always executes.
```

---

## Traceback

```text
Snapshot of call stack
at failure time.
```

---

## Stack Unwinding

```text
Destroying stack frames while
searching for a handler.
```

---

# Golden Mental Models

## Mental Model 1

```text
Exceptions are objects.
```

---

## Mental Model 2

```text
raise

creates an exception path

instead of a return path.
```

---

## Mental Model 3

```text
Exceptions propagate upward
through stack frames.
```

---

## Mental Model 4

```text
Stack Unwinding

=

Destroy stack frames while
searching for a handler.
```

---

## Mental Model 5

```text
finally always executes.
```

---

## Mental Model 6

```text
with relies on

try/finally

to guarantee cleanup.
```

---

## Mental Model 7

```text
Traceback

=

Snapshot of the call stack
when an exception occurs.
```

---

# Complete Picture

```python
a()

↓

b()

↓

c()

↓

raise ValueError()
```

Python performs:

```text
Check Frame(c)

↓

No Handler

↓

Destroy Frame(c)

↓

Check Frame(b)

↓

No Handler

↓

Destroy Frame(b)

↓

Check Frame(a)

↓

Handler Found

↓

Execute except block
```

---

# Golden Rule

```text
An exception is an object that propagates
upward through stack frames until a matching
handler is found.

The process of removing frames while searching
for a handler is called stack unwinding.

finally blocks and context manager __exit__()
methods execute during unwinding, ensuring
cleanup always occurs.
```
