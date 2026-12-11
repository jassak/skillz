---
name: deliver
description: Build approved specs end to end - tasks implemented by parallel agents, reviewed, fixed, then shown at a final checkpoint and merged on approval. Handles one spec, several, or a whole roadmap, supervised or unsupervised. Use when the user wants a spec, slice, roadmap or milestone built.
---

# Deliver: Build Approved Specs

## Scope and mode
- Scope: one spec, a list of specs, or a roadmap (all slices not `DONE`, `SKIPPED` or `DROPPED`, in order).
- Mode: what the user said when invoking, else the roadmap's `Mode:` line. One-off specs are always supervised.
- Roadmap with no `Mode:` line: ask once, as in `roadmap`'s "Mode question"; write the line under the title; commit.
- **Supervised**: the user approves each slice's final checkpoint before the next slice starts; a slice's spec is written when it starts.
- **Unsupervised**: slices are built one after another without the user, under the roadmap's Autonomy rules; approvals wait until they're back; each slice runs in its own `spec-coordinator` (Nested run, below).

## Switching mode
- A mode said when invoking that differs from the `Mode:` line: rewrite the line, log the switch, dated, in the roadmap's decisions log; commit.
- To unsupervised: plan what's missing first (below).

## Planning what's missing (unsupervised)
- Needed when a slice in scope is at `IDEA`, or `## Autonomy` is missing or lacks the four rules of `roadmap`'s "Autonomy rules" (an old free-form section counts as missing).
- Slices at `IDEA`: run `interview` with target "several slices" for those slices only; their specs from the `spec` template, "Files by layer" and "Tasks" reading "Planned at build time".
- Rules missing: ask them as in `roadmap`'s "Autonomy rules"; no slice at `IDEA`: ask only the rules.
- Approval via plan mode, as in `roadmap`: the new specs and the `## Autonomy` section.
- On approval: write only the new spec files (split the plan file as `roadmap` does); set those rows to `SPEC` with their links; fill in `## Autonomy` in the existing roadmap; commit.
- No offer to start: the run continues.

## Before starting
- `.claude/settings.json` must have `"worktree": {"baseRef": "head"}`; if missing, ask to add it, then commit it.
- `.claude/worktrees/` is in the project's `.gitignore`; if missing, add it and commit it first.
- The working tree must be clean.
- Unsupervised:
  - plan what's missing first (above);
  - every spec in scope is approved;
  - the rest of the pre-flight checks, as in `roadmap`'s "Pre-flight (unsupervised)";
  - wait for a go, unless the user just said yes to starting at roadmap approval.

## Branch
- Roadmap: one branch `milestone/<milestone>` from the default branch for the whole roadmap; slices stack on it.
  - Extra branches from it are allowed when useful; merge them back into it, never into the default branch.
  - Merged into the default branch only once every slice is approved.
- One-off spec: `spec/<slice>` from the default branch.
- Reuse the branch if it exists.

## Per slice
0. Supervised, slice at `IDEA`: run `spec` for it (interview, then approval in plan mode), then continue with this slice in the same run.
1. Status `BUILDING`; commit; note that commit in `LOG.md` as the slice's start.
2. "Planned at build time": plan files and tasks now from the current code (`spec` rules).
   - Supervised: show the updated spec via plan mode and wait for approval.
   - Unsupervised: write and commit it without asking.
3. Waves, review, final checkpoint (below).
4. Supervised: the run ends after the slice's approval; the next slice starts in a fresh `/deliver`.
5. Unsupervised: the roadmap coordinator runs the slices as in Nested run; a slice whose final checkpoint is written counts as done for dependencies.

## Nested run (unsupervised)
- For the roadmap coordinator (the main session), after "Before starting" and "Branch".
- Per slice, in order, one at a time: start one `spec-coordinator` agent, without worktree isolation.
- Brief: the roadmap path, the slice number, the spec path and the branch. Nothing else.
- Keep its agent id until the slice is approved.
- Read only its summary, the file check and the slice's `## Final checkpoint`; never agents' transcripts or diffs.
- File check after every hand-back (first run, mismatch fix, remarks):
  - the branch is checked out and the working tree is clean;
  - the roadmap row reads `BUILDING · needs you: approve final checkpoint (...)`, or a blocked status;
  - checkpoint written: `LOG.md` has `## Final checkpoint`, its end commit is on the branch, and every task is `DONE`;
  - blocked: the row reads `BUILDING · needs you: <reason>`, and `LOG.md` records the cause (a `FAILED` task, or majors left after review round 2).
- Mismatch:
  1. resume the spec-coordinator once with `SendMessage`, naming what's off;
  2. still off: start a fresh `spec-coordinator` with the brief plus "pick up from the files; fix: <what's off>";
  3. still off: mark the slice blocked with what's off, as in Blocked slice.
  - Log each mismatch and recovery in the slice's `LOG.md`.
- Then the next slice, or the Autonomy rule "Blocked slice".
- When the run is over: the summaries as in Final checkpoint, taken from each slice's `## Final checkpoint` in `LOG.md`.

