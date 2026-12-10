# Comments

Docstrings document the interface. Comments document the code's reasoning for whoever maintains it.

## Where to comment

Comment the tricky parts. A useful test from the guide: if you would have to explain it at code review, write the comment now.

- Complicated operations get a few lines of block comments before they begin.
- Non-obvious single lines get an inline comment at the end of the line.

## What to say

Explain intent, constraints, and reasons: why this approach, what invariant holds, what would break if changed. Assume the reader knows Python better than you do but lacks your context about the problem. The code already shows what it does, so the comment's job is the why.

## Spacing

Start inline comments at least two spaces after the code. Follow `#` with at least one space before the text.

## Prose quality

Write comments as readable narrative text with correct punctuation, spelling, grammar, and capitalization. Complete sentences usually read best. Short end-of-line comments can be less formal; keep whichever register you choose consistent.

## TODO comments

Use a TODO for code that is temporary, a short-term fix, or good enough but imperfect.

- Format: `TODO` in capitals, a parenthesized link to the context (ideally a bug or issue reference), a colon, then the explanation:
  `# TODO(example.com/issues/12345): Replace the polling loop with a callback.`
- Point the context at a tracked resource; a person's or team's name as the context is discouraged.
- The older `# TODO: link - explanation` style is discouraged in new code.
- For "do this later" items, name a very specific date or an event maintainers will recognize. A tracked issue is the best home for this.

## Pylint suppressions

Suppress warnings with line-level comments that name the specific check, for example `# pylint: disable=invalid-name`. When the reason is not obvious from context, add a short explanation. These comments are exempt from the 80-character limit.