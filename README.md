# PLP Python Week 6 — Safe Functions (Error Handling)

This repository contains my Week 6 assignment on catching errors with
try / except.

## Files

- **safe_tools.py** — Three functions (`safe_divide`, `safe_number`, `get_field`) that each catch a specific error and return a friendly message instead of crashing.
- **README.md** — This file, describing the assignment and answering the reflection question below.

## Reflection: why can the `if` check not catch `abc` on its own?

An `if` check can only compare values it can already work with. To test
something like `if int(text) < 0`, Python has to run `int(text)` first —
and if `text` is `"abc"`, `int("abc")` raises a `ValueError` before the
`if` ever gets a chance to run. The `if` therefore can't protect itself
from bad input: it is the `try / except ValueError` around `int()` that
catches `"abc"` and turns it into a safe "Not a number" result, after
which any `if` checks only ever see valid numbers. In short, `try/except`
handles input that isn't a number at all, while `if` handles numbers that
are simply unwise (like negatives) — the two catch different things.
