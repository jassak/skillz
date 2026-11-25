---
name: tdd
description: Test-driven development using the red-green-refactor cycle (after Kent Beck, "TDD by Example"). Use when adding new behavior or fixing a bug.
---

# TDD: Red → Green → Refactor

## Rules
- Write production code only to make a failing test pass.
- Follow the project's existing test conventions where they differ from this skill.

## Before the first cycle
- Find how tests run here: command, framework, where tests live.
- Run the whole suite once as a baseline.
- Note failures that were already there; leave them alone and report them to the user.

## Cycle
1. **Red**
   - Add one small test for the next behavior.
   - Run it and confirm it fails for the expected reason.
2. **Green**
   - Make the smallest change that passes.
   - Run the whole suite; no new failures compared to the baseline.
   - Never weaken, skip or delete a test to get green.
3. **Refactor**
   - Only refactor on green; keep the tests green.
   - Remove duplication, in production code and in tests.
   - Add no new behavior.

## Narrate
- Each step gets a short message to the user as it happens.
- Red: which test, the behavior it pins, and why it fails.
- Green: what changed to pass it, and the suite result.
- Refactor: what was cleaned up and why, or that nothing was needed.

## Test qualities
- Isolated: no shared state, any order.
- Fast enough to run every cycle.
- External resources replaced by fakes, unless the project tests against real ones.
- Error paths tested too.
- Only our own code tested.

## Design feedback
- Long setup: the unit does too much.
- Slow tests: logic not separable.
- Fragile tests: hidden coupling.

## Bugs
- Reproduce with a failing test before fixing.
