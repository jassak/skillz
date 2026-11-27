# Planning workflow: use cases

Which skills to use for which situation, what to type, and what you get.
Setup and the ticket layout are in the [main README](../../README.md).

## Which one?

| Situation | Start with |
|---|---|
| I don't know yet what I want | `/discuss` |
| I need to settle one decision | `/interview` |
| A tiny fix, obvious what to do | no workflow; just ask (with `tdd` linked) |
| A small feature or fix worth a spec | `/spec`, then `/deliver` |
| Something with several capabilities | `/roadmap`, then `/deliver` slice by slice |
| I'll be away and want work done meanwhile | `/roadmap` for an unattended run, then `/deliver … unattended` |
| I want a second opinion on a branch | `/review` |

## 1. Exploring an idea you're unsure about

You have a vague idea ("should the app plan meals?") and want to think it through,
with you asking the questions.

- Type: `/discuss should we add meal planning?`
- Claude answers, looks things up in the code or on the web, gives options with
  a recommendation, and pushes back. A short **Settled / Open** list keeps track.
- When it firms up, Claude offers the next step: a roadmap, a spec, or an
  interview on a single decision.
- Not now? Say "park it": you get `tickets/ideas/<stamp>-<name>.md`. Later,
  `/discuss` that file to pick it up again.

## 2. Settling a single decision

You know what you want but one choice is open (a storage format, a library, a
naming scheme).

- Type: `/interview which export format should we use?`
- Claude asks in rounds, each question with concrete options and its
  recommendation first. Facts it can look up, it looks up.
- You get the decisions as Q&A in chat; nothing is written unless you ask.

## 3. A tiny fix

The change is obvious and small (a typo, an off-by-one, a renamed flag).

- Just ask for it. No spec, no agents.
- With `tdd` linked, Claude reproduces the bug with a failing test first.

## 4. A small feature or fix: one spec

One capability, a few commits, worth agreeing on before it's built.

- Type: `/spec <what you want>`
- Claude interviews you, then shows the spec in the plan-mode view: scope,
  decisions, files, acceptance criteria, tasks. Read it, edit it or give remarks
  there, then approve; it's moved to `tickets/specs/<stamp>--<name>/SPEC.md`.
- Type: `/deliver`
- Agents build the tasks in parallel, a reviewer checks the branch, the same
  agents fix the findings. You get a **short summary in chat**: what was built,
  and anything worth a look (deviations, assumptions, findings not fixed). The
  full final checkpoint, with evidence per acceptance criterion and steps to
  try it, is in the spec's `LOG.md`.
- Reply to approve: its `spec/<name>` branch is merged into the default branch, pushed if there's a
  remote, and branches and worktrees are cleaned up. Or say what to change:
  it's fixed and you get a new summary.

## 5. A milestone, built slice by slice

Several capabilities that build on each other ("recipe photos": add, view, crop).

- Type: `/roadmap recipe photos`
- Interview at milestone level: goal, done-when, slices and their order, out of
  scope. Approve the roadmap in the plan-mode view; it's moved to
  `tickets/roadmaps/`.
- Type: `/deliver`
- It takes the next slice whose dependencies are done, writes its spec with you
  (as in case 4), builds it, and shows the final checkpoint.
- Approve: the slice is marked done and the run stops. Then `/clear` and
  `/deliver` for the next slice, so each slice starts with a fresh context.
- Slices stack on one `milestone/<name>` branch. It's merged into the default
  branch only when you approve the last slice.

## 6. Work done while you're away

You'll be away for hours and want the agents to finish a milestone meanwhile.

- Before leaving, type: `/roadmap recipe photos, for an unattended run`
- One interview covers **every** slice's decisions up front, plus the
  **Autonomy** section: what Claude may decide alone, what stops the run, and
  whether a blocked slice skips ahead or stops everything.
- Approve the roadmap and all the specs in one plan-mode view. Files and tasks
  are planned later, when each slice starts, from the code as it is then.
- Type: `/deliver the whole roadmap, unattended`
- Make sure permission prompts won't stall it (Claude warns you).
- Slices are built one after another. When you're back, you get each slice's
  summary in chat, one at a time, in order. Approving the last one merges the
  milestone; rejecting one holds the ones after it until it's fixed.
- Decisions Claude took on its own are marked *(assumed)*; the summary points
  them out and the checkpoint in `LOG.md` lists them all.

## 7. Building a spec you wrote or edited yourself

You wrote a `SPEC.md` by hand, or changed an approved one.

- Type: `/deliver tickets/specs/<folder>`
- Claude re-reads the file, so your version is what gets built. If "Files by
  layer" or "Tasks" say "Planned at build time", it plans them first and shows
  you the result.

## 8. Reviewing a branch

Work done outside the workflow, or a branch from someone else.

- Type: `/review` (current branch) or `/review <branch>`
- Findings are numbered, rated Major or Minor, with file, line and the
  expected fix. With a spec, it also checks the spec is met.

## 9. Approving from your phone

Through Remote Control, roadmaps and specs render in the chat, because they're
shown in the plan-mode view; build summaries are plain chat messages. Read,
approve or reply with remarks from the phone. Only the board needs a desktop
browser.

## 10. Watching progress

- Open `board/board.html` (Chrome, Edge or Arc) and pick the project's
  `tickets/` folder.
- One lane per roadmap plus "Small ideas"; columns To Do, In progress, Needs you,
  Done. It refreshes every 2 seconds.
- **Needs you** is what's waiting on you: an approval, a failed task, an
  escalated review finding. Click a card to open the ticket or log at that spot.

## 11. When something goes wrong

- **A task fails:** it's marked `FAILED` with a link to the log. Checkpointed,
  Claude stops and asks; unattended, the Autonomy section decides.
- **A major review finding isn't fixed:** after the second review, it's
  escalated to you as "needs you".
- **The session ended mid-run:** type `/deliver` again. Everything it needs is
  in the roadmap, spec and log, so it picks up from the files.
