---
name: ubiquitous-language
description: Keep one shared domain vocabulary in the project's GLOSSARY.md (after Eric Evans, "Domain-Driven Design"). Use when naming domain concepts in code, discussing requirements or domain terms with the user, or brainstorming features.
---

# Ubiquitous Language: One Vocabulary

## Rules
- Read `GLOSSARY.md` at the repo root before naming anything in the domain.
- Use glossary terms in discussion with the user and in code.
- Never use a word listed under _Avoid_, or any other synonym for a glossary term.

## Growing the glossary
- If `GLOSSARY.md` is missing, create it when the first term is agreed.
- Add a term once you and the user clearly agree on its meaning.
- Update an entry when that shared meaning changes; rename the code to match.
- Propose a new term when awkward code or a recurring unnamed idea points to a missing concept.
- Keep entries sorted alphabetically.

## Entry template
```
**Term**:
A one or two sentence description of the term.
_Avoid_: synonym, other-synonym
```
The _Avoid_ line is optional; add it when other words for the concept have come up.
