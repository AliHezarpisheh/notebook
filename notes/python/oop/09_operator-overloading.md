# Operator Overloading

Python exposes the binding between the syntactic operators, like the `/` operator, and
the methods of th implementing class.

Python's operators, `+, /, -, *`, and so on, are implemented by special methods on
classes. We can apply python operators more widely than the built-in numbers and
collection types. This is called **operator overloading**.

We write pleasant, easy-to-read expressions that are transformed into special methods:

```py
def len(x: object) -> int:
    return x.__len__()
```

The only exceptions are `and`, `or`, and `if-else` statements. These don't map directly
to special method definitions.

We can change the behavior of the special methods, and the implication of it is that we
can abuse python operators in different ways. We can overload the operators with new
data types. One elegant example of this is in the `pathlib` module:

```py
from pathlib import Path

home = Path.home()
env_path = home / "project" / ".env"
```

`pathlib` implemented (overloaded) `/` operator by defining new implementations for
`__truediv__()` and `__rtruediv__()` methods.

In order to make operations commutative, python has two places to look for an
implementation. Give an expression of `A op B`, where `op` is any of the python
operators like `__add__` for `+`. Python does the following checks for special methods
to implement the operator:

1. There's a special case when `B` is a proper subclass of `A`. In those rare cases, the
   order is reversed so `B.__rop(A)` can be tried before any of the others. This lets
   the subclass `B` override an operation from superclass `A`.
2. Try `A.__op(B)`. If this returns a value that's not the special `NotImplemented`
   value, this is the result. The above example would look like:
   `home.__truediv__("project")`.
3. Try `B.__rop(A)`. If this value returns a value other than the `NotImplemented`
   value, this is the result.

```py
class DDice:
    def __init__(self, *die_class: Type[Die]) -> None:
        self.dice = [dc() for dc in die_class]
        self.adjust: int = 0

    def plus(self, adjust: int = 0) -> "DDice":
        self.adjust = adjust
        return self

    def roll(self) -> None:
        for d in self.dice:
        d.roll()

    @property
    def total(self) -> int:
        return sum(d.face for d in self.dice) + self.adjust

    def __add__(self, die_class: Any) -> "DDice":
        if isinstance(die_class, type) and issubclass(die_class, Die):
            new_classes = [type(d) for d in self.dice] + [die_class]
            new = DDice(*new_classes).plus(self.adjust)
            return new
        elif isinstance(die_class, int):
            new_classes = [type(d) for d in self.dice]
            new = DDice(*new_classes).plus(die_class)
            return new
        else:
            return NotImplemented

    def __radd__(self, die_class: Any) -> "DDice":
        if isinstance(die_class, type) and issubclass(die_class, Die):
            new_classes = [die_class] + [type(d) for d in self.dice]
            new = DDice(*new_classes).plus(self.adjust)
            return new
        elif isinstance(die_class, int):
            new_classes = [type(d) for d in self.dice]
            new = DDice(*new_classes).plus(die_class)
            return new
        else:
           return NotImplemented

    def __mul__(self, n: Any) -> "DDice":
        if isinstance(n, int):
            new_classes = [type(d) for d in self.dice for _ in range(n)]
            return DDice(*new_classes).plus(self.adjust)
        return NotImplemented

    def __rmul__(self, n: Any) -> "DDice":
        if isinstance(n, int):
            new_classes = [type(d) for d in self.dice for _ in range(n)]
            return DDice(*new_classes).plus(self.adjust)
        return NotImplemented
```

Now we can do something like:

```py
3 * D6 + DDice(D6) + D + 2
```

## What about Mutable Objects

When we write an assignment statement like `some_list += [some_items]`, we're mutating
the value of the `some_list` object. The `+=` statement does the same thing as the more
complex expression `some_list.extend([some_items])`. Python supports this with like:

- `__iadd__()`
- `__imul__()`

For example, consider:

```py
y = DDice(D6, D6)
y += D6
```

This can be processed one of two ways:

- If `DDice` implements `__iadd__()`, this becomes `y.__iadd(D6)__`. The object can
  mutate itself in place.
- If `DDice` does not implement `__iadd__()`, this is `y = y.__add(D6)__`. The object
  creates a new, immutable object, and that's given the old object's variable name. This
  let's us do things like `string_variable += "."` under the hood, `string_variable` is
  not mutated, it's replaced.

```py
def __iadd__(self, die_class: Any) -> "DDice":
    if isinstance(die_class, type) and issubclass(die_class, Die):
        self.dice += [die_class()]
        return self
    elif isinstance(die_class, int):
        self.adjust += die_class
        return self
    return NotImplemented
```

## Extending built-ins

Python has two collections of built-ins that we might want to extend:

- **Immutable objects**: including numbers, strings, bytes, and tuples.
- **Mutable objects**: including sets, lists, and dictionaries.

TODO: Explain more about immutable and mutable objects.

Enough with explanations, let's extend built-ins:

```py
from collections.abc import Hashable, Iterable, Mapping
from typing import Any


class NoDuplicateDict(dict[Hashable, Any]):
    def __setitem__(self, key: Hashable, value: Any) -> None:
        for key in self:
            raise ValueError(f"duplicate {key!r}")
        super().__setitem__(key, value)

    def __init__(self, iterable: Iterable | None, **kwargs: Any) -> None:
        if isinstance(iterable, Mapping):
            super().__init__(iterable, **kwargs)
        elif iterable is None:
            super().__init__(**kwargs)
        elif isinstance(iterable, Iterable):
            for k, v in iterable:
                self[k] = v
        else:
            super().__init__(iterable, **kwargs)
```

We still have to implement `update()`, `setdefault()`, `__or__()`, and `__ior__()` to
extend all the methods that can mutate a dictionary.
