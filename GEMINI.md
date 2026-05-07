# GEMINI.md

Instructions for the Gemini CLI agent (and other Google-powered agents) working in this repo.

## Read these first

1. [`AGENT.md`](./AGENT.md) — canonical conventions and rules. **This is the source of truth.**
2. [`README.md`](./README.md) — repo overview.
3. Skill docs under [`skills/`](./skills/):
   - [`skills/n8n-workflow.md`](./skills/n8n-workflow.md) — authoring, editing, sanitizing, and reviewing n8n workflow JSON.
   - [`skills/automation-design.md`](./skills/automation-design.md) — designing reliable automations.

When the user asks for help with a workflow, read `skills/n8n-workflow.md` end-to-end before editing JSON. When the user describes an automation in vague terms ("I want X to happen when Y"), read `skills/automation-design.md` first.

## Notes specific to Gemini

- Validate JSON before writing: `python -m json.tool workflows/<file>.json`.
- Don't introduce new dependencies, build tooling, or CI without an explicit request — this repo has no build step.
- **Never write real credential IDs or PII into committed JSON.** See `AGENT.md` § *Golden rules*.

## Updating conventions

Edit `AGENT.md` and the affected skill, not this file. This file is a pointer.
