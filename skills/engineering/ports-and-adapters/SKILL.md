---
name: ports-and-adapters
description: Ports-and-adapters (hexagonal) architecture that keeps the domain core isolated from frameworks, I/O and infrastructure. Use when structuring a new project or feature, adding an integration (database, API, queue, UI), or judging a codebase's architecture.
---

# Ports and Adapters: Isolate the Core

## The core
- Holds the domain logic and is self-sufficient.
- Depends on nothing outside it: no framework, I/O, database or UI code.
- All dependencies point inward, toward the core.
- Domain values are immutable value objects.
- Names come from the project glossary (see `ubiquitous-language`).

## Ports
- The only way in or out of the core.
- Defined by the core, in its own terms, not the technology's.
- Incoming ports: what the outside can ask the core to do.
- Outgoing ports: what the core needs from the outside (storage, payments, clock, ...).
- One port per outside concern, not one per class.
- Each port is a deep interface, not a thin wrapper (see `software-design`).

## Adapters
- Live at the edges and translate between a technology and a port.
- Incoming adapters (HTTP, CLI, UI, ...) call incoming ports.
- Outgoing adapters (database, API client, ...) implement outgoing ports.
- One place wires adapters to the core at startup.

## Testing
- Test the core through its incoming ports.
- Use fakes for outgoing ports.
- Test each outgoing adapter against the real technology, separately.

## When not to
- Small scripts and mostly-CRUD apps don't need it.
- In an existing codebase, follow its current structure.
- Propose a restructuring to the user instead of doing it.
