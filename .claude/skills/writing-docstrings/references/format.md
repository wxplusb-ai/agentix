# Docstring format

Rules shared by every docstring: module, class, function, method, generator, property.

## Quotes

Use triple double quotes, `"""`, per PEP 257. This holds even in files that otherwise prefer single quotes.

## Summary line

- One physical line, at most 80 characters including indentation and quotes.
- Ends with a period, question mark, or exclamation point.
- Stands on its own as a complete statement of what the thing is or does.

A docstring may be only this line when the name and signature make everything else clear.

## Body

- Leave one blank line after the summary.
- Continue at the same indentation as the opening quotes.
- Close with `"""` on its own line for multi-line docstrings.

## Sections

Special sections carry structured information: `Args:`, `Returns:`, `Yields:`, `Raises:`, `Attributes:`.

- The heading is the section name followed by a colon, on its own line.
- Entries sit under the heading with a hanging indent of 2 or 4 spaces. Pick one width and use it throughout the file.
- Each entry is a name, a colon, then a space or newline, then the description.
- A description that runs long continues on lines indented 2 or 4 spaces beyond the entry name.

Skeleton:

```python
    """Summary line.

    Longer description.

    Section:
        name: Description that fits on one line.
        other_name: Description that runs past one line continues with
            an extra hanging indent.
        third_name:
            Description may also start on the next line.
    """
```

## Line length

The 80-character limit applies to docstrings and comments. Allowed overruns: URLs, pathnames, and long flags inside comments, and pylint disable comments. A long URL can sit on its own line.

## Tooling

Modules must stay importable so `pydoc` and unit tests can read their docstrings. Keep executable code in a `main()` function guarded by `if __name__ == '__main__':`.

Run pylint. Its docstring checks catch missing docstrings on public symbols.