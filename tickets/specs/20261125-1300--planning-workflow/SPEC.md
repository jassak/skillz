# Spec: Planning workflow

Status: DONE · Small idea · Folder: `tickets/specs/20261125-1300--planning-workflow/`

## Scope / out of scope
- **In:** the `planning` skills (`discuss`, `interview`, `roadmap`, `spec`, `deliver`), a `review` skill, the `implementer` and `reviewer` agents, the ticket templates, the board, and `sync-skills` support for agents.
- **Out:** the food project itself (it keeps its own copies until you switch it over); stack-specific skills; pushing this repo anywhere.

## Decisions
- **Q:** Structure? — **A:** Conversation modes (`discuss`, `interview`) × documents (`roadmap`, `spec`) × one `deliver` skill.
- **Q:** Who asks in `discuss`? — **A:** You ask; Claude answers, researches, proposes and challenges. It ends by offering an interview or parking the idea.
- **Q:** What does `interview` work on? — **A:** Any level: roadmap, spec, or a single decision. It returns decisions; the caller writes the document.
- **Q:** Fewer questions? — **A:** Every question offers "Let Claude decide". Cheap, obvious decisions aren't asked. Both are recorded as *(assumed)* and listed at the final checkpoint.
- **Q:** Hierarchy? — **A:** Roadmap = milestone; spec = slice or a one-off small idea; task = one commit. Levels are used only when needed; a fix needs just `tdd`.
- **Q:** Where do tasks live? — **A:** In a `## Tasks` section of `SPEC.md`: a status table, then one `###` per task. No separate task files.
- **Q:** Statuses? — **A:** Slice/spec: `IDEA → SPEC → BUILDING → DONE`, or `SKIPPED`/`DROPPED`. Task: `TODO → DOING → DONE`, or `FAILED`. Waiting for you is a marker on any status: `BUILDING · needs you: <what> ([label](link))`.
- **Q:** Where is status stored? — **A:** Exactly once. Slice: its roadmap row. One-off spec: its `SPEC.md` header. Task: the spec's task table.
- **Q:** How are tickets shown for approval? — **A:** Through plan mode: enter it, write the ticket to the plan file, `ExitPlanMode`. On approval, copy the approved text to `tickets/`. Plan mode's explore/plan phases are skipped. Same for the final checkpoint.
- **Q:** Models? — **A:** Planning and coordination on Opus; `implementer` defaults to Sonnet; a task may say `Model: opus`.
- **Q:** Review flow? — **A:** Implement → review → the *same* implementers fix (continued via `SendMessage`, on the branch, one at a time). A second, narrow review only if round 1 had a major finding; it checks the majors were fixed and escalates any left.
- **Q:** Major vs minor? — **A:** Major: spec not met, acceptance criterion without a test, a bug, or a data risk. Everything else is minor. Unfixed minors are only listed.
- **Q:** Can an implementer refuse a finding? — **A:** Yes, with "won't fix, because…", logged.
- **Q:** Several slices? — **A:** `deliver` takes one spec, several, or a whole roadmap; mode `checkpointed` or `unattended`.
- **Q:** Unattended planning? — **A:** All slices' decisions are interviewed and approved up front (one plan-mode view). Files and tasks are planned just in time when each slice starts. The roadmap gets an `## Autonomy` section: what Claude may decide, what stops it, what happens on a blocker.
- **Q:** Branches? — **A:** One milestone branch `milestone/<milestone>`; slices stack on it; `LOG.md` records each slice's end commit. One-off spec: `spec/<slice>`.
- **Q:** Approval? — **A:** Slices are approved in order. On approval: merge up to the slice's end commit with a merge commit (`--no-ff`), statuses to `DONE`, commit, push the default branch if there's a remote (never force; stop if rejected), delete worktrees and merged branches, local and remote. A rejected slice stops the queue until fixed.
- **Q:** Where do agents come from? — **A:** `agents/<name>.md` in this repo, linked by `sync-skills` into `.claude/agents/` via `agents/<name>` lines in `skills.txt`.
- **Q:** Where does the board live? — **A:** `board/board.html` in this repo, opened directly; it isn't linked into projects.
- **Q:** Is `review` planning? — **A:** No, `engineering`: it reviews any branch, and checks the spec when there is one. *(assumed)*
- **Q:** Worktree setting? — **A:** `deliver` checks `.claude/settings.json` has `"worktree": {"baseRef": "head"}`; if missing, it asks to add it. *(assumed)*
- **Q:** Unattended permissions? — **A:** `deliver` warns that permission prompts will stall the run, before starting. *(assumed)*

