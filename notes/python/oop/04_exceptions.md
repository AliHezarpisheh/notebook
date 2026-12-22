# Exceptions

While the software can be highlight predictable, the runtime context can provide
unexpected inputs and situations. Some of these unexpected behavior can be:

- Third-party devices failure.
- Network unreliability.
- Unusual user input.
- Resource exhaustion.

How are we going to handle these unexpected situations? There are two broad approaches:

1. Return a recognizable error-signaling value. A value like `None` or `1`. This is what
   the linux kernel does. Other library functions can then be used by an application to
   retrieve details of the erroneous condition.
2. Interrupt the normal, sequential execution of statements and divert to statements
   that handle the exceptions.

Python does the second approach.

## Introduction

`exceptions` are special error objects. Because of Python being an interpreter language,
its normal behavior is to execute statements in the order they are found. An `exception`
can break this sequential flow of execution. Exceptions are **raised**, and this would
interrupt the natural order of execution.

## Exception Categories

We can partitions these exceptions into roughly four categories:

- The first category is what I want to call *language-related errors*. These are the
  exceptions indicating something clearly wrong in our code. **SyntaxError** and
  **NameError** are from this category.
- Sometimes the exception is indicating something wrong happened in the Python runtime.
  **RuntimeError** is from this category.
- Some exceptions are *design problems*. We may fail to account for an edge case
  properly. For example if we want to compute an average of an empty list, we would run
  into **ZeroDivisionError**. When a *design problem error* occurs, we should handle our
  program logic and design in such way that the exception would not occur or if it can
  not be prevented, it should form the developer clearly about the current state of the
  program resulting into in invalid state.
- The bulk of exceptions arise near the program's interface. Any external player, such
  as end-user, operating, and network can cause problems that will lead to exceptions in
  our program. This category divides into two sub-groups:
  - External objects in an unusual or anticipated state; like a file that isn't found or
    basically any malformed user input can be included in this group. **OSError** goes
    into this sub-group.
  - There are exceptions which occur because of unexpected behavior of the other
    components of the computer system. A computer system has a lot of interconnected
    components andy any of those components can behave badly. For example an IoT device
    can behave differently in a rough situation, because one of its sensors can not
    operate correctly.

`error` and `exception` are used almost interchangeably, but error are sometimes
considered more dire.

> ✒️ All the Python's built-in exceptions end with `Error`. It's a good practice to
> follow this convention when writing custom exceptions.

## Python Syntax for Raising Exceptions

You can raise any object of the `BaseException` or its subclasses. You can even directly
raise the classes.

```py
raise Exception("Something went wrong")
raise ValueError("Invalid value provided")
raise CustomException("Some custom error message")
raise Exception
```

OOP in Python book has an example in the relevant section that I want to include here:

```py
class EventOnlyList(list[int]):
    def append(self, value: int) -> None:
        if not isinstance(value, int):
            raise TypeError(f"Only integers can be added, got: `{type(value)}`")
        if value % 2 != 0:
            raise ValueError(f"Only even integers can be added, got: `{value}`")
        super().append(value)
```

> ⚠️ This class is only for demonstration. To be really complete, you should override
> methods like `extend`, `insert`, `__setitem__`, and even `__init__`.

Raising an exception stops all execution right up through the function call stack until
it's handled or forces the interpreter to exit.

```py
from typing import NoReturn


def never_returns() -> NoReturn:
    print("Raising an exception...")
    raise Exception()
    print("This would never get printed")
```

> 🏷️ Use `typing.NoReturn` to tell that a function will never return an will always
> raise an exception.

```txt
The flow is: `raise Exception()` -> the function/method raising the exception ->
the outer function/method -> if not handled ... -> the outermost function/method ->
if not handled ... -> main interpreter -> print traceback, error type, and error message
```

## Exception Parts

traceback. -> It shows the call stack.

## Exceptions Hierarchy and Types

All exceptions must extend `BaseException` or one of its subclasses.

There are only three built-in exception classes that derive directly from the
`BaseException`:

- `SystemExit`: It calls whenever the program exists naturally (calling `sys.exit()` or
  os sending a signal to the application to terminate). Most of the time we should
  re-raise this exception because catching it can stop the program from exiting.
- `KeyboardInterrupt`: Thrown when user explicitly interrupts the program with an
  os-dependant key combination (usually with `Ctrl + c` or `kill -2 <pid>`).
- `GeneratorExit`: Raised when a generator or asynchronous generator is explicitly
  closed. It notifies the generator that it should stop the execution and perform
  cleanup. `generator.close()` injects `GeneratorExit` at the generator's suspension
  point.

We don't want these three exceptions caught in a normal `except Exception` clause, this
is why they derive directly from `BaseException`.

```mermaid
classDiagram
    BaseException <|-- Exception
    BaseException <|-- KeyboardInterrupt
    BaseException <|-- SystemExit
    BaseException <|-- GeneratorExit

    Exception <|-- ArithmeticError
    Exception <|-- LookupError
    Exception <|-- OSError
    Exception <|-- ValueError
    Exception <|-- TypeError
    Exception <|-- RuntimeError
    Exception <|-- AssertionError
    Exception <|-- ImportError
    Exception <|-- NameError
    Exception <|-- SyntaxError

    ArithmeticError <|-- ZeroDivisionError
    ArithmeticError <|-- OverflowError
    ArithmeticError <|-- FloatingPointError

    LookupError <|-- IndexError
    LookupError <|-- KeyError

    OSError <|-- FileNotFoundError
    OSError <|-- PermissionError
```

## Exception Handling

The exceptions propagates up thought the class tack. We can react to and deal with
raised exceptions inside any of the methods in call stack.

