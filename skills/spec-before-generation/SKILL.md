---
name: spec-before-generation
description: "Write the spec before asking AI to write the code."
---

# Spec Before Generation

Write the spec before asking AI to write the code.

## Workflow

1. State inputs, outputs, edge cases, and what must not change, in a few lines.
2. Name the files and patterns to follow so generated code matches the codebase.
3. Ask for a plan first on anything non-trivial; correct the plan, not the code.
4. Generate in small pieces you can review, not one giant file.
5. Keep the spec with the commit so reviewers know intent versus output.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, credentials, or private user data into an AI tool; review generated code like a stranger wrote it.
- Document what was actually done, with dates and versions, so results stay reproducible.
