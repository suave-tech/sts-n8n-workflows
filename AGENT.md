# AGENT.md

Canonical instructions for any AI coding agent working in this repo (Claude Code, Cowork, Codex, Cursor, Gemini, Copilot, Aider, Continue, etc.). Tool-specific files (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.cursorrules`, `.github/copilot-instructions.md`) all defer to this document.

## Repository purpose

This repo holds reusable n8n workflow exports (JSON) that we deploy for clients and use internally. Each file in `workflows/` is meant to be importable into a clean n8n instance with no edits other than swapping in real credentials.

The deliverables here are **n8n workflow JSON files** — not application code. Most "edits" are structural changes to JSON, prompt tweaks inside Code/HTTP/AI nodes, and updates to the docs that surround them.

## Project layout

```
workflows/                      # All committed workflows live here
skills/                         # Portable, vendor-neutral skill docs
.claude/skills/                 # Same skills in Claude Code's native format
AGENT.md                        # ← you are here (canonical)
README.md                       # Human-facing overview
```

## Golden rules

1. **Never commit secrets.** Before writing/saving any workflow JSON, every `credentials.<type>.id` field must be a placeholder string. Acceptable placeholders: `<OAUTH2_ID_HERE>`, `<ANTHROPIC_API_KEY_HERE>`, `REPLACE_WITH_*_CREDENTIAL_ID`. If you see a real-looking ID (long random string), treat it as a leak and replace it.
2. **Never commit PII.** No real email addresses, names, account IDs, or customer data inside workflow JSON. Sample data in prompts/comments is fine if it's clearly fictional.
3. **One workflow per JSON file**, in `workflows/`, named `kebab-case.json`. The filename should describe the workflow's job (`invoice-extractor.json`, not `workflow-1.json`).
4. **Workflow `name` field** (the JSON field, not the filename) should be human-readable Title Case starting with `AI ` if it uses an LLM (`"AI Gmail Email Organizer"`).
5. **Node names use a leading emoji** matching the action category (see *Naming* below). This is non-negotiable — it's what makes our workflow diagrams scannable.
6. **Idempotency before activation.** Any workflow that processes inbound items (emails, webhooks, rows) must mark each processed item and filter marked items at the trigger. Reruns must be safe.
7. **AI nodes return strict JSON, parsed defensively.** Always pair an AI/HTTP-to-LLM node with a Code node that does `try { JSON.parse(...) } catch { return safe_default }`.
8. **Every workflow has a `📋 Log Action` Code node** that emits a structured one-line log per item, suitable for grepping in n8n's execution view.

## Naming convention (emoji prefixes)

| Action category | Emoji | Examples |
|---|---|---|
| Trigger / watcher | 📬 📡 ⏰ | `📬 Watch Gmail Inbox`, `⏰ Daily 9am Trigger` |
| Filter / gate | 🔍 🚦 | `🔍 Skip Already Processed` |
| Transform / parse / code | 🔧 🧮 | `🔧 Parse AI Response`, `🧮 Compute Totals` |
| AI / LLM call | 🤖 | `🤖 Claude AI Classifier` |
| Branching | 🔀 | `🔀 Route by Category` |
| Merge | 🔗 | `🔗 Merge Branches` |
| Write/label/tag | ✅ 🏷️ 🧾 | `✅ Tag as AI/Reviewed`, `🧾 Add Label: Invoice` |
| Notify / output | 📨 📣 ✏️ | `✏️ Create Draft Reply`, `📣 Slack Alert` |
| Logging | 📋 | `📋 Log Action` |
| Destructive | 🗑️ 🚨 | `🗑️ Mark as Spam`, `🚨 Star Urgent Email` |

If you're adding a category that isn't here, pick a sensible emoji and add a row to this table in the same PR.

## Workflow JSON shape

Every committed workflow has at least these top-level keys:

```jsonc
{
  "name": "AI <Provider> <Job>",
  "nodes": [ /* … */ ],
  "connections": { /* … */ },
  "pinData": {}
}
```

Do **not** commit `versionId`, `id`, `meta.instanceId`, `staticData`, `tags`, or `triggerCount` if n8n exported them — they leak instance-specific state. (n8n's "Download" sometimes includes them; strip them.)

## Working in this repo

### When asked to add a new workflow

1. Read `skills/n8n-workflow.md` — that's the canonical authoring playbook.
2. Read `skills/automation-design.md` if the task is more about *what* the automation should do than *how* to structure the JSON.
3. Build the JSON. Validate it with `python -m json.tool workflows/<file>.json` (or `jq . workflows/<file>.json`) before saving.
4. Run the **pre-commit checklist** in `skills/n8n-workflow.md`.
5. Update the *Available workflows* table in `README.md`.

### When asked to modify a workflow

1. Read the existing JSON end-to-end before editing — n8n workflows have implicit ordering via `connections` that's easy to break.
2. Preserve existing node `id` values unless you're removing the node. Other nodes' expressions reference them by name, but the IDs are also surfaced in n8n's UI history.
3. After editing, re-validate JSON and re-run the pre-commit checklist.

### When asked to "review" or "audit"

Use `skills/n8n-workflow.md` § *Review checklist*.

### When asked something that isn't about a workflow

Most other questions (SQL, Python, infra) aren't in scope for this repo. Answer briefly and ask whether the user wants you to scope a new workflow that would handle the underlying problem.

## Tooling

- **JSON validation:** `jq . <file>` or `python -m json.tool <file>`.
- **Diff readability:** keep keys in the order n8n exports them; don't reformat unrelated nodes.
- **No build step.** Don't add `package.json`, lockfiles, or CI config without an explicit ask.

## Defer to skills

Detailed how-tos live in skills, not in this file:

- `skills/n8n-workflow.md` — node patterns, expression syntax, sanitization, review checklist.
- `skills/automation-design.md` — choosing triggers, idempotency, error handling, observability.

If guidance in a skill conflicts with this file, **this file wins** and the skill should be updated in the same PR.
