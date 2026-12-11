# claude-skills

Personal Claude Code skills and agents, linked into projects as symlinks. Each
project chooses what it gets.

## Layout

```
skills/
  engineering/<skill>/SKILL.md   # how to build: design, tests, review, ...
  planning/<skill>/SKILL.md      # what and when: discuss, roadmap, spec, deliver, ...
agents/<name>.md                 # sub-agents used by deliver
board/board.html                 # ticket board for a project's tickets/
bin/sync-skills                  # links skills and agents into a project
tickets/                         # this repo's own tickets
```

Skill names must be unique across categories, because they are linked flat
into `<project>/.claude/skills/<skill>`.

## Adding a skill or agent

- Skill: `skills/<category>/<skill>/SKILL.md` with `name` and `description`
  frontmatter. The description decides when Claude uses the skill.
- Agent: `agents/<name>.md` with agent frontmatter.

Edits show up in every linked project right away. Something new must be added to
a project's `skills.txt` before it is linked.

## Using them in a project

```sh
~/projects/claude-skills/bin/sync-skills [project-dir]   # default: current dir
```

- First run: creates `<project>/.claude/skills.txt` listing everything, grouped
  by category, and links it all.
- `<category>/<skill>` lines link skills; `agents/<name>` lines link agents.
- To drop one: delete or comment out (`#`) its line, then run sync again.
- To add one: add its line, then run sync again. Sync lists anything in this
  repo that a project's `skills.txt` doesn't mention.

Sync only adds or removes symlinks that point into this repo; the project's own
skills and agents are left alone. It writes `.gitignore` files so the links
(absolute paths on this machine) aren't committed. Whether to commit
`skills.txt` is up to you. Restart Claude Code in the project after syncing.

## The planning workflow

```
discuss ──► roadmap ──► spec ──► deliver ──► final checkpoint ──► merge
   you ask    milestone   one slice   agents build,   you approve
              (interview) (interview) review, fix
```

- `discuss`: you lead and ask; Claude researches, proposes and pushes back.
- `interview`: Claude asks until every decision is settled, at any level. It
  skips cheap decisions with an obvious default; those are marked *(assumed)*.
- `roadmap`: a milestone split into slices. Once the slices are settled, it
  asks the mode: supervised or unsupervised.
- `spec`: one slice, or a one-off small idea, with tasks.
- `deliver`: builds one spec, several, or a whole roadmap, supervised or
  unsupervised. `implementer` agents build tasks in parallel, a `reviewer`
  reviews, the same implementers fix (supervised; in unsupervised runs, fresh ones). A narrow second review runs only after
  a major finding. In unsupervised runs each slice is handed to a
  `spec-coordinator` agent, which runs the implementers and the reviewer; the
  main session reads only summaries.

For when to use which, with examples, see the
[use cases](skills/planning/README.md).

Roadmaps and specs are shown for approval through plan mode,
so they render in the chat (also on mobile).

Tickets in a project:

```
tickets/
  roadmaps/<stamp>-<milestone>.md
  specs/<stamp>--<milestone>--<slice>/SPEC.md, LOG.md   # roadmap slice
  specs/<stamp>--<slice>/SPEC.md, LOG.md                # one-off spec
  ideas/<stamp>-<name>.md                                # parked ideas
```

Statuses: slice or spec `IDEA → SPEC → BUILDING → DONE` (or `SKIPPED`,
`DROPPED`); task `TODO → DOING → DONE` (or `FAILED`). Waiting for you:
`· needs you: <what>` after any status. Each status is stored in one place:
the roadmap row (slice), the spec's `Status:` line (one-off), the spec's task
table (task).

`deliver` needs `"worktree": {"baseRef": "head"}` in the project's
`.claude/settings.json`.

## Board

Open `board/board.html` in Chrome, Edge or Arc and pick a project's `tickets/`
folder. It re-reads the folder every 2 seconds and never writes. Click the
folder name to switch projects.
