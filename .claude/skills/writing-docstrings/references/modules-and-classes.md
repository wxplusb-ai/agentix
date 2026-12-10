# Modules and classes

## License boilerplate

Every file starts with license boilerplate matching the project's license (Apache 2.0, BSD, LGPL, GPL, or whatever the project uses). The module docstring follows it.

## Module docstrings

A module docstring describes the module's contents and how to use it. Typical shape:

- One-line summary ending in a period.
- Blank line.
- Overall description of the module or program.
- Optionally, a brief description of exported classes and functions.
- Optionally, a `Typical usage example:` section with a short code sample indented beneath it.

Skeleton:

```python
"""Summary of the module or program.

Overall description of what the module provides and how it fits into
the larger system.

Typical usage example:

  instance = ExportedClass()
  result = instance.exported_method()
"""
```

## Test modules

Module docstrings for test files are optional. The same goes for `unittest.TestCase` subclasses and their `test_` methods. Add one when it carries real information, such as how to run the test, an unusual setup, or a dependency on the environment. A docstring that only restates the test's name adds nothing; leave those out.

## Class docstrings

- Place the docstring directly below the `class` line.
- Open with a one-line summary of what an instance represents. The reader already knows it is a class, so spend the line on what it models.
- Follow with any longer description: responsibilities, lifecycle, thread safety, usage notes.
- Document public attributes in an `Attributes:` section formatted like Args. Properties are documented on the property itself, so they stay out of this section.
- Document constructor parameters in the `__init__` method's own docstring, with an `Args:` section. Its summary describes initialization, for example "Initializes the instance based on the given configuration."

Skeleton:

```python
class Name:
    """What an instance of this class represents.

    Longer description.

    Attributes:
        first_attribute: Meaning of the attribute.
        second_attribute: Meaning of the attribute.
    """

    def __init__(self, first: int):
        """Initializes the instance from the given input.

        Args:
            first: Meaning of first.
        """
```

## Exception classes

An exception's docstring describes what the exception represents, the condition itself, phrased as a statement of fact ("No more items are available."). The circumstances that raise it belong in the `Raises:` sections of the functions that raise it.

## Decorated classes

Document the class as it behaves after decoration, since that is what users interact with.