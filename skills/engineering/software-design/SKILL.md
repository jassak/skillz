---
name: software-design
description: Software design principles for reducing complexity (after John Ousterhout, "A Philosophy of Software Design"). Use when designing modules, interfaces or APIs, or when judging the design of existing code.
---

# Software Design: Fight Complexity

## When to apply
- Before writing a module: state its interface and the design decision it hides.
- When judging code: check each problem below and name the ones found, with the place.

## Shallow module: the interface is as complex as the body.
- Give it a simple interface over a powerful implementation.
- Merge tiny modules into fewer, deeper ones.

## Leakage: one design decision shows up in several modules.
- Hide the decision behind a single module.
- Decompose by knowledge, not by execution order.

## Special-purpose interface: it fits only today's caller.
- Build today's features behind a somewhat general interface.
- Make the common case simple.
- Keep rarely used features out of the callers' way.

## Pass-through: a layer adds no abstraction of its own.
- Remove pass-through methods and variables.
- Give each layer a different abstraction from its neighbors.

## Pushed-up complexity: callers handle what the module could.
- Prefer a simple interface over a simple implementation.
- Handle it inside the module.
- Drop config parameters the module can decide itself.

## Wrong split: related code apart, or unrelated code together.
- Combine code that shares information or simplifies the interface.
- Separate general-purpose from special-purpose code.
- Split a method only when the pieces stand alone.

## Error handling everywhere: callers must deal with many exceptions.
- Define the semantics so the error can't happen.
- Mask or aggregate exceptions at one place.
- Crash on broken internal invariants and unrecoverable states; handle everything else.

## Noise comments: they repeat the code.
- Comment only when absolutely necessary; keep it very short.
- Interface comments: what, not how.
- Implementation comments: why.
