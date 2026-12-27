# Metaclasses

1. We create objects from classes by instantiating a class. Instantiating a class is
   done by calling the class: `()`.
2. A class is another object with two very limited jobs: it has the special methods used
   to create and manage instances of the class, and it also acts as a container for the
   method definitions for objects of the class. We create class objects by using `class`
   keyword.
3. The `type` class is the internal object that builds our application classes. When we
   enter the code for a class, the details of the construction are actually the
   responsibility of methods of the `type` class.

**The `type` object is called metaclass, the class used to build classes.** Most of the
time, we're perfectly happy with letting a `class` statement be handled by the `type`
metaclass so our application code can run. There's one place, however, where we might
want to change how `type` works.

![metaclasses](./images/metaclasses.png)

The `class` statement is used to locate the appropriate metaclass and if no special
`metaclass=` is provided, then the `type` class is used. The `type` class will prepare a
new empty dictionary, called a namespace, and then various statements in the class
populate this container with attributes and method definitions. Finally, the `__new__()`
step completes creation of the class.

![Creating Metaclasses](./images/create-metaclasses.png)

> ⚠ Don't use metaclasses unless you've a clear and specific use case when you concluded
> that using metaclasses is part of the best solution you arrive with. Why? Because
> metaclasses change the way class objects are build, with the potential to redefine
> what it means to be a class. This would be hard to read and maintain.

## Structure

```py
import logging
from functools import wraps
from typing import Type, Any


class DieMeta(abc.ABCMeta):
    def __new__(
        metaclass: Type[type],
        name: str,
        bases: tuple[type, ...],
        namespace: dict[str, Any],
        **kwargs: Any,
    ) -> "DieMeta":
        if "roll" in namespace and not getattr(
            namespace["roll"], "__isabstractmethod__", False
        ):
            namespace.setdefault("logger", logging.getLogger(name))
            original_method = namespace["roll"]

        @wraps(original_method)
        def logged_roll(self: "DieLog") -> None:
            original_method(self)
            self.logger.info(f"Rolled {self.face}")

        namespace["roll"] = logged_roll
        new_object = cast(
            "DieMeta", abc.ABCMeta.__new__(
                metaclass, name, bases, namespace
            )
        )
        return new_object
```

The `__new__()` method must return the new class definition.

The `__new__()` method is given a bewildering pile of argument values:

- The **metaclass** parameter is a reference to the metaclass doing doing the work.
  Instead, the metaclass itself is passed as a parameter to each method. It's a bit like
  the self value provided to an object, but it's the class, not an instance of a class.
- The **name** parameter is the name of the target class, taken from the original
  `class` statement.
- The **bases** parameter is the list of base classes.
- The **namespace** parameter is a dictionary that was started by the `__prepare__()`
  method of the built-in `type`. The dictionary gets updated when the body of the class
  executes. `def` statements and assignment statements will create items in this
  dictionary.
- **kwargs** stores anything we give at class definition time:
  `class Sub(Super, otherparam="something")`.

So, we found out that `__prepare__()` executes before `__new__()`.
