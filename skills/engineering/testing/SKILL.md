---
name: testing
description: Rules for writing tests that are worth keeping - what to test, at which layer, and what not to test. Use when writing or reviewing tests.
---

# Testing: Tests Worth Keeping

## Rules
- Follow the project's existing test conventions where they differ from this skill.

## Qualities
- Isolated: no shared state, any order.
- Fast enough to run on every change. Aim for seconds.
- Only our own code tested.

## What to test
- A few tests per behaviour (typically 1-3: the main path, one edge, one error), not a hard number.
- Test each rule once, at the lowest layer that owns it.
- Parametrize only over cases that exercise different branches.

## I/O
- Real I/O (disk, database, HTTP) only in adapter contract tests and a few named wiring tests.
- Everything else runs on in-memory fakes.

## Not tested
- Wording (labels, captions, help, messages): assert the kind of outcome, not the text.
- Language or dataclass mechanics (frozen, holds its fields, hashable).
