# 23 - Reference Counting and Garbage Collection

## Prerequisite

From previous lessons:

```text
Variables store references.

Objects live on the heap.

Assignment copies references.

Objects may have multiple references.
```

Natural Question:

```text
How does Python know when an object
can be destroyed?

What does del actually do?

When is memory freed?

How does Python handle circular references?
```

The answers involve:

```text
Reference Counting

and

Garbage Collection
```

---

# The Big Idea

Python primarily manages memory using:

```text
Reference Counting
```

Every Python object keeps track of:

```text
How many active references
point to me?
```

This value is called:

```text
Reference Count
```

---

# Object Lifetime

Consider:

```python
nums = [1,2,3]
```

Mental Model:

```text
nums
 │
 ▼

List Object
```

Reference Count:

```text
1
```

because:

```text
One variable references the object.
```

---

# Adding References

Example:

```python
a = [1,2,3]
```

Memory:

```text
a
 │
 ▼

[1,2,3]
```

Reference Count:

```text
1
```

---

Add another reference:

```python
b = a
```

Memory:

```text
a ───┐
     │
     ▼

[1,2,3]

     ▲
     │

b ───┘
```

Reference Count:

```text
2
```

---

Add another:

```python
c = a
```

Memory:

```text
a ───┐
     │
b ───┼──► Object
     │
c ───┘
```

Reference Count:

```text
3
```

---

# Removing References

Suppose:

```python
del c
```

Question:

```text
Was the object destroyed?
```

No.

---

Only:

```text
One reference disappeared.
```

Reference Count becomes:

```text
2
```

Object remains alive.

---

# The Biggest Misconception About del

Many people think:

```python
del obj
```

means:

```text
Delete Object
```

That is not exactly correct.

---

More accurate:

```text
Remove A Reference
```

---

Example:

```python
a = [1,2,3]

del a
```

Python removes:

```text
Variable Name

a
```

from the current namespace.

---

Mental Model:

Before:

```text
a
 │
 ▼

Object
```

---

After:

```text
a removed
```

---

Question:

```text
What happens to the object?
```

Answer:

```text
Depends on the reference count.
```

---

# When Is An Object Destroyed?

An object becomes eligible for destruction when:

```text
Reference Count = 0
```

---

Example:

```python
a = [1,2,3]
```

Reference Count:

```text
1
```

---

Then:

```python
del a
```

Reference Count:

```text
0
```

---

Now:

```text
Nobody can reach the object.
```

Python can reclaim it.

---

Mental Model

```text
Reference Count

↓

0

↓

Destroy Object

↓

Free Memory
```

---

# Function Calls And Reference Counts

Example:

```python
def display(x):

    print(x)
```

Call:

```python
nums = [1,2]

display(nums)
```

---

During execution:

```text
nums
```

and

```text
x
```

both point to the same object.

---

Mental Model:

```text
nums ──┐
        │
        ▼

      [1,2]

        ▲
        │

x ──────┘
```

Reference Count temporarily increases.

---

When the function returns:

```text
Stack Frame Destroyed

↓

x Removed

↓

Reference Count Decreases
```

---

# Returning Objects

Example:

```python
def create():

    return [1,2,3]
```

Call:

```python
nums = create()
```

---

Mental Model:

```text
Function Creates Object

↓

Returns Reference

↓

Caller Receives Reference
```

The object survives because a reference still exists.

---

# Inspecting Reference Counts

Python provides:

```python
import sys
```

Utility:

```python
sys.getrefcount(obj)
```

---

Example:

```python
import sys

nums = []

print(
    sys.getrefcount(nums)
)
```

---

Note:

```text
getrefcount()
```

itself temporarily adds a reference.

Therefore:

```text
Displayed Count

=

Actual Count + 1
```

approximately.

---

# Why Reference Counting Works Well

Advantages:

```text
Simple

Fast

Immediate Cleanup

Easy To Implement
```

---

Most objects are reclaimed immediately when:

```text
Reference Count = 0
```

---

# The Problem With Reference Counting

Reference counting cannot solve:

```text
Reference Cycles
```

---

# What Is A Reference Cycle?

Example:

```python
a = {}

b = {}

a["b"] = b

b["a"] = a
```

---

Mental Model:

```text
a ─────► b

▲        │
│        ▼

└────────┘
```

The objects reference each other.

---

# Remove External References

Now:

```python
del a

del b
```

Question:

```text
Can the program still reach them?
```

No.

---

Question:

```text
Reference Count?
```

Still positive.

Why?

Because:

```text
The objects reference each other.
```

---

Visualization

```text
Object A
    ▲
    │
    ▼
Object B
```

Each prevents the other from reaching:

```text
Reference Count = 0
```

---

# The Memory Leak Problem

Reference counting alone would leave:

```text
Object A

Object B
```

forever.

Even though:

```text
Program cannot access them.
```

---

# Why Garbage Collection Exists

Python adds:

```text
Garbage Collector (GC)
```

to solve this problem.

---

Mental Model:

