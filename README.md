# ai-coding-skills

Practical skills for coding with AI assistants: spec-first prompting, reviewing generated code, and verifying output before it ships. Written from hands-on practice; honest scope, no inflated claims.

## Skills

| Skill | What it covers |
|---|---|
| [spec-before-generation](skills/spec-before-generation/SKILL.md) | Write the spec before asking AI to write the code. |
| [context-packing-codebase](skills/context-packing-codebase/SKILL.md) | Give the assistant the right context, not the whole repo. |
| [prompt-for-code-review](skills/prompt-for-code-review/SKILL.md) | Use AI as a second reviewer without outsourcing judgement. |
| [ai-generated-test-review](skills/ai-generated-test-review/SKILL.md) | Make generated tests prove behavior, not just pass. |
| [refactor-with-ai-safely](skills/refactor-with-ai-safely/SKILL.md) | Refactor in steps that stay green. |
| [debugging-with-ai](skills/debugging-with-ai/SKILL.md) | Debug with evidence, not with guesses. |
| [ai-code-security-review](skills/ai-code-security-review/SKILL.md) | Check generated code for the holes AI commonly leaves. |
| [ai-pair-programming-handoff](skills/ai-pair-programming-handoff/SKILL.md) | Hand work between human and AI without losing state. |
| [evaluating-ai-output](skills/evaluating-ai-output/SKILL.md) | Decide whether AI output is actually good enough to ship. |

## Use

Each skill is a self-contained `SKILL.md` playbook. Load the one matching your task, follow its workflow, and apply its falsifiers before claiming a result.

## Safety

Never paste secrets, credentials, or private user data into an AI tool; review generated code like a stranger wrote it.

## License

MIT. See [LICENSE](LICENSE).
