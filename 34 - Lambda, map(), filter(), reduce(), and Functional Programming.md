# 34 - Lambda, map(), filter(), reduce(), and Functional Programming

## Prerequisite

From previous lessons:

```text
Functions are objects.
```

Example:

```python
def add(a, b):

    return a + b
```

We can:

```python
x = add

x(1,2)
```

because:

```text
Functions are first-class objects.
```

---

We can also:

```python
pass functions
```

to other functions.

Example:

```python
def execute(fn):

    return fn()
```

This ability forms the foundation of:

```text
Functional Programming
```

in Python.

---

# The Big Idea

Functional programming treats:

```text
Functions

as

Data
```

---

Meaning:

```text
Store Functions

Pass Functions

Return Functions

Compose Functions
```

---

Many Python features rely on this idea:

```python
lambda

map

filter

reduce

sorted(key=...)
```

---

# Lambda Functions

A lambda is:

```text
An Anonymous Function
```

---

Normal function:

```python
def square(x):

    return x * x
```

---

Equivalent lambda:

```python
lambda x: x * x
```

---

Mental Model:

```text
lambda

=

Small Function

Without A Name
```

---

# First Example

Normal:

```python
def double(x):

    return x * 2
```

---

Lambda:

```python
double = lambda x: x * 2
```

---

Usage:

```python
double(5)
```

Output:

```text
10
```

---

# Lambda Syntax

General Form:

```python
lambda arguments: expression
```

---

Example:

```python
lambda x: x + 1
```

---

Example:

```python
lambda a, b: a + b
```

---

Example:

```python
lambda name:
    name.upper()
```

---

# Lambda vs Normal Function

Normal:

```python
def add(a,b):

    return a+b
```

---

Lambda:

```python
lambda a,b: a+b
```

---

Difference:

```text
Lambda

↓

Single Expression Only
```

---

Cannot contain:

```python
for

while

multiple statements

return
```

---

# When Are Lambdas Useful?

Most useful when a function is needed:

```text
Only Once
```

---

Example:

```python
numbers = [1,2,3]

numbers.sort(
    key=lambda x: -x
)
```

No need to create:

```python
def helper(...)
```

for one-time use.

---

# map()

Question:

Suppose:

```python
nums = [1,2,3,4]
```

We want:

```python
[2,4,6,8]
```

---

Traditional:

```python
result = []

for n in nums:

    result.append(n * 2)
```

---

map():

```python
result = map(
    lambda x: x * 2,
    nums
)
```

---

Convert to list:

```python
list(result)
```

Output:

```python
[2,4,6,8]
```

---

# What map() Does

Mental Model:

```text
Apply Function

To Every Element
```

---

Visualization:

```text
1 → double → 2

2 → double → 4

3 → double → 6

4 → double → 8
```

---

# General Pattern

```python
map(
    function,
    iterable
)
```

---

Example:

```python
map(
    str,
    [1,2,3]
)
```

Result:

```text
["1","2","3"]
```

---

# filter()

Question:

From:

```python
[1,2,3,4,5,6]
```

keep only:

```text
Even Numbers
```

---

Traditional:

```python
result = []

for n in nums:

    if n % 2 == 0:

        result.append(n)
```

---

filter():

```python
result = filter(
    lambda x:
        x % 2 == 0,
    nums
)
```

---

Convert:

```python
list(result)
```

Output:

```text
[2,4,6]
```

---

# What filter() Does

Mental Model:

```text
Keep Elements

Where Function Returns True
```

---

Visualization:

```text
1 → False → Remove

2 → True → Keep

3 → False → Remove

4 → True → Keep
```

---

# General Pattern

```python
filter(
    condition_function,
    iterable
)
```

---

# reduce()

Most misunderstood functional tool.

---

Question:

Given:

```python
[1,2,3,4]
```

Calculate:

```python
1+2+3+4
```

---

Without reduce:

```python
total = 0

for x in nums:

    total += x
```

---

Using reduce:

```python
from functools import reduce
```

---

```python
reduce(
    lambda a,b:
        a+b,
    nums
)
```

Result:

```text
10
```

---

# What reduce() Does

Mental Model:

```text
Combine Elements

Into One Result
```

---

Visualization:

```text
1 and 2

↓

3

3 and 3

↓

6

6 and 4

↓

10
```

---

Result:

```text
Single Value
```

---

# General Pattern

```python
reduce(
    combine_function,
    iterable
)
```

---

Example

Maximum:

```python
reduce(
    lambda a,b:
        max(a,b),
    nums
)
```

---

# Functional Pipeline

Example:

```python
nums = [1,2,3,4,5,6]
```

---

Step 1

Keep evens:

```python
filter(
    lambda x:
        x % 2 == 0,
    nums
)
```

Result:

```text
[2,4,6]
```

---

Step 2

Double:

```python
map(
    lambda x:
        x * 2,
    result
)
```

Result:

```text
[4,8,12]
```

---

Step 3

Sum:

```python
reduce(
    lambda a,b:
        a+b,
    result
)
```

Result:

```text
24
```

---

Mental Model:

```text
Filter

↓

Transform

↓

Combine
```

---

# List Comprehensions vs map/filter

Modern Python usually prefers:

```python
[x * 2 for x in nums]
```

instead of:

```python
map(
    lambda x:
        x * 2,
    nums
)
```

---

Similarly:

```python
[x for x in nums
 if x % 2 == 0]
```

instead of:

```python
filter(...)
```

---

Many developers find comprehensions more readable.

---

# Why Learn map/filter/reduce Then?

Because:

```text
Old Code Uses Them

Functional Libraries Use Them

They Teach Functional Thinking
```

---

# Functions Returning Functions

Example:

```python
def multiplier(n):

    return (
        lambda x:
        x * n
    )
```

---

Usage:

```python
double = multiplier(2)

double(10)
```

Result:

```text
20
```

---

Notice:

```text
Lambda

+

Closure
```

working together.

---

# Relationship To Previous Lessons

Functions:

```text
Functions Are Objects
```

---

Closures:

```text
Lambda Can Capture Variables
```

---

Decorators:

```text
Use Higher-Order Functions
```

---

Callable Protocol:

```text
Functions Implement __call__()
```

---

Everything connects back to:

```text
Functions As First-Class Objects
```

---

# Quick Summary

## Lambda

```text
Anonymous Function
```

---

## map()

```text
Transform Each Element
```

---

## filter()

```text
Keep Matching Elements
```

---

## reduce()

```text
Combine Elements Into One Value
```

---

# Golden Mental Models

## Mental Model 1

```text
Functions can be treated
like data.
```

---

## Mental Model 2

```text
Lambda

=

Small Anonymous Function
```

---

## Mental Model 3

```text
map()

Transform
```

---

## Mental Model 4

```text
filter()

Select
```

---

## Mental Model 5

```text
reduce()

Combine
```

---

## Mental Model 6

```text
Functional Programming

=

Pass Functions To Functions
```

---

## Mental Model 7

```text
map

filter

reduce

operate on iterables.
```

---

# Complete Picture

Input:

```text
[1,2,3,4,5,6]
```

---

Filter:

```text
[2,4,6]
```

---

Map:

```text
[4,8,12]
```

---

Reduce:

```text
24
```

Pipeline:

```text
Data

↓

filter()

↓

map()

↓

reduce()

↓

Result
```

---

# Golden Rule

```text
Lambda functions provide a compact way to
create anonymous functions.

map() transforms data, filter() selects data,
and reduce() combines data.

Together they form the core functional
programming tools in Python and demonstrate
Python's ability to treat functions as
first-class objects.
```