In python, we handle exception by wrapping any code that might throw one inside
`try...except` clause.

We can use as many as `except` clauses we need:

```py
try:
    linux_interaction()
    with open("file.log") as file:
        read_data = file.read()
except FileNotFoundError as fnf_error:
    print(fnf_error)
except RuntimeError as error:
    print(error)
    print("Linux linux_interaction() function wasn't executed.")
```

The first `except` that matches the criteria will be executed, so we should handle
specific exceptions first, then handle all remaining exceptions as a more general case
after those.

We can store the exception object inside a variable using `as` keyword, as you see in
the previous example.

### `else` and `finally`

There are two keywords that can be used beside `try except` clause: `else` and
`finally`. `else` executes the code block if no exception occurs. `finally` will execute
the code block regardless of an exception has occurred or not.

For the most part, we often use context managers instead of exception blocks as a
cleaner way to implement a finalization that occurs wether or not an exception occurred
through the process.

> 💡 The idea is to encapsulate responsibility for finalization in the context manager.
> Following the code and finalization logic into `finally` clause can be confusing for
> the folks reading the code, especially the `finally` clause after the `return`
> statement.

I repeat, move from the most specific subclasses to most generic superclasses while
handling different exceptions.

### Grouping Exceptions

We can catch multiple exceptions at once:

```py
try:
    do_something()
except (ValueError, TypeError) as err:
    print(
        "Only the single exception object that is raised is caught here: "
        f"{type(err).__name__}"
    )
```

> ➕ `end` parameter in `print` specify what it goes after the printed text in stdout.

### Re-raising the Last Exception

By using bare `raise` keyword with no arguments inside an `except` code block, python
interpreter will re-raise the caught exception.

### Chaining Exceptions

Use `from` keyword to fill the `__cause__` attribute of the exception with its previous
exception. This won't let the original cause and traceback of the exception be missed.

```py
try:
    do_something()
except Exception as err:
    raise DoSomethingError("Something failed") from err
```

### `except` is not `except Exception`

Bare `except` clause is the equivalent of `except BaseException`. Bare except would try
to handle system-level exceptions that are often impossible to recover from. This can
make the application impossible to crash when it's misbehaving.

## Custom Exceptions

Sometimes we want to raise our own exception if none of the built-in exceptions are
suitable. **When we introduce a new exception, it must be because there will be distinct
processing in a handler**.

For cases that you should use built-in exception types, use the built-in ones, there is
no need to define an exception that handle exactly like `ValueError`, just use
`ValueError`.

The name of the custom exception should communicate what went wrong. We can provide
arbitrary arguments in the initializer to include additional information.

All we need to do is to inherit from `Exception` or one of its subclasses. We can, of
course, extend `BaseException` directly, but this means we're inventing new ways of
stopping a running program. Some examples of custom exceptions:

- `WithdrawalError`: For example, it could be raised when the user doesn't have enough
  credit.
- `FirmwareUpdateError`: When the firmware update interrupts with an error.
- `UserDoesNotExistError`: When a specified user does not exist within the system.

You can extend the custom exception classes. The `Exception.__init__` accepts any
arguments and store them in args.

```py
from decimal import Decimal


class WithdrawalError(ValueError):
    def __init__(self, balance: Decimal, amount: Decimal) -> None:
        super().__init__(f"account doesn't have ${amount}")
        self.amount = amount
        self.balance = balance

    @property
    def overage(self) -> Decimal:
        return self.amount - self.balance
```

> 🔢 We should use `decimal` library when working with fixed number of decimal places and
> exquisitely complex rounding rules that assume exact decimal arithmetic, instead of
> default `int` or `float`.

This exception can be handled like (we assume `payment_service.checkout` will raise
`WithdrawalError` if the amount is bigger than balance):

```py
try:
    payment_service.checkout(amount=basket.total_amount, user_balance=user.total_balance)
except WithdrawalError as err:
    logger.error(
      "Withdrawal failed. basket_total_amount=%d, user_total_balance:%d",
      basket.total_amount,
      user.total_balance,
    )
    raise HTTPException(f"Your withdrawal is more than your balance by ${err.overage}")
```

There are multiple reasons to define our own exceptions. It is often useful to add some
information, log it in some way, or emphasize on a specific and custom failure state of
the system, but the utility of custom exceptions truly comes to light when creating a
framework, library, or API that is intended for access by other programmers.

The custom exceptions raised by yourself should make sense for the developers that are
users of your code:

- The exception should clearly describe what went on.
- The client programmer should easily see how to fix the error.
- The handling should be distinct from other exceptions. If the handling is the same as
  an existing exception, reusing the existing exception is the best.

## Flow Control

Don't just use `exceptions` and `try..except` for handling exceptional situations, but
use them for flow control, decision making, branching, and message passing.

Exceptions are not bad things to occur that we should try to avoid. Rather, it is just a
powerful way to communicate information between two sections of code that may not be
directly calling each other.

## Best Practices

- Never use bare `except` clause. I'll explain why in the following sections.
- Narrow the exception types in front of `except` clause as much as possible. By
  catching specific exception, we're reflecting a known object state.
- Use context managers instead of `finally`.
- Avoid nested `try except` clauses.
- Don't raise custom exceptions for cases that you should raise a built-in exception.
- Choose wisely between **lbyl** and **eafp** approaches. Consider readability, clarity,
  and performance. Python developers tend to follow **eafp** for a few reasons, but the
  main one is that it shouldn't be necessary to burn CPU cycles looking for an unusual
  situation that is not going to arise in the normal path. Also, the **eafp** approach
  is usually more readable and maintainable.

Further reading:

- [LBYL vs EAFP](notes/software-engineering/principles/lbyl-vs-eafp.md)
