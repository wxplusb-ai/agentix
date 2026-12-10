---
name: writing-docstrings
description: Write, revise, or review Python docstrings and comments so they follow the Google Python Style Guide (section 3.8 and related rules).
---

# Google Python Docstrings

Source: Google Python Style Guide, https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings (CC-BY 3.0). The reference files restate its rules in working form.

## Purpose

A docstring is the contract a caller reads. Write it so someone can call the function, use the class, or import the module correctly without opening the code. Comments serve the maintainer: they explain why tricky code is the way it is.

## How to work

1. Read the code first: signature, annotations, return paths, raised exceptions, side effects, decorators, and whether the symbol is public.
2. Decide what needs a docstring and how much, using judgment about audience and complexity. `references/functions.md` covers when one is required.
3. Write to the format in `references/format.md`, then the rules for the specific construct:
   - Functions, methods, generators, properties, decorators, overrides: `references/functions.md`
   - Modules, test modules, classes, exceptions: `references/modules-and-classes.md`
   - Block comments, inline comments, TODOs, prose quality: `references/comments.md`
4. Reread as a caller would. Cut anything the signature and annotations already say, and add anything a caller would otherwise have to discover by reading the body.

## Judgment

Keep each file consistent with itself: one voice (descriptive or imperative), one hanging indent width. When editing existing code, match the file's established choices.

Let annotations carry types; let the docstring carry meaning, units, valid ranges, ownership, mutation, and failure modes.

Write in plain, correct English with complete sentences where they read better than fragments.