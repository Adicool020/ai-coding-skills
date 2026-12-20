---
name: ai-pair-programming-handoff
description: "Hand work between human and AI without losing state."
---

# AI Pair-Programming Handoff

Hand work between human and AI without losing state.

## Workflow

1. Keep a short running note: goal, done, next step, open questions.
2. Commit small and often so any session can resume from a known state.
3. Summarize decisions and rejected options, not just final code.
4. End each session by writing the exact next action.
5. Review the handoff note before starting; stale notes cause repeated work.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, credentials, or private user data into an AI tool; review generated code like a stranger wrote it.
- Document what was actually done, with dates and versions, so results stay reproducible.