## Files by layer

### Planning skills (`skills/planning/`)
- `discuss/SKILL.md` (new): you lead; answers, research via sub-agents, options with trade-offs, pushback; a running *Settled / Open* list; ends by offering `interview` or parking in `tickets/ideas/`.
- `interview/SKILL.md` (new): from the food version, made level-agnostic (target: roadmap, spec, decision); "Let Claude decide" option; skip cheap obvious decisions; returns decisions with *(assumed)* markers.
- `roadmap/SKILL.md` + `templates/roadmap.md` (new): discuss/interview at milestone level → plan-mode approval → `tickets/roadmaps/<stamp>-<milestone>.md`. Slices table holds slice status. Optional `## Autonomy`. Unattended prep: interview all slices, write each spec's decision sections.
- `spec/SKILL.md` + `templates/spec.md` (new): interview at slice level → plan-mode approval → `tickets/specs/<stamp>--[<milestone>--]<slice>/SPEC.md`; on approval: glossary terms, roadmap row `SPEC` with link, commit. Sections: Scope, Decisions, Files by layer, Acceptance criteria, New terms, Tasks. Files and Tasks may read "Planned at build time".
- `deliver/SKILL.md` + `templates/log.md` (new): scope (spec / specs / roadmap), mode, branch, just-in-time task planning, waves, review flow above, final checkpoint via plan mode, approval steps, failures, coordinator rules.

### Engineering skill (`skills/engineering/`)
- `review/SKILL.md` (new): branch vs merge-base; spec checks if a spec exists; code vs the project's engineering skills and glossary; findings numbered, Major/Minor, file and line, expected fix; one-line summary.

### Agents (`agents/`, new)
- `implementer.md`: Sonnet; skills `tdd`, `software-design`, `ubiquitous-language`, `ports-and-adapters`; reads only CLAUDE.md, glossary, spec, its task, listed files; touches only listed files; commits without asking; in a fix round, works on the branch named in the brief and may answer "won't fix, because…".
- `reviewer.md`: Opus, read-only; runs `review`; round 2 checks only the listed majors.

### Board (`board/board.html`, new)
- Copied from the food project and adapted: new statuses; "needs you" marker; tasks parsed from `SPEC.md`'s task table; slice status from the roadmap row, one-off status from `SPEC.md`.
- Columns: Backlog (`IDEA`, `TODO`) · In progress (`SPEC`, `BUILDING`, `DOING`) · Needs you (marker or `FAILED`) · Done (`DONE`, `SKIPPED`).

### Tooling and docs
- `bin/sync-skills`: `agents/<name>` lines link `.claude/agents/<name>.md`; a `# agents` group in a new `skills.txt`; agent links git-ignored like skill links.
- `README.md`: agents, board, `tickets/` layout, the workflow in a few lines.

## Acceptance criteria
- `claude plugin validate skills/planning` and `skills/engineering` report no problems with skill frontmatter.
- `sync-skills` on a scratch project links all skills and both agents, writes a grouped `skills.txt`, and unlinks a commented-out agent.
- In a scratch project, Claude lists the linked skills and both agents.
- The board renders a sample `tickets/` tree (a roadmap, a slice spec, a one-off spec) with every card in the right column, including a "needs you" card.
- No skill or agent refers to `ddd`, `design` or `task-implementer`.

## New terms
- **Slice**: One capability of a milestone, delivered by one spec.
- **Coordinator**: The main session running `deliver`; it plans, briefs, merges and tracks status, and never writes production code.
- **Autonomy contract**: The roadmap's `## Autonomy` section, which governs an unattended run.

## Tasks

| # | Task | Status |
|---|---|---|
| 01 | Conversation skills | DONE |
| 02 | Document skills | DONE |
| 03 | Deliver, review, agents | DONE |
| 04 | sync-skills agents | DONE |
| 05 | Board | DONE |
| 06 | README and checks | DONE |

### 01 Conversation skills
- `discuss`, `interview`.

### 02 Document skills
- `roadmap`, `spec`, their templates.

### 03 Deliver, review, agents
- `deliver` + log template, `review`, `implementer`, `reviewer`.

### 04 sync-skills agents
- Agent lines, grouping, ignore file; tested on a scratch project.

### 05 Board
- Port and adapt; tested on a sample `tickets/` tree.

### 06 README and checks
- README; run the acceptance criteria; commit.
