# Abstract Base Classes

We often need to make a distinction between concrete classes that have a complete set of
attributes and methods, and an abstract class that is missing some details. This
parallels the philosophical idea of abstraction as a way to summarize complexities.

In python we have two approaches to defining similar things:

- **Duck typing**: "When I see a bird that walks like a duck and swims like a duck and
  quacks like a duck, I call that bird a duck". This sentence explains the idea behind
  duck typing. When two class definitions have the same attributes and methods, then
  instances of the two classes have the same protocol and can be used interchangeably.
- **Inheritance**: When two class definitions have common aspects, a subclass can share
  common features of a super class and the implementation details may vary between
  subclasses. In this approach, the superclass is usually an **abstract class**, this
  means they're not directly useable by themselves and should be used through
  inheritance to create concrete classes.

## Creating Abstract Base Classes

`abc.ABC` as a parent class provides some special metaclass features that help make sure
that concrete classes have replaced the abstraction.

A media player is a good example here. I don't want to know the details of the media
type I want to play it. It can be mp3, ogg, mp4, I don't care! At least at the level
that I'm only dealing with a media getting played. So, we'd prefer to define the media
player as an **abstraction**.

```py
import abc
import pathlib


class MediaPlayer(abc.ABC):
    @abc.abstractmethod
    def play(self, media_path: pathlib.Path) -> None:
        """Play the media."""

    @property
    @abc.abstractmethod
    def ext(self) -> str:
        """Media format."""
```

The `abc.ABC` class introduces a metaclass, a class used to build concrete class
definitions. The `abc.ABC` class includes an extension to the type metaclass to prevent
us from creating instances of classes that are not fully defined.

There are only a decorator that you should use to describe placeholders in the
abstraction: **abc.abstractmethod**. You can combine it with `property`, `classmethod`,
and `staticmethod`.

> 🎀 Decorators are used widely to make modifications to the general nature of the
> methods or functions.

```py
>> MediaPlayer.__abstractmethods__
frozenset({"ext", "play"})
>>> MediaPlayer.play.__isabstractmethod__
True
```

When python builds the class from the various methods and attributes, the list of
abstractions is also collected to create a class-level set of methods that must be
implemented and stored in `__abstractmethods__`. All the child classes will inherit this
set. When methods are defined inside the subclass, names are removed from the set as
python builds the class from the definitions. **We can only create instances of a class
where the set of abstract methods in the class is empty**.

So, what happens when you don't supply concrete implementations for the abstract class:

```py
class Mp3Player(MediaPlayer):
    """Media player for mp3 files."""
```

<!-- markdownlint-disable MD013 -->

```py
>>> Mp3Player()
Traceback (most recent call last):
  File "<python-input-0>", line 1, in <module>
    Mp3Player()
    ~~~~~~~~~^^
TypeError: Can't instantiate abstract class Mp3Player without an implementation for abstract methods 'ext', 'play'
```

<!-- markdownlint-enable MD013 -->

This is because the subclass of MediaPlayer is still abstract. So let's fill the details
and create a concrete implementation of `Mp3Player`:

```py
import pygame


class Mp3Player(MediaPlayer):
    """Media player for mp3 files."""

    ext: str = ".mp3"

    def play(self, media_path: pathlib.Path) -> None:
        """Play the mp3 file."""
        pygame.mixer.init()
        pygame.mixer.music.load(media_path)
        pygame.mixer.music.play()
```

> ⚠️ In the above code, anyone can modify `ext` by `m.ext = "anything"`. This is a
> subtle issue with using class-level attributes (in some cases). Python doesn't have an
> easy, obvious way to create read-only attributes. We should document that `ext` is
> read-only and trust the users on it. I also have another way to make `ext` safe in
> this specific example.

```py
import abc
import pathlib


class MediaPlayer(abc.ABC):
    @abc.abstractmethod
    def play(self, media_path: pathlib.Path) -> None:
        """Play the media."""
        if media_path.suffix != self.ext:
            raise ValueError(
                f"Expected a media with `{self.ext}` format, "
                f"got: `{media_path.suffix}`"
            )

    @property
    @abc.abstractmethod
    def ext(self) -> str:
        """Media format."""
```

One important use case for ABCs is the `collections` module.

### `collections` module

This module defines the built-in generic collections using a sophisticated set of base
classes and mixins. A really comprehensive use of the abstract base classes in the
python standard library lives in the `collections` module.

