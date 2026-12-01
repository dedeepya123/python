# 20 - Class Creation Lifecycle

## Prerequisite

From previous lessons:

```text
Objects are created by classes.

Classes are objects.

Classes are created by metaclasses.

The default metaclass is:

type
```

We learned:

```python
type(Person)
```

returns:

```python
<class 'type'>
```

Meaning:

```text
type created the Person class.
```

Natural Question:

```text
What exactly happens when Python sees:

class Person:
    ...

How does the Person class object
come into existence?
```

This lesson answers that question.

---

# The Big Idea

A class definition is not merely a declaration.

It is:

```text
Executable Code
```

Python executes the class definition and then creates
the final class object.

---

# What Most People Think

When Python sees:

```python
class Person:

    species = "Human"

    def greet(self):
        print("Hello")
```

many beginners imagine:

```text
Python instantly creates Person.
```

Not quite.

Several steps occur first.

---

# The Class Creation Pipeline

Conceptually:

```text
Create Namespace

↓

Execute Class Body

↓

Populate Namespace

↓

Choose Metaclass

↓

Call Metaclass

↓

Create Class Object

↓

Assign Name
```

---

# Step 1 - Create Namespace

Before the class exists, Python creates a temporary namespace.

Think:

```python
namespace = {}
```

Mental Model:

```text
Class Workspace

Currently Empty
```

At this point:

```text
Person does not exist yet.
```

---

# Step 2 - Execute The Class Body

Python now executes everything inside:

```python
class Person:

    species = "Human"

    def greet(self):
        print("Hello")
```

just like normal Python code.

---

# Processing Class Variables

Example:

```python
species = "Human"
```

Python executes:

```text
namespace["species"] = "Human"
```

---

Namespace becomes:

```python
{
    "species": "Human"
}
```

---

# Processing Methods

Example:

```python
def greet(self):
    print("Hello")
```

Python creates a function object.

Then stores:

```text
namespace["greet"] = Function Object
```

---

Namespace now becomes:

```python
{
    "species": "Human",

    "greet": Function Object
}
```

---

# Important Insight

At this point:

```text
The Person class still does not exist.
```

Python only has:

```text
A populated namespace dictionary.
```

---

# Class Bodies Execute Immediately

This often surprises people.

Example:

```python
class Person:

    print("Building Person")

    x = 10
```

Output:

```text
Building Person
```

Why?

Because:

```text
The class body executes while Python
is building the namespace.
```

---

# Another Example

```python
class Person:

    print("Step 1")

    y = 20

    print("Step 2")
```

Output:

```text
Step 1

Step 2
```

before the class is created.

---

# Mental Model

```text
Class Body

=

Code Executed During
Class Creation
```

---

# Step 3 - Determine The Metaclass

Python asks:

```text
Which metaclass should create this class?
```

Most of the time:

```text
type
```

is selected automatically.

---

Mental Model:

```text
Metaclass

↓

Class Factory
```

---

# Step 4 - Call The Metaclass

Python now performs something approximately equivalent to:

```python
Person = type(
    "Person",
    (),
    namespace
)
```

---

# Understanding The Arguments

## Name

```python
"Person"
```

The future class name.

---

## Bases

```python
()
```

The parent classes.

No inheritance here.

---

## Namespace

The dictionary built earlier.

Example:

```python
{
    "species": "Human",

    "greet": Function Object
}
```

---

# Result

The metaclass:

```python
type(...)
```

creates:

```text
Person Class Object
```

---

# Step 5 - Assign The Result

Python assigns:

```python
Person = Class Object
```

Now:

```text
Person exists.
```

---

# Complete Visualization

Example:

```python
class Person:

    species = "Human"

    def greet(self):
        print("Hello")
```

Execution:

```text
Create Namespace

↓

{}
```

↓

```text
Execute Class Body
```

↓

```text
{
    "species": "Human",

    "greet": Function Object
}
```

↓

```text
Call type(
    "Person",
    (),
    namespace
)
```

↓

```text
Person Class Object
```

↓

