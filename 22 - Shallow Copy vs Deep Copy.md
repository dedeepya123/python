# 22 - Shallow Copy vs Deep Copy

## Prerequisite

From previous lessons:

```text
Variables store references to objects.

Assignment copies references.

Not objects.
```

Example:

```python
a = [1,2]

b = a
```

Mental Model:

```text
a ───┐
     │
     ▼

 [1,2]

     ▲
     │

b ───┘
```

Both variables refer to the same object.

Natural Question:

```text
If assignment only copies references,

how do we create an actual copy
of an object?
```

This is where:

```text
Shallow Copy

and

Deep Copy
```

become important.

---

# The Big Idea

There are three fundamentally different operations:

## Assignment

```python
b = a
```

Copies:

```text
Reference
```

---

## Shallow Copy

```python
copy.copy(a)
```

Copies:

```text
Outer Object
```

Shares:

```text
Nested Objects
```

---

## Deep Copy

```python
copy.deepcopy(a)
```

Copies:

```text
Entire Object Graph
```

---

# Assignment Is NOT Copying

Example:

```python
a = [1,2]

b = a
```

Mental Model:

```text
a ───┐
     │
     ▼

 [1,2]

     ▲
     │

b ───┘
```

Only one object exists.

---

Mutation:

```python
b.append(3)
```

Result:

```python
a
```

becomes:

```python
[1,2,3]
```

because:

```text
Both variables point to the same object.
```

---

# First Real Copy

Python provides:

```python
import copy
```

Create copy:

```python
b = copy.copy(a)
```

---

Now:

```text
a ───► [1,2]

b ───► [1,2]
```

Two list objects exist.

---

Identity Check

```python
a is b
```

Output:

```python
False
```

because:

```text
Different Objects
```

---

Mutation

```python
b.append(3)
```

Result:

```python
a = [1,2]

b = [1,2,3]
```

Works as expected.

---

# Why Shallow Copy Exists

For simple objects:

```python
a = [1,2,3]
```

Copying only the outer container is enough.

There are no nested mutable structures.

---

# The Real Problem

Consider:

```python
a = [
    [1,2],
    [3,4]
]
```

This is not one list.

It is:

```text
Outer List

↓

Inner Lists
```

---

Mental Model

```text
Outer List

   │
   ├──► [1,2]

   │
   └──► [3,4]
```

This is an:

```text
Object Graph
```

because objects reference other objects.

---

# Shallow Copy

Copy:

```python
b = copy.copy(a)
```

Question:

```text
What exactly gets copied?
```

Answer:

```text
Only the outer list.
```

---

Mental Model

Original:

```text
Outer List A

   │
   ├──► Inner A

   │
   └──► Inner B
```

---

After Shallow Copy:

```text
Outer List A

      ├────────┐
      │        │
      ▼        ▼

   Inner A   Inner B

      ▲        ▲
      │        │

Outer List B
```

---

Important:

```text
Outer Lists

are copied.

Inner Lists

are shared.
```

---

# The Classic Bug

Example:

```python
a = [
    [1,2],
    [3,4]
]

b = copy.copy(a)
```

Now:

```python
b[0].append(100)
```

Result:

```python
a
```

becomes:

```python
[
 [1,2,100],
 [3,4]
]
```

Unexpected.

---

Why?

Because:

```text
Both structures reference
the same inner list.
```

---

Visualization

```text
a[0]
      │
      ▼

   [1,2]

      ▲
      │

b[0]
```

One object.

Two references.

---

# Definition Of Shallow Copy

A shallow copy:

```text
Copies the outer container.

Copies references to nested objects.
```

---

Mental Model:

```text
New Container

Same Children
```

---

# Deep Copy

Suppose we want:

```text
Completely Independent Structure
```

Python provides:

```python
copy.deepcopy()
```

---

Example:

```python
import copy

a = [
    [1,2],
    [3,4]
]

b = copy.deepcopy(a)
```

---

# What Deep Copy Does

Deep copy recursively duplicates:

```text
Outer Object

Nested Objects

Nested-Nested Objects

Everything Reachable
```

---

Mental Model

Original:

```text
Outer List

 ├──► Inner A

 └──► Inner B
```

---

Deep Copy:

```text
Outer Copy

 ├──► Inner A Copy

 └──► Inner B Copy
```

Nothing is shared.

---

# Verify

Example:

```python
b[0].append(100)
```

Now:

```python
a
```

remains:

```python
[
 [1,2],
 [3,4]
]
```

because:

```text
The inner lists were copied.
```

---

# Object Graph Mental Model