## Slice-only mode (spec-coordinator)
- Per slice steps 1–3, for the slice in the brief only; "Before starting" is the roadmap coordinator's job.
- Unsupervised throughout: no plan mode, no questions to the user; the Autonomy rules decide.
- Fresh pick-up (the brief says "pick up from the files"): keep the existing start and status; reset `DOING` tasks to `TODO`; continue from the first step not yet logged in `LOG.md` (waves, review round, checkpoint).
- Final checkpoint: write it and set the status; the hand-back summary below replaces the chat summary and the wait.
- Blocked: set the status as in Blocked slice, then hand back. Never start another slice.
- **Waiting**:
  - every agent you start runs in the foreground, since ending your turn is handing back: one message per wave, its `Agent` calls in parallel; never `run_in_background`, never `SendMessage`;
  - so nothing you started is still running when you hand back;
  - fix rounds and the round-2 re-check use fresh foreground agents: a fresh implementer gets its task plus its findings, with `isolation: worktree`; a fresh reviewer gets the slice and only the majors to re-check;
  - worktrees are still kept until the slice is approved; agent ids aren't needed.
- Hand-back summary, at most ~10 lines:
  - outcome: checkpoint written, or blocked and why;
  - end commit;
  - tasks: done and failed;
  - review: majors and minors, fixed, won't fix;
  - anything that needs a look;
  - a link to `LOG.md`.
- Resumed with remarks: run them as a fix round with fresh foreground implementers (Waiting); update the checkpoint; hand back a new summary.
- Resumed with a file mismatch: fix what's named, then hand back.

## Waves
- Ready: `TODO` tasks whose dependencies are `DONE`.
- Ready tasks with disjoint files run in parallel: one fresh `implementer` each, with `isolation: worktree`.
- The task's `Model:` overrides the implementer's default model.
- Mark each task `DOING` and commit before launching its agent.
- Brief: the spec path, the task number, the branch, and dependencies' completion notes.
- Keep each agent's id and its worktree until the slice is approved: it fixes its own review findings there later.
- Merge each finished worktree into the branch; mark the task `DONE`; log it; commit.
- On a failure: mark it `FAILED — <reason> ([log](LOG.md#...))`; let the wave finish; merge what succeeded; then treat the slice as blocked.

## Review
1. A fresh `reviewer` reviews the slice against the spec: the branch, with the slice's start commit as base.
2. Fix round: send each implementer its findings and the branch name, continued with `SendMessage`.
   - A finding with no owner goes to the implementer of the closest task.
   - If an agent can't be continued, brief a fresh `implementer` with its task and the findings, with `isolation: worktree`.
   - Each implementer works in its own worktree: it merges the branch in first, then fixes and commits.
   - Implementers whose findings touch disjoint files work in parallel.
   - Merge each finished worktree into the branch, as after a wave.
   - Each finding gets fixed, or answered "won't fix, because ..."; log either.
3. Round 1 had a major finding: continue the same `reviewer` and have it check only those majors.
   - Majors left: the slice is blocked (Blocked slice).
4. No second fix round.

## Final checkpoint
- Write `## Final checkpoint` in `LOG.md` (`templates/log.md`); commit.
- Status: `BUILDING · needs you: approve final checkpoint ([log](<path to LOG.md>#final-checkpoint))`; commit.
- Don't use plan mode here. Write a short summary in chat:
  - what was built, in a few bullets;
  - anything that needs a look: deviations, assumptions, won't-fix findings, unfixed minors;
  - a link to the full checkpoint in `LOG.md`.
- End by saying what approval does, never offering to start the next slice; then wait:
  - one-off spec, or a roadmap's last slice: "Approve and I'll merge into `<default>`, push and clean up. Or tell me what to change."
  - other roadmap slices: "Approve and I'll mark it done; the milestone is merged into `<default>` once every slice is approved. Or tell me what to change."
- Unsupervised: give the summaries when the run is over, one slice at a time, in order.

## On approval
1. Status `DONE` (roadmap row or spec header); commit on the branch.
2. Roadmap slice with slices left to approve: no merge.
   - Supervised: stop. End with "Slice done. Next: `<next>`. Run `/clear`, then `/deliver`."
   - Unsupervised: give the next slice's summary.
3. One-off spec, or the roadmap's last slice (every other slice `DONE`, `SKIPPED` or `DROPPED`):
   1. `git checkout <default>` and `git merge --no-ff <branch>`.
   2. If there's a remote: push the default branch. Never force; if rejected, stop and tell the user.
   3. Delete the branch's worktrees, and the branch and any extra branches from it, locally and on the remote.
   4. End with "Merged into `<default>`." (roadmap: "Milestone done.").

## On remarks or rejection
- Fixes go to the owning implementers, as in the fix round; then update the checkpoint in `LOG.md` and give a new summary in chat.
- Nested run: resume the slice's spec-coordinator with the remarks and show its new summary. If it can't be resumed (new session, error), start a fresh `spec-coordinator` with the brief plus the remarks (pick up from the files).
- Slices are approved in order: a rejected slice holds every slice after it.

## Blocked slice
- Status: `BUILDING · needs you: <what's wrong> ([log](...))`.
- Supervised: stop and tell the user.
- Unsupervised: follow the roadmap's Autonomy rule "Blocked slice".

## Log
- `LOG.md` in the spec folder, from `templates/log.md`: the trail of the run.
- After each merge: the task's commit, deviations and notes, or its failure.
- After each review round: findings as reported, then fixes or "won't fix".
- Committed with the step it records.

## Coordinator
- Plans, briefs, merges and tracks status; never writes production code.
- In a nested run the main session is the roadmap coordinator, and each spec-coordinator is its slice's coordinator.
- Reads agents' reports, not their diffs.
- Starts each slice from the files (roadmap, spec, log), not from memory.
- Status lives in one place: the roadmap row (slice), the spec header (one-off), the task table (task).
- Commits that stage only `tickets/` and `GLOSSARY.md`: `git commit --no-verify`, so the project's hooks (tests, checks) don't run. Any other commit runs them.
