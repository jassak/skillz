---
name: roadmap
description: Turn an idea into a milestone roadmap of small slices, each sized for one spec, and keep it up to date. Use when an idea is too big for one spec, the user asks for a roadmap or milestone, or wants several slices planned for an unattended run.
---

# Roadmap: Plan a Milestone

## Flow
1. If the idea is still vague, `discuss` first; the user leads.
2. Run `interview` with target "roadmap": goal, done-when, slices, order, out of scope.
3. Show the roadmap for approval (below), drafted from `templates/roadmap.md`.
4. On approval, move the plan file to `tickets/roadmaps/<stamp>-<milestone>.md` (below) and commit it.
5. Build the next slice with `spec` and then `deliver`.

## Slices
- One capability each, sized for one spec (roughly 5 tasks or fewer).
- Thinnest useful slice first; extras become later slices.
- Dependencies only where a slice really needs another's result.
- Open questions per slice seed its spec interview.

## Planning for an unattended run
- Use when the user wants `deliver` to build several slices without them.
- Run `interview` with target "several slices": every slice's decisions, behavior and acceptance criteria, up front.
- Ask for the `## Autonomy` section too: what Claude may decide, what stops the run, what happens on a blocked slice.
- In the same approval, show the roadmap and one spec per slice from the `spec` template, with "Files by layer" and "Tasks" reading "Planned at build time".
- Draft every slice as `SPEC` with its link already, so nothing needs editing after approval.
- On approval, split the plan file into the roadmap and the specs (below), and commit.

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
