# 19 - type, Metaclasses, and How Classes Are Created

## Prerequisite

From previous lessons:

```text
Everything in Python is an object.

Objects are instances of classes.

Classes define behavior.

Classes themselves are objects.
```

Natural Question:

```text
Who creates objects?
```

Answer:

```text
Classes
```

Example:

```python
p = Person()
```

Mental Model:

```text
p
 │
 ▼
Person
```

---

Now the deeper question:

```text
Who creates the Person class itself?
```

The answer is:

```text
type
```

This leads to:

```text
Metaclasses
```

---

# The Object Creation Model

Consider:

```python
x = 10
```

Question:

```python
type(x)
```

Output:

```python
<class 'int'>
```

Mental Model:

```text
10
 │
 ▼
int
```

Meaning:

```text
10 is an instance of int.
```

---

Another example:

```python
s = "hello"
```

Mental Model:

```text
"hello"
 │
 ▼
str
```

---

Another example:

```python
nums = [1,2,3]
```

Mental Model:

```text
List Object
 │
 ▼
list
```

---

# User Defined Objects

Example:

```python
class Person:
    pass

p = Person()
```

Ask:

```python
type(p)
```

Output:

```python
<class '__main__.Person'>
```

Mental Model:

```text
p
 │
 ▼
Person
```

Exactly the same pattern.

---

# The Interesting Question

Now ask:

```python
type(Person)
```

Output:

```python
<class 'type'>
```

This is the first mind-bending observation.

Question:

```text
Person is a class.

Why does it have a type?
```

Answer:

```text
Because Person is an object.
```

---

# First Big Mental Model

Normal Object:

```text
Object

created by

Class
```

Example:

```text
p
 │
 ▼
Person
```

---

Class Object:

```text
Class

created by

Metaclass
```

Example:

```text
Person
 │
 ▼
type
```

---

# Classes Are Objects

This is one of the most important Python ideas.

Example:

```python
class Person:
    pass
```

You can:

```python
print(Person)
```

---

Assign:

```python
x = Person
```

---

Pass:

```python
fn(Person)
```

---

Return:

```python
return Person
```

---

Store in collections:

```python
classes = [Person]
```

All of these work because:

```text
Person is an object.
```

---

# What Is type?

Most beginners think:

```python
type(obj)
```

is simply a function.

Not quite.

`type` has multiple roles.

---

# Role 1: Query Object Type

Example:

```python
type(10)
```

Output:

```python
<class 'int'>
```

Here:

```text
type()

is acting like a utility function.
```

---

# Role 2: Class Creator

Example:

```python
class Person:
    pass
```

Internally Python eventually uses:

```python
type(...)
```

to create the class.

Here:

```text
type

acts as a class factory.
```

---

# Role 3: Default Metaclass

Example:

```python
type(Person)
```

Output:

```python
<class 'type'>
```

Meaning:

```text
type created Person.
```

Therefore:

```text
type is the default metaclass.
```

---

# What Is A Metaclass?

Definition:

```text
A metaclass is a class whose instances
are themselves classes.
```

More practically:

```text
A metaclass creates classes.
```

---

# Mental Picture

Normal World:

```text
Object
    ▲
    │
Class
```

---

Metaclass World:

```text
Class
    ▲
    │
Metaclass
```

---

Combined:

```text
Object
    ▲
    │
Class
    ▲
    │
Metaclass
```

---

# How Python Creates A Class

When Python sees:

```python
class Person:
    pass
```

It does NOT magically create the class.

Conceptually Python performs:

```python
Person = type(
    "Person",
    (),
    {}
)
```

---

# Understanding The Arguments

## Argument 1

Class Name:

```python
"Person"
```

---

## Argument 2

Base Classes:

```python
()
```

Empty tuple.

Meaning:

```text
No explicit parent classes.
```

---

## Argument 3

Namespace Dictionary:

```python
{}
```

Contains class members.

---

# Example

Instead of:

```python
class Person:
    pass
```

we can write:

```python
Person = type(
    "Person",
    (),
    {}
)
```

Result:

```text
Person Class Object
```

---

# Dynamic Class Creation

