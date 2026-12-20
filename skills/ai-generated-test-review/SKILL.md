---
name: ai-generated-test-review
description: "Make generated tests prove behavior, not just pass."
---

# Reviewing AI-Generated Tests

Make generated tests prove behavior, not just pass.

## Workflow

1. Check each test would fail if the feature broke; delete tautologies.
2. Look for missing edge cases: empty, boundary, error, and permission paths.
3. Ensure mocks match real interfaces; a mock that lies makes green meaningless.
4. Run the new tests against the old code to confirm they catch the bug.
5. Keep tests readable; a test nobody understands gets deleted later.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, credentials, or private user data into an AI tool; review generated code like a stranger wrote it.
- Document what was actually done, with dates and versions, so results stay reproducible.
