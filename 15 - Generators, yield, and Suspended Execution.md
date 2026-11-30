# 15 - Generators, yield, and Suspended Execution

## Prerequisite

From previous lessons:

```text
Iterable

↓

creates

↓

Iterator

↓

produces values using

__next__()
```

Natural Question:

```text
Do we always need to write a class with
__iter__() and __next__() to create
an iterator?
```

Example:

```python
class Counter:

    def __iter__(self):
        return self

    def __next__(self):
        ...
```

This works but is verbose.

Python provides a more elegant solution:

```text
Generators
```

---

# The Big Idea

A generator is Python's way of automatically
creating iterator objects.

Instead of writing:

```python
class Counter:
    ...
```

we can write:

```python
def counter():

    yield 1

    yield 2

    yield 3
```

and Python builds the iterator machinery for us.

---

# Generator Function

A generator function is:

```text
A function containing at least one
yield statement.
```

Example:

```python
def count():

    yield 1

    yield 2

    yield 3
```

This is a:

```text
Generator Function
```

---

# Generator Function vs Generator Object

These are different.

---

## Generator Function

```python
def count():

    yield 1
```

This is still a:

```text
Function Object
```

---

Verify:

```python
print(type(count))
```

Output:

```python
<class 'function'>
```

---

## Generator Object

Created by:

```python
g = count()
```

Now:

```text
g
```

is a:

```text
Generator Object
```

---

Verify:

```python
print(type(g))
```

Output:

```python
<class 'generator'>
```

---

# First Important Surprise

Consider:

```python
def count():

    print("Running")

    yield 1
```

Create:

```python
g = count()
```

Output:

```text
nothing
```

Why?

Because:

```text
Calling a generator function does NOT
execute the function.
```

It only creates:

```text
Generator Object
```

---

# Mental Model

Normal Function:

```text
Call

↓

Create Frame

↓

Execute Immediately
```

---

Generator Function:

```text
Call

↓

Create Generator Object

↓

Execution Deferred
```

---

# Generators Are Iterators

This is one of the most important concepts.

```text
Generator Object

IS AN

Iterator
```

---

It supports:

```python
next(g)
```

because internally it provides:

```python
__next__()
```

---

Mental Model

```text
Generator Function

↓

Call

↓

Generator Object

↓

Iterator
```

---

# First next()

Generator:

```python
def count():

    yield 1

    yield 2

    yield 3
```

Create:

```python
g = count()
```

State:

```text
Created

Not Started
```

---

Call:

```python
next(g)
```

Execution:

```text
Enter Function

↓

Run Until First yield

↓

Return 1

↓

Pause
```

Result:

```python
1
```

---

# The Meaning Of yield

This is the most important concept.

---

## return

```python
return value
```

means:

```text
Return Value

Destroy Frame

Function Ends
```

---

## yield

```python
yield value
```

means:

```text
Return Value

Keep Frame Alive

Pause Execution
```

---

# Second next()

After:

```python
next(g)
```

the generator is paused.

State:

```text
Next instruction:

yield 2
```

---

Call:

```python
next(g)
```

Execution resumes from where it paused.

Result:

```python
2
```

---

# Third next()

```python
next(g)
```

Result:

```python
3
```

Execution pauses again.

---

# Fourth next()

No more yields.

Python raises:

```python
StopIteration
```

Exactly like any iterator.

---

# Generator = Suspended Stack Frame

This is the deepest mental model.

Normal Function:

```text
Call

↓

Create Frame

↓

Execute

↓

Return

↓

Destroy Frame
```

---

Generator:

```text
Call

↓

Create Generator Object

↓

next()

↓

Execute

↓

yield

↓

Pause Frame

↓

next()

↓

Resume Frame

↓

yield

↓

Pause Frame
```

The frame survives between executions.

---

# State Preservation

A generator remembers:

```text
Local Variables

Execution Position

Loop State

Temporary State
```

between yields.

---

Example:

```python
def counter():

    x = 1

    yield x

    x += 1

    yield x
```

---

First:

```python
next(g)
```

returns:

```text
1
```

State remembered:

```text
x = 1
```

---

Second:

```python
next(g)
```

Execution resumes.

```python
x += 1
```

runs.

Result:

```text
2
```

---

Important:

```text
Execution resumes.

It does NOT restart.
```

---

# Generator Memory Efficiency

Consider:

```python
nums = list(range(1_000_000))
```

Memory contains:

```text
1 million values
```

simultaneously.

---

Generator:

```python
def generate():

    for i in range(1_000_000):

        yield i
```

Memory contains only:

```text
Current Local Variables

Current Position

Current Frame State
```

---

Important Mental Model

```text
Generators do NOT store
all generated values.

Generators store
execution state.
```

---

# Why Generators Are Useful

## Benefit 1

Less Code.

Iterator:

```python
class Counter:

    def __iter__(self):
        return self

    def __next__(self):
        ...
```

Generator:

```python
def counter():

    yield 1

    yield 2

    yield 3
```

---

## Benefit 2

Lazy Evaluation.

Values are generated:

```text
Only When Requested
```

---

## Benefit 3

Memory Efficiency.

Store:

```text
State
```

instead of:

```text
All Values
```

---

# Generators And for Loops

Generator:

```python
def count():

    yield 1

    yield 2

    yield 3
```

Usage:

```python
for x in count():

    print(x)
```

Python roughly performs:

```python
g = count()

while True:

    try:

        value = next(g)

    except StopIteration:

        break

    print(value)
```

Same iterator protocol.

---

# Relationship To Previous Lessons

Function:

```text
Function Object
```

↓

```text
Call
```

↓

```text
Stack Frame
```

↓

```text
Return
```

↓

```text
Destroy Frame
```

---

Generator Function:

```text
Generator Function
```

↓

```text
Call
```

↓

```text
Generator Object
```

↓

```text
next()
```

↓

```text
Create / Resume Frame
```

↓

```text
yield
```

↓

```text
Pause Frame
```

↓

```text
next()
```

↓

```text
Resume Same Frame
```

---

# Quick Summary

## Generator Function

```text
Function containing yield.
```

---

## Generator Object

```text
Object returned when a generator
function is called.
```

---

## Generator Object

```text
IS AN

Iterator
```

because it supports:

```python
__iter__()

__next__()
```

---

## yield

```text
Return Value

Pause Function

Preserve Frame
```

---

## return

```text
Return Value

Destroy Frame

End Function
```

---

# Golden Mental Models

## Mental Model 1

```text
Generator Function

↓

Call

↓

Generator Object
```

---

## Mental Model 2

```text
Generator Object

IS AN

Iterator
```

---

## Mental Model 3

```text
yield

=

Pause And Remember State
```

---

## Mental Model 4

```text
return

=

Finish And Destroy State
```

---

## Mental Model 5

```text
Generators store execution state.

Not generated values.
```

---

## Mental Model 6

```text
Generators provide lazy evaluation.
```

---

## Mental Model 7

```text
A generator is Python's automatic
iterator implementation.
```

---

# Complete Picture

```text
Generator Function

count()
```

↓

```text
Generator Object
```

↓

```python
next()
```

↓

```text
Execute Until yield
```

↓

```text
Return Value

Pause Frame
```

↓

```python
next()
```

↓

```text
Resume Prior Frame
```

↓

```text
Eventually Raise StopIteration
```

---

# Golden Rule

```text
A generator function contains yield.

Calling it creates a generator object.

The generator object is an iterator that
preserves its execution state between calls
to next().

yield returns a value while keeping the
stack frame alive so execution can resume
later.
```
