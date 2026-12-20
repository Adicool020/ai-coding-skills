---
name: prompt-for-code-review
description: "Use AI as a second reviewer without outsourcing judgement."
---

# Prompting for Code Review

Use AI as a second reviewer without outsourcing judgement.

## Workflow

1. Ask for specific checks: correctness, edge cases, security, performance, readability.
2. Provide the diff plus the intent; review without intent invents problems.
3. Require each finding to cite the line and a concrete failure scenario.
4. Verify every finding yourself; AI reviewers hallucinate bugs and miss real ones.
5. Record which findings you accepted and why, like any other review.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, credentials, or private user data into an AI tool; review generated code like a stranger wrote it.
- Document what was actually done, with dates and versions, so results stay reproducible.