Example:

```python
Person = type(
    "Person",
    (),
    {
        "species": "Human"
    }
)
```

Usage:

```python
print(Person.species)
```

Output:

```text
Human
```

The class was created at runtime.

---

# Namespace Creation

Consider:

```python
class Person:

    species = "Human"

    def greet(self):
        print("Hello")
```

Conceptually Python first builds:

```text
Namespace

{
    "species": "Human",

    "greet": Function Object
}
```

Then passes it to:

```python
type(...)
```

to create the class.

---

# Class Creation Pipeline

Mental Model:

```text
class Person:

    ...
```

↓

```text
Build Namespace
```

↓

```text
Call type(...)
```

↓

```text
Receive Class Object
```

↓

```text
Assign Name Person
```

---

# type Is Also An Object

Now the really interesting part.

Ask:

```python
type(type)
```

Output:

```python
<class 'type'>
```

Looks strange initially.

---

Mental Model:

```text
type
 │
 ▼
type
```

---

# Understanding The Recursion

Examples:

```python
type(10)
```

↓

```text
int
```

---

```python
type(int)
```

↓

```text
type
```

---

```python
type(Person)
```

↓

```text
type
```

---

```python
type(type)
```

↓

```text
type
```

---

Visual Representation

```text
10
 │
 ▼
int
 │
 ▼
type
 │
 ▼
type
```

---

Another example:

```text
p
 │
 ▼
Person
 │
 ▼
type
 │
 ▼
type
```

This recursive structure is fundamental to Python's object model.

---

# Why Metaclasses Exist

Most developers rarely create custom metaclasses.

However frameworks often use them.

Examples:

```text
Django ORM

SQLAlchemy

Pydantic

Enum
```

These frameworks customize class creation.

---

# What Can A Metaclass Do?

Before a class exists:

```text
Class Namespace
```

can be inspected or modified.

Example:

```text
Automatically add attributes

Validate naming rules

Register classes

Generate methods
```

before the final class is created.

---

# Mental Model

```text
Class Definition

↓

Metaclass Executes

↓

Modify Namespace

↓

Create Class

↓

Return Class Object
```

---

# Relationship To Previous Lessons

Objects:

```text
Created by Classes
```

Example:

```python
p = Person()
```

---

Classes:

```text
Created by Metaclasses
```

Example:

```python
Person
```

created by:

```python
type
```

---

Default Metaclass:

```python
type
```

---

Everything Fits Together

```text
Object
    ▲
    │
Class
    ▲
    │
Metaclass (type)
```

---

# Quick Summary

## Object

```text
Instance of a class.
```

Example:

```python
p = Person()
```

---

## Class

```text
Creates objects.
```

Example:

```python
Person
```

---

## Metaclass

```text
Creates classes.
```

Example:

```python
type
```

---

# Golden Mental Models

## Mental Model 1

```text
Objects are created by classes.
```

---

## Mental Model 2

```text
Classes are objects too.
```

---

## Mental Model 3

```text
Classes are created by metaclasses.
```

---

## Mental Model 4

```text
type is the default metaclass.
```

---

## Mental Model 5

```python
type(obj)
```

can be thought of as:

```text
Who created this object?
```

Examples:

```text
10      -> int

p       -> Person

Person  -> type
```

---

## Mental Model 6

```python
type(name, bases, namespace)
```

creates classes dynamically.
```

---

## Mental Model 7

```text
Class Definition

↓

Build Namespace

↓

Call type()

↓

Create Class Object
```

---

## Mental Model 8

```python
type(type)
```

returns:

```python
type
```

because type is both:

Class Creator

and

a Class Object.
```

---

# Complete Picture

```text
10
 │
 ▼
int
 │
 ▼
type
 │
 ▼
type
```

---

```text
p
 │
 ▼
Person
 │
 ▼
type
 │
 ▼
type
```

---

# Golden Rule

```text
Objects are instances of classes.

Classes are themselves objects.

Classes are created by metaclasses.

The default metaclass in Python is type.

When Python executes a class definition,
it ultimately builds a namespace and
creates the class object by calling:

type(name, bases, namespace)
```
