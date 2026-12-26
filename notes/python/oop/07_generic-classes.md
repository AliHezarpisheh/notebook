# Generic Classes

## What is a Generic Class

TODO: What are generic classes?

Most of python's generic classes (like `list`, `dict`, and `set`) can be used as type
hints, and these type hints can be parameterized to narrow the domain. This concept of
**parameterizing** a generic type to make it more specific often applies to abstract
classes, too.

Generic classes have an implicit relationship with `Any`, which should be narrow down to
a more specific type.

The concept of an abstract base class is closely tied to the idea of a generic class. An
abstract base class is often generic with respect to some detail that is supplied by a
concrete implementation.

## `TypeVar`