This is the key insight.

Most real objects contain references to other objects.

Example:

```python
person = {

    "name": "Dedeepya",

    "skills": [
        "Python",
        "AI"
    ]
}
```

Object Graph:

```text
Dictionary

    │

    ▼

Skills List

    │

    ├──► "Python"

    └──► "AI"
```

---

# Shallow Copy vs Deep Copy

Think in object graphs.

---

## Shallow Copy

Copies:

```text
Root Object
```

Shares:

```text
Children
```

---

## Deep Copy

Copies:

```text
Root Object

Children

Grandchildren

Entire Graph
```

---

# Another Example

Original:

```python
config = {

    "db": {
        "host": "localhost"
    }
}
```

---

Shallow Copy:

```python
cfg2 = copy.copy(config)
```

---

Mutation:

```python
cfg2["db"]["host"] = "prod"
```

Result:

```python
config["db"]["host"]
```

also becomes:

```python
"prod"
```

because:

```text
Nested dictionary is shared.
```

---

# Deep Copy Fix

```python
cfg2 = copy.deepcopy(config)
```

Now:

```python
cfg2["db"]["host"] = "prod"
```

does NOT affect:

```python
config
```

---

# Immutable Objects

Deep copy behaves differently with immutable objects.

Examples:

```python
int

float

str

tuple
```

Since they cannot change:

```text
Python can safely reuse them.
```

---

Example:

```python
x = 10
```

Copy:

```python
copy.deepcopy(x)
```

may still reference the same integer object.

This is safe because:

```text
Integers cannot be mutated.
```

---

# Common Ways To Copy

## Assignment

```python
b = a
```

Copies:

```text
Reference Only
```

---

## List Copy

```python
b = a.copy()
```

or

```python
b = a[:]
```

Typically:

```text
Shallow Copy
```

---

## Dictionary Copy

```python
b = d.copy()
```

Typically:

```text
Shallow Copy
```

---

## Generic Shallow Copy

```python
copy.copy(obj)
```

---

## Generic Deep Copy

```python
copy.deepcopy(obj)
```

---

# Choosing The Right Copy

## Use Assignment

When:

```text
You intentionally want to share
the same object.
```

---

## Use Shallow Copy

When:

```text
Only the top-level container
needs independence.
```

Examples:

```python
[1,2,3]

["a","b","c"]
```

---

## Use Deep Copy

When:

```text
Nested mutable objects exist.
```

Examples:

```python
Nested Lists

Nested Dictionaries

Trees

Configurations

Complex Object Graphs
```

---

# Relationship To Previous Lesson

Previous Lesson:

```text
Assignment copies references.
```

This Lesson:

```text
How to copy actual objects.
```

---

Mental Model:

```python
b = a
```

↓

```text
Reference Copy
```

---

```python
b = copy.copy(a)
```

↓

```text
Shallow Copy
```

---

```python
b = copy.deepcopy(a)
```

↓

```text
Deep Copy
```

---

# Quick Summary

## Assignment

```python
b = a
```

↓

```text
Copy Reference
```

---

## Shallow Copy

```python
copy.copy(a)
```

↓

```text
New Outer Object

Shared Nested Objects
```

---

## Deep Copy

```python
copy.deepcopy(a)
```

↓

```text
Entire Object Graph Copied
```

---

# Golden Mental Models

## Mental Model 1

```text
Assignment copies references.

Not objects.
```

---

## Mental Model 2

```text
Shallow Copy

Copies Container

Shares Children.
```

---

## Mental Model 3

```text
Deep Copy

Copies Container

Copies Children.
```

---

## Mental Model 4

```text
Nested mutable objects are the source
of most shallow-copy bugs.
```

---

## Mental Model 5

```text
Think in Object Graphs.

Objects point to other objects.
```

---

## Mental Model 6

```text
Shallow Copy

copies one level.

Deep Copy

copies recursively.
```

---

## Mental Model 7

```text
Immutable objects can often be safely shared.
```

---

# Complete Picture

Original:

```text
Outer List

 ├──► Inner A

 └──► Inner B
```

---

Shallow Copy:

```text
New Outer List

 ├──► Same Inner A

 └──► Same Inner B
```

---

Deep Copy:

```text
New Outer List

 ├──► New Inner A

 └──► New Inner B
```

---

# Golden Rule

```text
Assignment copies references.

A shallow copy creates a new outer object
but shares nested objects.

A deep copy recursively duplicates the entire
object graph, producing a completely independent
structure.

When nested mutable objects exist, think carefully
about whether you need a shallow copy or a deep copy.
```
