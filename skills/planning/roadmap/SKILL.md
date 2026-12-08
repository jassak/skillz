---
name: roadmap
description: Turn an idea into a milestone roadmap of small slices, each sized for one spec, and keep it up to date. Use when an idea is too big for one spec, the user asks for a roadmap or milestone, or wants several slices planned for an unsupervised run.
---

# Roadmap: Plan a Milestone

## Flow
1. If the idea is still vague, `discuss` first; the user leads.
2. Run `interview` with target "roadmap": goal, done-when, slices, order, out of scope.
3. Once goal, slices and order are settled, ask the mode (below), before any slice-level questions.
4. Supervised: show the roadmap for approval (below), drafted from `templates/roadmap.md`, with `Mode: supervised`.
   - On approval, move the plan file to `tickets/roadmaps/<stamp>-<milestone>.md` (below) and commit it.
   - Build the next slice with `spec` and then `deliver`.
5. Unsupervised: continue with "Planning an unsupervised run" (below).

## Slices
- One capability each, sized for one spec (roughly 5 tasks or fewer).
- Thinnest useful slice first; extras become later slices.
- Dependencies only where a slice really needs another's result.
- Open questions per slice seed its spec interview.

## Mode question
- One `AskUserQuestion`, options Supervised / Unsupervised; the recommended one first, labelled "(Recommended)".
- Recommend supervised when early slices fix things later slices build on and are costly to change: stored data or formats, interfaces between slices, user-visible names, architecture choices.
- Recommend unsupervised when slices are mostly independent.
- The number of slices doesn't matter.
- The recommended option's description says why.
- Write the answer as the roadmap's `Mode:` line.

## Planning an unsupervised run
- Run `interview` with target "several slices": every slice's decisions, behavior and acceptance criteria, up front.
- Ask the four Autonomy rules (below) in one `AskUserQuestion` call, one tab each: the default first, labelled "(Default)", the other options as listed. Record an "Other" answer verbatim.
- In the same approval, show the roadmap (`Mode: unsupervised`, `## Autonomy` filled in) and one spec per slice from the `spec` template, with "Files by layer" and "Tasks" reading "Planned at build time".
- Draft every slice as `SPEC` with its link already, so nothing needs editing after approval.
- On approval, split the plan file into the roadmap and the specs (below), and commit.
- Then run the pre-flight (below), and offer to start `/deliver` now; the user's yes is the go.

## Autonomy rules
Fixed; the same four every time, default first:
1. **Glossary names:** choose new names *(default)* | existing terms only; a needed new term blocks the slice.
2. **Dependencies:** small ones only *(default)* | any | none; a needed one blocks the slice. Small: a widely used package with at most ~5 dependencies of its own, no native build step, not a framework; dev-only tools (test, lint, type helpers) also count as small.
3. **Data:** scratch copies only, never touch real data *(default)* | fixtures only, no copies of real data | may read real data, never write it.
4. **Blocked slice:** skip to the next slice that doesn't depend on it *(default)* | stop the run.

## Pre-flight (unsupervised)
- `.claude/settings.json` has `"worktree": {"baseRef": "head"}`; if missing, offer to add it, and commit it.
- Then the working tree is clean.
- Warn that permission prompts stall the run unless the session is in auto mode or the needed commands are allowed.

## Approval via plan mode
- Enter plan mode; skip its explore and plan phases: the thinking is done.
- Write the full document(s) to the plan file, then call `ExitPlanMode`.
- Rejected with remarks: revise the plan file and call `ExitPlanMode` again.
- Approved: the plan file holds the final text, the user's edits included. Move it; never rewrite it:
  - one document: `mkdir -p tickets/roadmaps && mv <plan file> tickets/roadmaps/<stamp>-<milestone>.md`
  - several documents: start each one in the plan file with a line `<!-- file: <path from the repo root> -->`, then split:
    ```sh
    P=<plan file>
    grep '^<!-- file: ' "$P" | awk '{print $3}' | xargs -n1 dirname | xargs mkdir -p
    awk '/^<!-- file: .* -->$/ { f = $3; next } f { print > f }' "$P" && rm "$P"
    ```

## Upkeep
- Re-read the file before relying on it: the user may have edited it.
- Next slice: the first `IDEA` or `SPEC` whose dependencies are `DONE` or `SKIPPED`.
- Log, dated, every decision that affects later slices.
- Status lives only in the Slices table; a waiting slice gets `· needs you: <what> ([label](link))`.

## Conventions
- `<stamp>`: local `YYYYMMDD-HHMM` at creation, so files sort in order.
- `<milestone>`: short kebab-case name.
- Domain terms go to the glossary (`ubiquitous-language`), not the roadmap.
- Commits that stage only `tickets/` and `GLOSSARY.md`: `git commit --no-verify`, so the project's hooks (tests, checks) don't run. Any other commit runs them.