`collection` module introduces abstract classes using a hierarchial model. We would
observe the `collection` abstract classes hierarchial model.

```py
>>> from collections.abc import Container
>>> Container.__abstractmethods__
frozenset({'__contains__'})
>>> help(Container.__contains__)
Help on function __contains__ in module collections.abc:
__contains__(self, x)
```

The `__contains__()` special method implements the python `in` operator.

```py
class OddIntegers:
    def __contains__(self, number: int) -> bool:
        return number % 2 != 0
```

There are some interesting things happening here:

```py
>>> from collections.abc import Container
>>> odd = OddIntegers()
>>> isinstance(odd, Container)
True
>>> issubclass(OddIntegers, Container)
True
```

**This is why duck typing is way more awesome than classical polymorphism.** We can
create `is-a` relationship without the overhead of writing the code to set up
inheritance.

The real value here is the ability to create new kinds of collections that are
completely compatible with python's built-in generic collections. For example, we could
create a dictionary that uses a binary tree structure to retain keys instead of hashed
lookups. We'd start with the **Mapping** abstract base class, but change the algorithms
that support methods like `__getitem__()`, `__setitem__()`, and `__delitem__()`.

We can use the definitions to build our own unique data structures in ways that overlap
with built-in structures. We can also use the definitions when we want to write a type
hint for a specific feature of a data structure, without being overly specific about
alternative implementations that might also be acceptable.

![Dict Collection Hierarchy](./images/dict-collections-hierarchy.png)

This is the full hierarchy:

![Collections Hierarchy](./images/collections-hierarchy.png)

Let's implement some real shit to grasp the topic:

```py
from typing import
```

#### General Approach to Using Abstract Classes

1. Find a class that does most of what you want.
2. Identify the methods in the `collections.abc` definitions that are marked as
   *abstract*.
3. Subclass the abstract class, filling in the missing methods.
4. Write unit tests for new classes and type check it with a type checker.

### `isinstance()` and `issubclass()`

Python's duck typing works (in part) via the `isinstance()` and `issubclass()`. They
rely on two internal methods that classes can provide:

- `__instancecheck__()`
- `__subclasscheck__()`

An `ABC` class can provide a `__subclasshook__()` method, which is used by the
`__subclasscheck__()` method to assert that a give class is a proper subclass of the
abstract base class.

TODO: Explain more on the topic.

### `abc.ABCMeta`

`abc.ABCMeta` extends the `type` class to check for methods decorated with
`@abstractmethod`. When we extend `abc.ABC`, we're creating a new class that is using
`abc.ABCMeta` metaclass.

```py

```

## Benefits of Using Abstract Classes

- A powerful way to reused code (when we choose the abstraction well).
- A person can form a mental model of the classes without knowing all the details.
- Can be heavily type checked by a type checker.
- Gives us runtime assurance that the concrete subclass really does implement all the
  required methods.

## Duck Typing and Protocol

One of the advantages of duck typing is the ability to avoid complex imports and still
create useful classes that can act polymorphically with peer classes. This advantage is
often outweighed by the ability of the `abc.ABC` class definition to support type
checking via `mypy`, and also do a runtime check for completeness of a subclass
definition.

### Protocol

When two classes have the same batch of methods, they both adhere to a common protocol.
This can be formalized by a type hint. Consider objects that can be hashed. Immutable
classes implement the `__hash()__` method. Mutable objects can not be a key of a
dictionary. This one method is the **Hashable** protocol. You can't use `list[int]` as a
dictionary key because it doesn't implement the **Hashable** protocol.

TODO: write more about protocol.

## Define Abstractions or Leverage Duck Typing?

When we leverage duck typing, we can formalize the related types by creating a type hint
using a protocol definition to enumerate the common methods, or a `Union` to enumerate
the common types. Duck typing offers the most flexibility. On the other hand, it's not
the most compatible approach for type checker.

Abstract classes are more compatible with type checkers. on the other hand, an abstract
base class can be wordy and potentially confusing.

So how I should decide? There are a lot places that these two can be used
interchangeably. I prefer to use abstract classes when:

- A real abstraction is happening =). It's hard to explain =).
- I want runtime insurance.

I prefer to use protocol when:

- I want to leverage python duck typing.
- No real abstraction is happening. I just want to use different object that have shared
  methods interchangeably.
- I don't need runtime insurance and I already use a type checker.
