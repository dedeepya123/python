# 21 - Variables, References, and Mutability

## Prerequisite

From previous lessons:

```text
Everything in Python is an object.

Variables store references to objects.

Objects exist independently of variables.
```

Natural Question:

```python
a = [1, 2]

b = a

b.append(3)
```

Why did:

```python
a
```

also change?

This lesson answers one of the most important
questions in Python:

```text
What exactly do variables store?
```

and

```text
What is the difference between

Mutation

and

Rebinding?
```

---

# The Biggest Misconception

Many beginners imagine:

```python
x = 10
```

as:

```text
Variable x

contains

10
```

This mental model leads to confusion later.

---

# Correct Mental Model

Variables do NOT contain objects.

Variables store:

```text
References
```

to objects.

---

Example:

```python
x = 10
```

Mental Model:

```text
x
 │
 ▼
10 Object
```

---

Think:

```text
Variable

↓

Reference

↓

Object
```

---

# Everything Is An Object

Example:

```python
x = 10
```

```text
x
 │
 ▼
Integer Object
```

---

```python
name = "Dedeepya"
```

```text
name
 │
 ▼
String Object
```

---

```python
nums = [1,2,3]
```

```text
nums
 │
 ▼
List Object
```

Variables merely point to objects.

---

# Assignment Does NOT Copy Objects

Example:

```python
a = [1,2]

b = a
```

Many beginners imagine:

```text
a ───► [1,2]

b ───► [1,2]
```

meaning:

```text
Two lists exist.
```

Wrong.

---

Actual Model:

```text
a ───┐
     │
     ▼

   [1,2]

     ▲
     │

b ───┘
```

Only:

```text
One List Object
```

exists.

Both variables reference it.

---

# Assignment Copies References

This is extremely important.

Example:

```python
b = a
```

Python performs:

```text
Copy Reference

NOT

Copy Object
```

---

Mental Model

Before:

```text
a ───► Object
```

After:

```text
a ───► Object

b ───► Object
```

Same object.

More references.

---

# Object Identity

Every object has an identity.

Check with:

```python
id(obj)
```

Example:

```python
a = [1,2]

b = a
```

Then:

```python
id(a)

id(b)
```

Result:

```text
Same Identity
```

because:

```text
Same Object
```

---

# Identity vs Equality

This is one of the most important distinctions.

---

## Equality

Operator:

```python
==
```

Question:

```text
Do these objects contain
equivalent values?
```

---

Example:

```python
a = [1,2]

b = [1,2]
```

Check:

```python
a == b
```

Result:

```python
True
```

because contents match.

---

## Identity

Operator:

```python
is
```

Question:

```text
Are these the exact same object?
```

---

Example:

```python
a is b
```

Result:

```python
False
```

because different list objects exist.

---

# Visualization

```python
a = [1,2]

b = [1,2]
```

Mental Model:

```text
a ───► [1,2]

b ───► [1,2]
```

Different objects.

---

Therefore:

```python
a == b
```

↓

```text
True
```

because values match.

---

```python
a is b
```

↓

```text
False
```

because identities differ.

---

# Mutation

Definition:

```text
Changing the contents of
an existing object.
```

Example:

```python
nums = [1,2]
```

Mutate:

```python
nums.append(3)
```

Before:

```text
[1,2]
```

After:

```text
[1,2,3]
```

Same object.

Different contents.

---

# Mutation Does NOT Create A New Object

Example:

```python
nums.append(3)
```

Mental Model:

Before:

```text
nums
 │
 ▼

[1,2]
```

After:

```text
nums
 │
 ▼

[1,2,3]
```

Same object.

Modified in place.

---

# Mutable Objects

Definition:

```text
Objects that can change
after creation.
```

Examples:

```python
list

dict

set
```

---

Example:

```python
d = {"a": 1}

d["b"] = 2
```

Dictionary mutated.

Same object.

---

# Immutable Objects

Definition:

```text
Objects that cannot change
after creation.
```

Examples:

```python
int

float

str

tuple
```

---

Example

```python
x = 10
```

Then:

```python
x = x + 1
```

Many beginners think:

```text
10 became 11
```

Not true.

---

Actual Model

Before:

```text
x
 │
 ▼
10
```

---

Create:

```text
11
```

---

