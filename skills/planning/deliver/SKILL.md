---
name: deliver
description: Build approved specs end to end - tasks implemented by parallel agents, reviewed, fixed, then shown at a final checkpoint and merged on approval. Handles one spec, several, or a whole roadmap, checkpointed or unattended. Use when the user wants a spec, slice, roadmap or milestone built.
---

# Deliver: Build Approved Specs

## Scope and mode
- Scope: one spec, a list of specs, or a roadmap (all slices not `DONE`, `SKIPPED` or `DROPPED`, in order).
- No spec yet: checkpointed runs `spec` as the slice's first step; unattended stops before starting.
- **Checkpointed** (default): the user approves each slice's final checkpoint before the next slice starts.
- **Unattended**: slices are built one after another without the user; approvals wait until they're back.

## Before starting
- `.claude/settings.json` must have `"worktree": {"baseRef": "head"}`; if missing, ask to add it.
- The working tree must be clean.
- Unattended:
  - every spec in scope is approved, and the roadmap has an `## Autonomy` section;
  - warn that permission prompts will stall the run, and wait for a go.

## Branch
- Roadmap slices: `milestone/<milestone>` from the default branch; slices stack on it.
- One-off spec: `spec/<slice>` from the default branch.
- Reuse the branch if it exists.

## Per slice
0. Checkpointed, slice at `IDEA`: run `spec` for it (interview, then approval in plan mode), then continue with this slice in the same run.
1. Status `BUILDING`; commit.
2. "Planned at build time": plan files and tasks now from the current code (`spec` rules).
   - Checkpointed: show the updated spec via plan mode and wait for approval.
   - Unattended: write and commit it without asking.
3. Waves, review, final checkpoint (below).
4. Checkpointed: the run ends after the slice's approval; the next slice starts in a fresh `/deliver`.
5. Unattended: go on with the next slice; a slice whose final checkpoint is written counts as done for dependencies.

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
1. A fresh `reviewer` reviews the branch against the spec.
2. Fix round: send each implementer its findings and the branch name, continued with `SendMessage`.
   - A finding with no owner goes to the implementer of the closest task.
   - If an agent can't be continued, brief a fresh `implementer` with its task and the findings, with `isolation: worktree`.
   - Each implementer works in its own worktree: it merges the branch in first, then fixes and commits.
   - Implementers whose findings touch disjoint files work in parallel.
   - Merge each finished worktree into the branch, as after a wave.
   - Each finding gets fixed, or answered "won't fix, because ..."; log either.
3. Round 1 had a major finding: continue the same `reviewer` and have it check only those majors.
   - Majors left: escalate; the slice is blocked.
4. No second fix round.

## Final checkpoint
- Write `## Final checkpoint` in `LOG.md` (`templates/log.md`), commit, and tag that commit `end/<spec folder>`.
- Status: `BUILDING · needs you: approve final checkpoint ([log](<path to LOG.md>#final-checkpoint))`; commit.
- Don't use plan mode here. Write a short summary in chat:
  - what was built, in a few bullets;
  - anything that needs a look: deviations, assumptions, won't-fix findings, unfixed minors;
  - a link to the full checkpoint in `LOG.md`.
- End by saying what approval does, never offering to start the next slice: "Approve and I'll merge into `<default>`, push and clean up. Or tell me what to change." Then wait.
- Unattended: give the summaries when the run is over, one slice at a time, in order.

## On approval
1. `git checkout <default>` and `git merge --no-ff end/<spec folder>`.
2. Status `DONE` (roadmap row or spec header); commit.
3. If there's a remote: push the default branch. Never force; if rejected, stop and tell the user.
4. Delete the tag.
5. When every slice on the branch is merged: delete its worktrees, and the branch locally and on the remote.
6. Otherwise merge the default branch back into the milestone branch.
7. Checkpointed: stop. End with "Merged. Next slice: `<next>`. Run `/clear`, then `/deliver`." (or "Milestone done.").
8. Unattended: give the next slice's summary.

## On remarks or rejection
- Fixes go to the owning implementers, as in the fix round; then update the checkpoint in `LOG.md` and give a new summary in chat.
- Slices are approved in order: a rejected slice holds every slice after it.

## Blocked slice
- Status: `BUILDING · needs you: <what's wrong> ([log](...))`.
- Checkpointed: stop and tell the user.
- Unattended: follow the roadmap's `## Autonomy`: skip to the next slice that doesn't depend on it, or stop.

## Log
- `LOG.md` in the spec folder, from `templates/log.md`: the trail of the run.
- After each merge: the task's commit, deviations and notes, or its failure.
- After each review round: findings as reported, then fixes or "won't fix".
- Committed with the step it records.

## Coordinator
- Plans, briefs, merges and tracks status; never writes production code.
- Reads agents' reports, not their diffs.
- Starts each slice from the files (roadmap, spec, log), not from memory.
- Status lives in one place: the roadmap row (slice), the spec header (one-off), the task table (task).
