Every Function Object contains:

1. Executable Code
2. Metadata
3. Closure Information

Most functions:

    Closure = None

Functions that reference variables from an
enclosing scope:

    Closure = Cell Objects

Python determines whether a closure is needed
when creating the function object.

If the function uses free variables from an
enclosing scope, closure metadata is populated.
