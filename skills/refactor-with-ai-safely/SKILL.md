---
name: refactor-with-ai-safely
description: "Refactor in steps that stay green."
---

# Refactoring with AI Safely

Refactor in steps that stay green.

## Workflow

1. Get tests passing first; no safety net, no refactor.
2. Refactor one concern per commit: rename, extract, or move, not all three.
3. Ask AI for the smallest diff that achieves the step, then run the full suite.
4. Watch for silent behavior changes in generated code: defaults, ordering, error handling.
5. Stop and revert the step if the diff grows beyond what you can review.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, credentials, or private user data into an AI tool; review generated code like a stranger wrote it.
- Document what was actually done, with dates and versions, so results stay reproducible.