```text
Assign Name Person
```

---

# Dynamic Class Creation

Because classes are objects, we can create them manually.

Example:

```python
Person = type(
    "Person",
    (),
    {}
)
```

This creates a class.

---

Usage:

```python
p = Person()
```

Works normally.

---

# Classes Store Namespaces

Example:

```python
class Person:

    species = "Human"

    def greet(self):
        pass
```

Conceptually:

```text
Person Class Object

Namespace

{
    "species": "Human",

    "greet": Function Object
}
```

Methods and class attributes come from this namespace.

---

# Class Attributes vs Instance Attributes

Class Creation:

```python
class Person:

    species = "Human"
```

Stored in:

```text
Class Namespace
```

---

Later:

```python
p = Person()

p.name = "Dedeepya"
```

Stored in:

```text
Instance Namespace
```

---

Mental Model

```text
Class Attributes

belong to Class Object
```

---

```text
Instance Attributes

belong to Instance Object
```

---

# Class Creation Hooks

Python provides hooks that run during class creation.

Example:

```python
class Base:

    def __init_subclass__(cls):

        print(
            f"Created {cls.__name__}"
        )
```

Now:

```python
class Child(Base):
    pass
```

Output:

```text
Created Child
```

---

# Why Frameworks Care

Frameworks often use class creation hooks.

Examples:

```text
Django ORM

SQLAlchemy

Pydantic

Enum
```

Common use cases:

```text
Validation

Class Registration

Automatic Method Creation

Metadata Extraction
```

---

# Relationship To __new__ And __init__

You already know object creation.

Example:

```python
p = Person()
```

Object lifecycle:

```text
Class

↓

__new__()

↓

Create Object

↓

__init__()

↓

Initialize Object
```

---

Class creation follows a similar pattern.

Conceptually:

```text
Metaclass

↓

__new__()

↓

Create Class

↓

__init__()

↓

Initialize Class
```

---

# Object Creation vs Class Creation

## Object Creation

```text
Class

↓

__new__()

↓

Object

↓

__init__()
```

---

## Class Creation

```text
Metaclass

↓

__new__()

↓

Class

↓

__init__()
```

---

# Connection To Previous Lesson

Previous Lesson:

```text
Who creates classes?

↓

type
```

---

Current Lesson:

```text
How are classes created?

↓

Namespace

↓

Execute Body

↓

Call type()

↓

Create Class Object
```

---

# Quick Summary

## Class Definition

```text
Executable Code
```

---

## Namespace

```text
Temporary dictionary holding
attributes and methods.
```

---

## Class Body

```text
Executed before the class exists.
```

---

## Metaclass

```text
Creates the class object.
```

---

## Default Metaclass

```python
type
```

---

# Golden Mental Models

## Mental Model 1

```text
Class definitions execute code.
```

---

## Mental Model 2

```text
The class body executes before
the final class object exists.
```

---

## Mental Model 3

```text
Methods and class attributes are first
stored in a namespace dictionary.
```

---

## Mental Model 4

```python
type(name, bases, namespace)
```

creates the class.
```

---

## Mental Model 5

```text
Class Creation

=

Build Namespace

+

Execute Body

+

Call Metaclass
```

---

## Mental Model 6

```text
The class object is created only after
the class body finishes execution.
```

---

## Mental Model 7

```text
Class variables belong to the class.

Instance variables belong to instances.
```

---

# Complete Picture

```python
class Person:

    species = "Human"

    def greet(self):
        pass
```

Conceptually:

```text
Create Empty Namespace

↓

Execute Body

↓

{
    "species": "Human",

    "greet": Function Object
}
```

↓

```text
Call

type(
    "Person",
    (),
    namespace
)
```

↓

```text
Create Person Class Object
```

↓

```text
Assign Name Person
```

---

# Golden Rule

```text
A class definition is executable code.

Python first creates a temporary namespace
and executes the class body to populate it.

The resulting namespace is then passed to
the metaclass (usually type), which creates
the final class object.

Only after this process completes does the
class name refer to the newly created class.
```
