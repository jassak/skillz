---
name: spec
description: Write one spec - a roadmap slice or a one-off small feature or fix - with its decisions, acceptance criteria and tasks, approved by the user before anything is built. Use when the user wants to specify a slice or a small idea, or before deliver when no spec exists.
---

# Spec: Pin Down One Capability

## Flow
1. Run `interview` with target "spec", seeded with the slice's open questions from the roadmap.
2. If it holds more than one capability or looks like more than ~5 tasks, propose a split (in the roadmap, if any) and go on with the first part.
3. Draft `SPEC.md` from `templates/spec.md`, keeping its section order; the interview's decisions go last. A one-off is drafted with `Status: SPEC` already.
4. Show it for approval (below).
5. On approval:
   - move the plan file into the spec folder (below);
   - add its new terms to `GLOSSARY.md` (`ubiquitous-language`);
   - slice: set its roadmap row to `SPEC` with a link to `SPEC.md`;
   - commit.

## Approval via plan mode
- Enter plan mode; skip its explore and plan phases: the thinking is done.
- Write the full spec to the plan file, then call `ExitPlanMode`.
- Rejected with remarks: revise the plan file and call `ExitPlanMode` again.
- Approved: the plan file holds the final text, the user's edits included. Move it; never rewrite it:
  `mkdir -p <spec folder> && mv <plan file> <spec folder>/SPEC.md`

## Content
- Decisions as Q&A; *(assumed)* where Claude decided.
- Files by layer: each affected file and what goes in it: types, signatures, behavior, rules.
- Acceptance criteria: observable and checkable; each one gets a test or a check.
- Planning ahead for an unsupervised run: "Files by layer" and "Tasks" may read "Planned at build time".

## Tasks
- Task = one agent, one commit; it lists every file it touches.
- Self-contained: the spec, the task and its listed files suffice; no exploring.
- Every spec item lands in exactly one task.
- Dependencies only where code is really shared.
- Default model is the implementer's; add `Model: opus` for tricky work (migrations, concurrency, delicate refactors).

## Status
- Slice: stored only in its roadmap row; the spec header just links the roadmap.
- One-off: stored only in the `Status:` line of the spec header.
- Tasks: stored only in the task table.

## Conventions
- Folder: `tickets/specs/<stamp>--<milestone>--<slice>/` for a slice, `tickets/specs/<stamp>--<slice>/` for a one-off.
- `<stamp>`: local `YYYYMMDD-HHMM` at creation.
- Re-read `SPEC.md` before relying on it: the user may have edited it.
- Commits that stage only `tickets/` and `GLOSSARY.md`: `git commit --no-verify`, so the project's hooks (tests, checks) don't run. Any other commit runs them.
