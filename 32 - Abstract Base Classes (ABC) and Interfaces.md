# 32 - Abstract Base Classes (ABC) and Interfaces

## Prerequisite

From previous lessons:

```text
Python focuses heavily on behavior.

Protocols define behavior through
special methods.
```

Examples:

```python
__iter__()

__next__()

__call__()

__enter__()
```

Python often asks:

```text
Can you behave like this?
```

instead of:

```text
What class are you?
```

Natural Question:

```text
Can we require subclasses to implement
certain methods?

Can we define a contract that all
subclasses must follow?
```

The answer is:

```text
Abstract Base Classes (ABC)
```

---

# The Problem

Consider:

```python
class Animal:

    def speak(self):
        pass
```

---

Subclasses:

```python
class Dog(Animal):

    def speak(self):

        print("Woof")
```

---

```python
class Cat(Animal):

    def speak(self):

        print("Meow")
```

Works.

---

But nothing prevents:

```python
class Fish(Animal):
    pass
```

---

Now:

```python
Fish().speak()
```

Does nothing useful.

---

Question:

```text
Can Python enforce:

Every Animal must implement speak() ?
```

Yes.

---

# Abstract Base Classes

Python provides:

```python
from abc import ABC
```

---

Example:

```python
from abc import ABC

class Animal(ABC):
    pass
```

Now:

```text
Animal

is an Abstract Base Class.
```

---

# What Is An ABC?

Definition:

```text
A class intended to be inherited from,
but not instantiated directly.
```

---

Mental Model:

```text
Template

or

Contract

for subclasses.
```

---

# Abstract Methods

Python provides:

```python
@abstractmethod
```

---

Example:

```python
from abc import (
    ABC,
    abstractmethod
)

class Animal(ABC):

    @abstractmethod
    def speak(self):
        pass
```

---

Now:

```python
Animal()
```

produces:

```text
TypeError
```

---

Why?

Because:

```text
Animal has unimplemented
abstract methods.
```

---

# Abstract Class Contract

Animal now says:

```text
Every subclass must implement:

speak()
```

---

Example:

```python
class Dog(Animal):

    def speak(self):

        print("Woof")
```

Valid.

---

Example:

```python
class Fish(Animal):
    pass
```

Invalid.

---

Instantiation:

```python
Fish()
```

produces:

```text
TypeError
```

---

# Mental Model

```text
ABC

↓

Define Required Behavior
```

---

```text
Subclass

↓

Must Implement Behavior
```

---

# Why Is This Useful?

Suppose we're designing:

```text
Payment System
```

---

We define:

```python
class PaymentGateway(ABC):

    @abstractmethod
    def charge(self, amount):
        pass
```

---

Subclasses:

```python
class StripeGateway:
```

---

```python
class PayPalGateway:
```

---

```python
class RazorpayGateway:
```

---

Each gateway must provide:

```python
charge()
```

---

The ABC guarantees this.

---

# ABC As Interface

Many languages provide:

```text
Interfaces
```

such as:

```text
Java

C#

TypeScript
```

---

Python doesn't have a dedicated:

```text
interface
```

keyword.

---

ABC is Python's closest equivalent.

---

Mental Model:

```text
ABC

≈

Interface
```

---

# Multiple Abstract Methods

Example:

```python
class Database(ABC):

    @abstractmethod
    def connect(self):
        pass

    @abstractmethod
    def disconnect(self):
        pass
```

---

Subclass:

```python
class PostgreSQL(Database):

    def connect(self):
        ...

    def disconnect(self):
        ...
```

Valid.

---

Missing one:

```python
class PostgreSQL(Database):

    def connect(self):
        ...
```

Invalid.

---

Instantiation fails.

---

# Abstract Properties

Can be required too.

Example:

```python
class Person(ABC):

    @property

    @abstractmethod
    def name(self):
        pass
```

---

Subclass must provide:

```python
name
```

property.

---

# Abstract Class Methods

Example:

```python
class Base(ABC):

    @classmethod

    @abstractmethod
    def build(cls):
        pass
```

---

Subclasses must implement:

```python
build()
```

---

# Concrete Methods In ABCs

ABCs can still contain normal code.

Example:

```python
class Animal(ABC):

    @abstractmethod
    def speak(self):
        pass

    def run(self):

        print("Running")
```

---

Subclasses inherit:

```python
run()
```

normally.

---

Only:

```text
abstract methods

must be implemented.
```

---

# Duck Typing vs ABC

Earlier we learned:

```text
Duck Typing
```

---

Example:

```python
def make_noise(animal):

    animal.speak()
```

No ABC needed.

---

Any object with:

```python
speak()
```

works.

---

Example:

```python
class Robot:

    def speak(self):

        print("Beep")
```

Works perfectly.

---

# Why Use ABC Then?

Duck typing says:

```text
Behavior is enough.
```

---

ABC says:

```text
Explicitly document
required behavior.
```

---

Trade-off:

```text
Duck Typing

Flexible
```

---

```text
ABC

Safer
More Structured
```

---

# isinstance() With ABCs

Example:

```python
class Animal(ABC):
    pass
```

---

```python
class Dog(Animal):
    pass
```

---

Check:

```python
isinstance(
    Dog(),
    Animal
)
```

Result:

```python
True
```

---

ABCs integrate normally with:

```python
isinstance()

issubclass()
```

---

# Relationship To Previous Lessons

Protocols:

```text
Behavior Contract
```

---

ABCs:

```text
Explicit Behavior Contract
```

---

Inheritance:

```text
Shares Implementation
```

---

ABCs:

```text
Enforce Implementation
```

---

# Quick Summary

## ABC

```text
Abstract Base Class
```

---

Purpose:

```text
Define Required Behavior
```

---

## abstractmethod

```text
Marks method as required.
```

---

## Abstract Class

```text
Cannot be instantiated until
all abstract methods are implemented.
```

---

# Golden Mental Models

## Mental Model 1

```text
ABC

=

Contract For Subclasses
```

---

## Mental Model 2

```text
@abstractmethod

=

Required Method
```

---

## Mental Model 3

```text
ABCs define what must exist.

Subclasses define how it works.
```

---

## Mental Model 4

```text
ABCs are Python's closest equivalent
to interfaces.
```

---

## Mental Model 5

```text
Abstract classes may contain
real implementations too.
```

---

## Mental Model 6

```text
Duck Typing focuses on behavior.

ABCs focus on explicit contracts.
```

---

# Complete Picture

```python
class Animal(ABC):

    @abstractmethod
    def speak(self):
        pass
```

↓

```python
class Dog(Animal):

    def speak(self):

        print("Woof")
```

↓

```python
Dog()
```

Valid.

---

```python
class Fish(Animal):
    pass
```

↓

```python
Fish()
```

Error.

---

# Golden Rule

```text
Abstract Base Classes (ABCs) define
contracts for subclasses.

Methods marked with @abstractmethod
must be implemented before a subclass
can be instantiated.

ABCs allow Python developers to enforce
required behavior while still benefiting
from inheritance and shared code.
```
