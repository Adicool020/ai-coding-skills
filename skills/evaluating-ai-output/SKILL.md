---
name: evaluating-ai-output
description: "Decide whether AI output is actually good enough to ship."
---

# Evaluating AI Output

Decide whether AI output is actually good enough to ship.

## Workflow

1. Define acceptance checks before generating: tests, lint, types, manual cases.
2. Read the whole diff; skimmed code is unreviewed code.
3. Test the unhappy paths the generator likely skipped.
4. Compare against the spec line by line and list gaps explicitly.
5. If you cannot explain the code, it is not ready to merge.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, credentials, or private user data into an AI tool; review generated code like a stranger wrote it.
- Document what was actually done, with dates and versions, so results stay reproducible.
