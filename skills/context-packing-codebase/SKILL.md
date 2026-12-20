---
name: context-packing-codebase
description: "Give the assistant the right context, not the whole repo."
---

# Context Packing for a Codebase

Give the assistant the right context, not the whole repo.

## Workflow

1. Include the failing test, the relevant module, and its direct dependencies only.
2. Trim logs to the first real error and its stack; noise hides signal.
3. Redact secrets, tokens, and personal data before pasting anything.
4. State versions (language, framework) so suggestions match your stack.
5. If answers drift, restart with a cleaner, smaller context pack.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never paste secrets, credentials, or private user data into an AI tool; review generated code like a stranger wrote it.
- Document what was actually done, with dates and versions, so results stay reproducible.
