---
name: interview
description: Interview the user until every decision about a plan is settled, at any level (roadmap, spec, or a single decision). Use when the user knows roughly what they want and it needs pinning down, or asks to be interviewed, grilled or challenged; also called by roadmap and spec.
---

# Interview: Settle Every Decision

## Target
- Know what the answers feed: a roadmap, a spec, a single decision, or several slices at once.
- The target sets the depth: a roadmap needs goals, slices and order; a spec needs behavior, edge cases and acceptance criteria.
- If a skill called you, it states the target; otherwise ask, or infer it from the request.

## Design tree
- Every decision branches into the decisions that hang off it.
- The **frontier**: decisions whose prerequisites are settled, so they can be asked now.
- A question that depends on another open question waits for a later round.
- Seed the tree with any open questions you were given.

## Rounds
- Ask the whole frontier in one round with `AskUserQuestion`, then wait for the answers.
- One question per tab; at most 4 per call, so split a larger frontier over consecutive calls, most fundamental first.
- Options: 2–3 concrete ones, your recommendation first, labelled "(Recommended)", then **"Let Claude decide"**.
- Each question stands alone: context and trade-offs go in the question and option descriptions, not in chat.
- After each round, recompute the frontier and ask the next.

## Fewer questions
- Don't ask what you can find out: send a sub-agent for facts from the code, files or tools.
- Don't block on it: only questions downstream of a running lookup wait.
- Don't ask decisions that are cheap to reverse and have an obvious default; decide them.
- Decisions you take, and those the user hands you with "Let Claude decide", are marked *(assumed)*.
- Ask what is costly to reverse, or a matter of the user's taste or priorities.

## Ending
- Done when the frontier is empty: every branch visited, nothing silently assumed.
- Return the decisions as Q&A: `**Q:** question — **A:** answer and why`, with *(assumed)* where it applies.
- Write no files; the calling skill writes the document.
- Called directly: show the Q&A in chat and wait for the user to confirm before acting on it.
