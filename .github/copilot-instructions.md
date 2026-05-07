# GitHub Copilot instructions

This repo's canonical agent instructions live in `AGENT.md`. Read it first.

## Quick context

- This is a library of [n8n](https://n8n.io) workflow exports (JSON) used across Suave Tech Solutions client projects.
- Workflows live in `workflows/`, one per file, named `kebab-case.json`.
- There's no application code, no build, no test suite — the deliverable is JSON.

## Hard rules

1. **No real secrets.** Every `credentials.<type>.id` in committed JSON must be a placeholder (`<OAUTH2_ID_HERE>`, `<ANTHROPIC_API_KEY_HERE>`, `REPLACE_WITH_*_CREDENTIAL_ID`).
2. **No PII.** No real email addresses, names, account/customer IDs.
3. **Node names use emoji prefixes.** See `AGENT.md` § *Naming convention*.
4. **Idempotency required** for inbound-processing workflows. Mark processed items, filter at the trigger.
5. **AI calls return strict JSON**, parsed in a Code node with a try/catch fallback.
6. **Validate JSON** before saving: `python -m json.tool` or `jq .`.

## Where the detail lives

- `AGENT.md` — full conventions.
- `skills/n8n-workflow.md` — authoring/editing/reviewing workflow JSON, sanitization checklist.
- `skills/automation-design.md` — choosing triggers, idempotency, error handling, observability.

If a rule needs to change, update `AGENT.md` and the affected skill — not this file.
