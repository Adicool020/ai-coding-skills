---
name: debugging-with-ai
description: "Debug with evidence, not with guesses."
---

# Debugging with AI

Debug with evidence, not with guesses.

## Workflow

1. Reproduce first and capture the exact error, input, and environment.
2. Ask for hypotheses ranked by likelihood, each with a test that would falsify it.
3. Run the falsifying test before applying any suggested fix.
4. Change one variable at a time and note what each result ruled out.
5. Write the root cause in the commit message once proven.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, credentials, or private user data into an AI tool; review generated code like a stranger wrote it.
- Document what was actually done, with dates and versions, so results stay reproducible.
