# Functions and methods

In the guide, "function" covers functions, methods, generators, and properties.

## When a docstring is required

A function needs one when any of these hold:

- It is part of a public API.
- It is nontrivial in size.
- Its logic is non-obvious.

Short, obvious private helpers can go without. The guide sets no line-count threshold; judge by whether a reader would need help.

## What it says

Give enough information to write a correct call without reading the body. Describe calling syntax and semantics. Mention implementation details only where they change how the function should be used, such as performance characteristics a caller must plan around.

State side effects plainly, including mutation of arguments, I/O, and changes to shared state.

## Voice

Use descriptive style ("Fetches rows from the table.") or imperative style ("Fetch rows from the table."). Either is acceptable; keep one style across the file.

## Args

- List every parameter by name, in signature order.
- Write `*args` and `**kwargs` exactly as named in the signature, for example `*foo` and `**bar`.
- When a parameter has a type annotation, leave the type out of the description.
- When it lacks one, state the required type in the description.
- Describe meaning, accepted values, defaults and what they imply, and units.

## Returns

- Describe what the value means and any type detail the annotation leaves out.
- Omit the section when the function returns only `None`.
- Omit it when the docstring opens with "Returns" or "Return" and that sentence fully covers the value.
- For a tuple, describe it as one value and explain its parts in prose: "A tuple (first, second), where first is ... and second is ...". Skip NumPy-style per-element entries.
- Names used to describe returned parts need not match variable names in the body.

## Yields

Generators use `Yields:` in place of `Returns:`. Describe the object each `next()` call produces, rather than the generator itself. The same omission rule applies when the opening sentence begins with "Yields" and covers the value.

## Raises

- List exceptions that are part of the interface, formatted like Args: exception name, colon, description of the condition from the caller's point of view.
- Leave out exceptions that arise only when the caller violates the documented API, since documenting them would make misuse look like part of the contract.

## Skeleton

```python
def name(first: int, second: str = "") -> ResultType:
    """Summary line.

    Longer description of behavior and side effects.

    Args:
        first: Meaning of first.
        second: Meaning of second and the effect of its default.

    Returns:
        Meaning of the result.

    Raises:
        SomeError: Condition under which a caller sees it.
    """
```

## Properties

A `@property` docstring reads like an attribute's description: a noun phrase naming what the value is, written as a summary line such as `"""The storage path."""`. Phrasing it as an action ("Returns the storage path.") belongs to ordinary methods.

## Decorated functions

Document the behavior callers see after the decorator is applied. A function wrapped by `@contextlib.contextmanager`, for example, is documented as a context manager.

## Writing decorators

A decorator's own docstring states clearly that it is a decorator. The guide also asks that decorators have unit tests and stay free of external dependencies such as files, sockets, or database connections.

## Overridden methods

- With an explicit `@override` decorator (from `typing` or `typing_extensions`), a docstring is optional.
- When the override materially refines the base contract or adds behavior such as extra side effects, give it a docstring covering at least those differences.
- Without `@override`, the method needs a docstring. `"""See base class."""` is acceptable only when `@override` is present.

## Type annotations

The guide encourages annotating public APIs and running a type checker. Annotating `self` and `cls` is generally unnecessary. Once a function is annotated, its docstring carries meaning and leaves the types to the annotations.