```text
Reference Counting

+

Garbage Collection
```

---

# Responsibilities

## Reference Counting

Handles:

```text
Most Objects
```

efficiently.

---

## Garbage Collector

Handles:

```text
Cycles

Unreachable Object Groups
```

that reference counting cannot remove.

---

# Reachability Is The Real Test

The important question is not:

```text
What is the reference count?
```

The important question is:

```text
Can the running program
still reach this object?
```

---

If:

```text
Reachable
```

↓

Keep object.

---

If:

```text
Unreachable
```

↓

Destroy object.

---

Even if objects reference each other.

---

# How GC Thinks

Consider:

```text
Program Variables

↓

Object A

↓

Object B
```

Objects are reachable.

Keep them.

---

Remove program references:

```text
Object A ↔ Object B
```

No path from program variables exists.

---

Result:

```text
Garbage Collector
collects both objects.
```

---

# The gc Module

Python exposes:

```python
import gc
```

Useful commands:

---

Force collection:

```python
gc.collect()
```

---

View tracked objects:

```python
gc.get_objects()
```

---

Most applications do not need these directly.

Python performs collection automatically.

---

# Object Lifetime Timeline

Example:

```python
a = [1,2,3]
```

---

Object created:

```text
Reference Count = 1
```

---

New reference:

```python
b = a
```

```text
Reference Count = 2
```

---

Remove one reference:

```python
del b
```

```text
Reference Count = 1
```

---

Remove final reference:

```python
del a
```

```text
Reference Count = 0
```

---

Object destroyed.

---

# __del__()

Objects can define:

```python
__del__()
```

Example:

```python
class Resource:

    def __del__(self):

        print("Destroyed")
```

This method executes during cleanup.

---

# Important Caution

Do NOT rely on:

```python
__del__()
```

for critical resource management.

Bad:

```text
Open File

Hope __del__ closes it
```

---

Good:

```python
with open(...) as f:
```

using:

```python
__enter__()

__exit__()
```

---

Why?

Because:

```text
Context Managers provide
deterministic cleanup.
```

---

Garbage collection timing may vary.

---

# Memory Cleanup vs Resource Cleanup

These are different concepts.

---

## Memory Cleanup

Goal:

```text
Free Unused Objects
```

Mechanism:

```text
Reference Counting

Garbage Collector
```

---

## Resource Cleanup

Goal:

```text
Close Files

Release Locks

Close Connections
```

Mechanism:

```text
Context Managers
```

---

This distinction is extremely important.

---

# Relationship To Previous Lessons

Previous Lessons:

```text
Variables Store References

Assignment Copies References

Objects Form Object Graphs
```

This Lesson:

```text
Objects survive while references exist.
```

---

Mental Model:

```python
b = a
```

↓

```text
Reference Count +1
```

---

```python
del b
```

↓

```text
Reference Count -1
```

---

```text
Reference Count = 0

↓

Destroy Object
```

---

# Quick Summary

## Reference

```text
A name pointing to an object.
```

---

## Reference Count

```text
Number of active references
to an object.
```

---

## del

```text
Removes a reference.

Not necessarily the object.
```

---

## Object Destruction

```text
Occurs when reference count
reaches zero.
```

---

## Reference Cycle

```text
Objects referencing each other.
```

---

## Garbage Collector

```text
Detects and removes unreachable cycles.
```

---

# Golden Mental Models

## Mental Model 1

```text
Objects track how many references
point to them.
```

---

## Mental Model 2

```text
Reference Count = 0

↓

Object Can Be Destroyed
```

---

## Mental Model 3

```text
del removes references.

Not objects.
```

---

## Mental Model 4

```text
Reference Counting handles
most memory management.
```

---

## Mental Model 5

```text
Garbage Collection handles
cyclic references.
```

---

## Mental Model 6

```text
Reachability is what matters.
```

---

## Mental Model 7

```text
Resource cleanup and memory cleanup
are different problems.
```

---

## Mental Model 8

```text
Context Managers manage resources.

Garbage Collection manages memory.
```

---

# Complete Picture

Example:

```python
a = [1,2]

b = a
```

Memory:

```text
a ───┐
     │
     ▼

 [1,2]

     ▲
     │

b ───┘
```

Reference Count:

```text
2
```

---

```python
del a
```

Reference Count:

```text
1
```

Object survives.

---

```python
del b
```

Reference Count:

```text
0
```

Object destroyed.

---

Cycle Example:

```text
A ↔ B
```

Even with:

```text
No external references
```

Reference counts remain positive.

Garbage Collector eventually detects:

```text
Unreachable Cycle
```

and removes it.

---

# Golden Rule

```text
Python primarily manages memory using
reference counting.

Objects remain alive while references exist.

When an object's reference count reaches
zero, it becomes eligible for destruction.

Reference cycles are handled by Python's
garbage collector, which detects and removes
unreachable groups of objects.

Memory cleanup and resource cleanup are
different concerns. Use garbage collection
for memory management and context managers
for reliable resource management.
```
