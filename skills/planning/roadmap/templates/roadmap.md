# Roadmap: <milestone>

Mode: <supervised | unsupervised>

## Goal
<!-- One paragraph: what the milestone gives the user, and why. -->

## Done when
<!-- Observable outcomes that close the milestone, one bullet each. -->

## Slices
<!-- Status: IDEA → SPEC → BUILDING → DONE, or SKIPPED (counts as DONE) or DROPPED.
Waiting for the user: append "· needs you: <what> ([label](link))".
This table is the only place a slice's status is stored. -->

| # | Slice | Depends on | Status | Spec |
|---|---|---|---|---|
| 1 | **<name>**: <one capability, sized for one spec> | – | IDEA | – |

## Out of scope
<!-- What this milestone deliberately leaves out. -->

## Open questions
<!-- Per slice: what its interview must settle. -->

## Autonomy
<!-- Used only by an unsupervised run; delete it when planning supervised; kept if the mode switches to supervised later.
One bullet per rule with the chosen answer. Options, default first:
- Glossary names: choose new names | existing terms only; a needed new term blocks the slice.
- Dependencies: small ones only | any | none; a needed one blocks the slice. Small: a widely used package with at most ~5 dependencies of its own, no native build step, not a framework; dev-only tools (test, lint, type helpers) also count as small.
- Data: scratch copies only, never touch real data | fixtures only, no copies of real data | may read real data, never write it.
- Blocked slice: skip to the next slice that doesn't depend on it | stop the run. -->
- Glossary names: <answer>
- Dependencies: <answer>
- Data: <answer>
- Blocked slice: <answer>

## Decisions log
<!-- YYYY-MM-DD: the decision, and why. -->
