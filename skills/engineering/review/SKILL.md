---
name: review
description: Review a whole branch for correctness, design, tests and naming, and against its spec when there is one; findings are numbered and rated Major or Minor. Use when the user or a coordinator asks to review a branch, a PR or work in progress.
---

# Review: Judge the Whole Branch

## Setup
- Branch: the one given, else the current one; base: the one given, else its merge-base with the default branch.
- Diff: `git diff <base>...<branch>`; stop early if it's empty or invalid.
- Spec: the one given, else one the branch adds or names; without one, skip the spec checks.
- Judge the branch as a whole, not just the last commit.

## Spec
- Asked for but missing or partial.
- Built but not asked for.
- Implemented, but looks wrong.
- Acceptance criterion with no test or check behind it.

## Production code
- Bugs and unhandled edge cases.
- New behavior without a test.
- Design, against `software-design` and `ports-and-adapters` if the project uses them.

## Test code
- Against the test qualities in `tdd`.

## Glossary
- If the project has a `GLOSSARY.md`: domain names in code match it.
- Flag synonyms, undefined new terms and contradictions.

## Severity
- **Major:** spec not met, an acceptance criterion without a test, a bug, or a risk to data.
- **Minor:** everything else.

## Report
- One section per check above; findings numbered across sections.
- Each finding: Major or Minor, file and line, the problem, the expected fix.
- Skip what tooling already enforces.
- End with one line: the count of majors and minors and the worst issue, or "clean".
