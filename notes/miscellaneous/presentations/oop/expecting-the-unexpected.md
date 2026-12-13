# Expecting the Unexpected

## What Are We Going to Talk About?

- What exceptions are and how we can signal an exceptional situation
- Basic python exception concepts and syntax
- Exception categories
- Exception hierarchy and types
- Custom exceptions
- Handling exceptions at the right level of abstraction
- Practice
- Further readings

## What Exceptions are and How We Can Signal an Exceptional Situation

While software can be highly predictable, its runtime context can produce
unexpected inputs and situations. Some of these unexpected behavior are:

- Third-party devices failure
- Network unreliability
- Unusual user input
- Resource exhaustion

How do we handle these unexpected situations? There are two broad approaches:

1. Return a recognizable error-signaling value, like `None` or `1`. This is what
   the linux kernel does. The application can then use other library functions to
   retrieve details of the error..
2. Interrupt the normal, sequential execution of statements and divert to statements
   that handle the exceptions.

Python takes the second approach.

## Basic Python Exception Concepts and Syntax

Exceptions are special error objects. By default, python executes statements in the
order they appear, but an exception breaks this sequential flow. When an exception is
**raised**, and this would interrupt the natural order of execution.

### Exception Handling

The exceptions propagates up thought the class tack. We can react to and deal with
raised exceptions inside any of the methods in call stack.

In python, we handle exception by wrapping any code that might raise one inside a
`try...except` clause.

We can use as many `except` clauses as we need:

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

The first matching `except` clause is executed, so we should handle
specific exceptions first, then handle all remaining exceptions as a more general case
after those.

We can store the exception object inside a variable using `as` keyword, as you see in
the previous example.

### `else` and `finally`

There are two keywords that can be used alongside `try...except` clause: `else` and
`finally`. The `else` block is executed if no exception occurs. The `finally` block
is executed regardless of wether an exception occurred.

For the most part, we often use context managers instead of exception blocks as a
cleaner way to implement a finalization that occurs wether or not an exception occurred
through the process.

> 💡 The idea is to encapsulate responsibility for finalization in the context manager.
> Mixing the code and finalization logic in a `finally` clause can be confusing for
> the folks reading the code, especially when the `finally` clause follows a `return`
> statement.

To repeat: when handling different exceptions, order from the most specific subclasses
to the most generic superclasses.

### Grouping Exceptions

We can catch multiple exception types at once by grouping them in a tuple:

```py
try:
    do_something()
except (ValueError, TypeError) as err:
    print(
        "Only the single exception object that is raised is caught here: "
        f"{type(err).__name__}"
    )
```

### Re-raising the Last Exception

By using bare `raise` statement, with no arguments, inside an `except` block, python interpreter will
re-raise the caught exception.

### Chaining Exceptions

Use the `from` keyword to set the `__cause__` attribute of the new exception to the original
exception. This way, the original traceback and cause won't loss.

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

## Exception Categories

We can partitions exceptions into roughly four categories:

- The first category is what I call *language-related errors*. These are the
  exceptions indicating that something is clearly wrong in our code. **SyntaxError** and
  **NameError** belongs to this category.
- Sometimes an exception indicates that something went wrong in the python runtime.
  **RuntimeError** belongs to this category.
- Some exceptions are *design problems*. We may fail to account for an edge case
  properly. For example, if we want compute the average of an empty list, we run
  into **ZeroDivisionError**. When a *design problem error* occurs, we should handle our
  program logic and design in such way that the exception cannot occur. If it can
  not be prevented, the exception should clearly inform the developer about the invalid
  state.
- The bulk of exceptions arise near the program's interface. Any external actor, such
  as the end user, the operating system, or the network, can cause problems that lead to exceptions
  in our program. This category divides into two sub-groups:
  - External objects in an unusual or anticipated state; like a file that isn't found or
    basically any malformed user input can be included in this group. **OSError** belongs
    to this sub-group.
  - Unexpected behavior of other components of the computer system. A computer system
    has many interconnected components, and any of them can misbehave. For example, an
    IoT device may behave differently in harsh conditions if one of its sensors stops
    working correctly.

`error` and `exception` are used almost interchangeably, but error are sometimes
considered more dire.

## Exception Hierarchy and Types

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

We don't want these three exceptions caught in a normal `except Exception` clause, this is
why they derive directly from `BaseException`.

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

## Custom Exceptions

Sometimes we want to raise our own exception if none of the built-in
exceptions are suitable. **When we introduce a new exception, it must be because there
will be distinct processing in a handler**.

For cases that you should use built-in exception types, use the built-in ones, there is
no need to define an exception that handle exactly like `ValueError`, just use `ValueError`.

The name of the custom exception should communicate what went wrong. We can provide
arbitrary arguments in the initializer to include additional information.

All we need to do is to inherit from `Exception` or one of its subclasses. We can, of
course, extend `BaseException` directly, but this means we're inventing new ways of
stopping a running program. Some examples of custom exceptions:

- `WithdrawalError`: For example, it could be raised when the user doesn't have
  enough credit.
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

> 🔢 We should use `decimal` library when working with fixed number of decimal places
> and exquisitely complex rounding rules that assume exact decimal arithmetic, instead
> of default `int` or `float`.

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
- The handling should be distinct from other exceptions. If the handling is the same
  as an existing exception, reusing the existing exception is the best.

## Handling Exceptions at the Right Level of Abstraction

A common pattern I've noticed in codebases is raising http exceptions in the wrong layers
of the application (e.g. in the method of a model). I want to highlight why this approach
isn't ideal and offer a better solution for developers.

The problem is that our non-HTTP layers should not be concerned with http exceptions. In
such a case, you are creating a coupling between non-HTTP-related logic and HTTP concerns.
Imagine making a telegram bot alongside your web service. You would have to catch the
HTTP-related exception in your Telegram view and either re-raise a new exception or
handle it inappropriately.

```py
from fastapi import HTTPException
from sqlalchemy import select
from sqlalchemy.orm import Session

class UserDataAccessLayer:
    def __init__(self, session: Session) -> None:
        self.session = session

    def get_by_id(self, user_id: int) -> User:
        user = self.session.scalar(
            select(User).where(User.id == user_id)
        )

        if user is None:
            raise HTTPException(
                status_code=404,
                detail="User not found",
            )

        return user
```

## Practice

Raising custom exception s for `SimpleNodeRebooter`.

## Further Reading

- [Exception Handling Best Practices](https://realpython.com/ref/best-practices/exception-handling/)
- [LBYL vs EAFP](https://realpython.com/python-lbyl-vs-eafp/)
