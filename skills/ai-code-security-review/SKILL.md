---
name: ai-code-security-review
description: "Check generated code for the holes AI commonly leaves."
---

# Security Review of AI Code

Check generated code for the holes AI commonly leaves.

## Workflow

1. Look for missing authorization checks on every new endpoint or query.
2. Verify input validation, output encoding, and parameterized queries.
3. Search the diff for hardcoded secrets, debug flags, and permissive CORS.
4. Confirm error messages do not leak stack traces or internal data.
5. Run your normal scanners and tests; AI code gets no exemptions.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, credentials, or private user data into an AI tool; review generated code like a stranger wrote it.
- Document what was actually done, with dates and versions, so results stay reproducible.