Rebind:

```text
x
 │
 ▼
11
```

---

The integer:

```text
10
```

never changes.

---

# Why Mutable Objects Cause Confusion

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

---

Now:

```python
b.append(3)
```

Python mutates:

```text
The List Object
```

Result:

```text
a ───┐
     │
     ▼

 [1,2,3]

     ▲
     │

b ───┘
```

Both variables see the change.

---

# Rebinding

Many people confuse rebinding with mutation.

They're different.

---

Example:

```python
b = [100]
```

This does NOT modify the old list.

Instead:

```text
b now references a different object.
```

---

Mental Model

Before:

```text
a ───┐
     │
     ▼

 [1,2]

     ▲
     │

b ───┘
```

---

After:

```python
b = [100]
```

Result:

```text
a ───► [1,2]

b ───► [100]
```

---

Old object unchanged.

Only reference changed.

---

# Mutation vs Rebinding

## Mutation

```python
lst.append(3)
```

Changes:

```text
Object Contents
```

---

Effect visible through every reference.

---

## Rebinding

```python
lst = [1,2,3]
```

Changes:

```text
Reference
```

---

Effect local to that variable.

---

# Function Arguments

This is another common confusion.

---

Example

```python
def add_item(lst):

    lst.append(100)
```

Call:

```python
nums = [1,2]

add_item(nums)
```

---

Question:

```text
Why did nums change?
```

Because:

```text
The parameter receives another
reference to the same object.
```

---

Mental Model

Function call:

```python
add_item(nums)
```

creates:

```text
nums ──┐
        │
        ▼

      [1,2]

        ▲
        │

lst ────┘
```

---

Then:

```python
lst.append(100)
```

mutates that object.

Result:

```python
[1,2,100]
```

visible through both names.

---

# Rebinding Inside Functions

Example:

```python
def fn(lst):

    lst = [100]
```

Call:

```python
nums = [1,2]

fn(nums)
```

---

Mental Model

Initially:

```text
nums ───► [1,2]

lst  ───► [1,2]
```

---

After:

```python
lst = [100]
```

Result:

```text
nums ───► [1,2]

lst  ───► [100]
```

Only local variable changed.

---

Original list unchanged.

---

# Python's Argument Passing Model

Python is NOT:

```text
Pass By Value
```

and not exactly:

```text
Pass By Reference
```

Most accurate description:

```text
Pass By Object Reference

or

Pass By Sharing
```

Meaning:

```text
The function receives another
reference to the same object.
```

---

# Quick Summary

## Variable

```text
Stores Reference.
```

---

## Assignment

```text
Copies Reference.

Not Object.
```

---

## Identity

```text
Checked using:

is
```

---

## Equality

```text
Checked using:

==
```

---

## Mutation

```text
Changes Existing Object.
```

---

## Rebinding

```text
Changes Variable Reference.
```

---

## Mutable Object

```text
Can be modified.

Examples:

list
dict
set
```

---

## Immutable Object

```text
Cannot be modified.

Examples:

int
float
str
tuple
```

---

# Golden Mental Models

## Mental Model 1

```text
Variables do not store objects.

Variables store references.
```

---

## Mental Model 2

```text
Assignment copies references.

Not objects.
```

---

## Mental Model 3

```text
a = b

usually means:

Two Names

One Object
```

---

## Mental Model 4

```text
==

Compare Values
```

---

## Mental Model 5

```text
is

Compare Identity
```

---

## Mental Model 6

```text
Mutation changes objects.

Rebinding changes references.
```

---

## Mental Model 7

```text
Function arguments receive another
reference to the same object.
```

---

## Mental Model 8

```text
Most Python bugs involving lists,
dicts, and sets come from forgetting
that assignment copies references.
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

---

Mutation:

```python
b.append(3)
```

Result:

```text
a ───┐
     │
     ▼

 [1,2,3]

     ▲
     │

b ───┘
```

---

Rebinding:

```python
b = [100]
```

Result:

```text
a ───► [1,2,3]

b ───► [100]
```

---

# Golden Rule

```text
Variables store references to objects.

Assignment copies references, not objects.

Mutable objects can be modified in place,
while immutable objects require creation of
new objects.

Most Python confusion comes from mixing up
mutation of objects with rebinding of variables.
```
