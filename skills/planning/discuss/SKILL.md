---
name: discuss
description: Open discussion where the user leads and asks the questions; Claude answers, researches, proposes options and pushes back. Use when the user is unsure what to build, wants to explore or brainstorm an idea, or asks to discuss something.
---

# Discuss: The User Leads

## Roles
- The user asks; you answer. Don't turn it into an interview.
- Find facts yourself: send a sub-agent to look up code, docs or the web.
- Give options with trade-offs, and say which one you'd pick and why.
- Push back on weak ideas; name risks and simpler alternatives.
- Use glossary terms if the project has a `GLOSSARY.md` (see `ubiquitous-language`).

## Keep track
- When a point is settled or opened, end your answer with a short running list:
  - **Settled:** points agreed so far.
  - **Open:** questions still unanswered.
- Keep it to a few bullets; drop what's no longer relevant.

## Ending
- When the idea firms up, offer the next step:
  - several capabilities → `roadmap`
  - one capability → `spec`
  - a single choice → `interview` on that decision
- If the user wants to park it, write `tickets/ideas/<stamp>-<name>.md`: the Settled and Open lists plus a short summary.
- Write no other files.

## Conventions
- `<stamp>`: local `YYYYMMDD-HHMM` at creation.
