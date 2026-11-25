# claude-skills

Personal Claude Code skills, linked into projects as symlinks. Each project
chooses which skills it gets.

## Layout

```
skills/
  engineering/<skill>/SKILL.md   # how to build: design, tests, code review, ...
  planning/<skill>/SKILL.md      # what and when: tickets, roadmaps, ...
bin/sync-skills                  # links skills into a project
```

Skill names must be unique across categories, because they are linked flat
into `<project>/.claude/skills/<skill>`.

## Adding a skill

Create `skills/<category>/<skill>/SKILL.md` with `name` and `description`
frontmatter. The description decides when Claude uses the skill. Edits show up
in every linked project right away, with no sync needed. A new skill must be
added to a project's `skills.txt` before it is linked.

## Using skills in a project

```sh
~/projects/claude-skills/bin/sync-skills [project-dir]   # default: current dir
```

- First run: creates `<project>/.claude/skills.txt` listing every skill, and
  links them all.
- To drop a skill: delete or comment out (`#`) its line, then run sync again.
- To add a skill: add a `category/skill` line, then run sync again. Sync
  lists any skills in this repo that a project's `skills.txt` doesn't mention.

Sync only adds or removes symlinks that point into this repo. Skills the
project keeps in `.claude/skills/` itself are left alone. It also writes
`.claude/skills/.gitignore` so the links (absolute paths on this machine) are
not committed. Whether to commit `skills.txt` is up to you.

Restart Claude Code in the project after syncing.
