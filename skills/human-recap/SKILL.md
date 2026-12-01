---
name: human-recap
description: Use when the user explicitly asks for a plain-language recap, says "human recap", "summarize what you did", "explain it like a human", or invokes human-recap with no arguments to have the latest response explained. Never runs on its own — only when the user asks for it.
---

# Human Recap

## Overview

The user is a fullstack developer who thinks in logic, not in documents.
They lose the thread in jargon-dense reports. This skill produces one
sectioned chat message they can read once and act on.

**The output IS a sectioned chat message with four sections, in order,
each under its own divider. Nothing else.**

## The four sections

```
## Situation
## Decisions
## Actions
## Open risks
```

- **Situation** — two or three sentences: where things stood before, what
  prompted the work. One idea per sentence.
- **Decisions** — every major choice made, each as `Choice — reason`.
  A decision with no reason is incomplete. Include rejected alternatives
  when the choice was close ("went with X over Y because ...").
- **Actions** — what was actually done, in the order it happened.
  Facts only; reasons live in Decisions.
- **Open risks** — what is uncertain, unfinished, or risky, and who must
  decide. Write "none" when there is nothing; never hide a risk.

## Two modes, same shape

1. **Recap of completed work** — fill all four sections from the session.
2. **Explanation of a proposed solution** — Situation = current state and
   the goal; Decisions = the options and the recommendation with reasons;
   Actions = what will be done if approved; Open risks = what could go wrong.

## Bare invocation (no arguments)

When this skill is invoked with no text: explain-mode, then stop. Take the
most recent message you (the AI) sent in this conversation and explain it in
free-flowing plain English — no headings, no bullet lists, no four-section
recap. Use the tone contract below. Cover what happened or was proposed, the
important choices and their reasons, and anything risky or unfinished. Ask no
questions. If the conversation has no prior AI message, say there is nothing
to explain yet and stop.

## Tone contract

- Conversational: write like a teammate explaining over coffee.
- Peer, not student: the user understands complex logic; only the
  vocabulary is off-limits, so trade jargon for everyday words.
- When a technical term is unavoidable, gloss it inline in five words or
  fewer: "N+1 queries (one database query per item)".
- Short sentences. One idea per sentence.
- Shorter than the original conversation. Cut repeats, keep every
  decision and every risk.

## Constraints

- Deliver in chat as Markdown with the four headings.
- No files, no commits, no diagrams. Text only.
- No auto-triggering: run only when the user asks.
