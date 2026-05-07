# Skill: n8n-workflow

**Use when:** authoring, editing, sanitizing, or reviewing n8n workflow JSON files in this repo. Trigger on any task that mentions "n8n", "workflow", a file in `workflows/`, importing/exporting n8n JSON, or making a workflow "ready to commit."

This skill is the canonical playbook for working with n8n exports in this repo. The repo-wide rules in `AGENT.md` always take precedence; this file fills in the *how*.

---

## 1. n8n workflow JSON shape

Every committed workflow has these top-level keys:

```jsonc
{
  "name": "AI <Provider> <Job>",   // Title Case, prefix "AI " if it uses an LLM
  "nodes": [ /* one object per node */ ],
  "connections": { /* node-name → outgoing edges */ },
  "pinData": {}
}
```

A typical node looks like:

```jsonc
{
  "parameters": { /* node-specific config */ },
  "id": "75ea4abd-c531-4989-9934-4bdfe8b8c09a",   // UUID, stable across edits
  "name": "📬 Watch Gmail Inbox",                  // emoji + Title Case action
  "type": "n8n-nodes-base.gmailTrigger",
  "typeVersion": 1.2,
  "position": [-720, 208],                          // [x, y] on the canvas
  "credentials": {
    "gmailOAuth2": {
      "id": "<OAUTH2_ID_HERE>",                     // PLACEHOLDER, never a real ID
      "name": "Gmail account"
    }
  }
}
```

`connections` maps a *source node name* (not ID) to an array (per output index) of arrays (per fan-out) of edge objects:

```jsonc
"connections": {
  "📬 Watch Gmail Inbox": {
    "main": [
      [
        { "node": "🤖 Claude AI Classifier", "type": "main", "index": 0 }
      ]
    ]
  }
}
```

Important consequence: **renaming a node breaks `connections`.** If you rename, update every reference in `connections` and in any `={{ $('node name').item.json.x }}` expressions inside other nodes.

### Fields to strip before committing

n8n's "Download" sometimes adds instance-specific noise. Remove these top-level keys if present:

- `versionId`
- `id` (top-level workflow ID, **not** node IDs)
- `meta.instanceId`
- `staticData`
- `tags`
- `triggerCount`
- `active` (let the importer decide)

Node-level `webhookId` values are fine to keep; they're regenerated per-instance on import for HTTP-triggered nodes.

---

## 2. Naming

Node names follow `<emoji> <Title Case Action>`. Use the table below; if you need a new category, add a row to `AGENT.md` in the same PR.

| Action | Emoji | Examples |
|---|---|---|
| Trigger / watcher | 📬 📡 ⏰ | `📬 Watch Gmail Inbox`, `⏰ Daily 9am Trigger`, `📡 Webhook: New Lead` |
| Filter / gate | 🔍 🚦 | `🔍 Skip Already Processed`, `🚦 Only Paid Customers` |
| Transform / code | 🔧 🧮 | `🔧 Parse AI Response`, `🧮 Compute Totals` |
| AI / LLM call | 🤖 | `🤖 Claude AI Classifier`, `🤖 Summarize Ticket` |
| Branching | 🔀 | `🔀 Route by Category` |
| Merge | 🔗 | `🔗 Merge Branches` |
| Tag / label | ✅ 🏷️ 🧾 | `✅ Tag as AI/Reviewed`, `🧾 Add Label: Invoice` |
| Notify / output | 📨 📣 ✏️ | `✏️ Create Draft Reply`, `📣 Slack Alert` |
| Logging | 📋 | `📋 Log Action` |
| Destructive | 🗑️ 🚨 | `🗑️ Mark as Spam`, `🚨 Star Urgent Email` |

The workflow `name` field (top-level JSON) is **plain Title Case**, no emoji, prefixed with `AI ` if it uses an LLM (e.g. `"AI Gmail Email Organizer"`).

---

## 3. Standard node patterns

These are the patterns we use across workflows. Reach for them first instead of inventing new shapes.

### Polling trigger with idempotency filter (Gmail)

```jsonc
{
  "parameters": {
    "pollTimes": { "item": [{ "mode": "everyX", "value": 5, "unit": "minutes" }] },
    "filters": {
      "labelIds": ["INBOX"],
      "q": "-label:AI/Reviewed -from:me"   // EXCLUDES already-processed messages
    }
  },
  "type": "n8n-nodes-base.gmailTrigger"
}
```

The `-label:AI/Reviewed` filter is what makes the workflow safe to re-run. The corresponding tag-as-reviewed step happens at the end of the workflow.

### Polling trigger + IF gate (Outlook)

Outlook's trigger doesn't take a server-side filter, so we add an `IF` node right after:

```jsonc
{
  "parameters": {
    "conditions": {
      "conditions": [{
        "leftValue": "={{ ($json.categories || []).join(',') }}",
        "rightValue": "AI-Processed",
        "operator": { "type": "string", "operation": "notContains" }
      }]
    }
  },
  "name": "🔍 Skip Already Processed",
  "type": "n8n-nodes-base.if"
}
```

### AI/LLM call

Two options for calling Claude:

**Option A: native LangChain Anthropic node** (preferred when available)

```jsonc
{
  "type": "@n8n/n8n-nodes-langchain.anthropic",
  "typeVersion": 1,
  "parameters": {
    "modelId": { "__rl": true, "value": "claude-haiku-4-5-20251001", "mode": "list" },
    "messages": { "values": [{ "content": "=<prompt with {{ $json.x }} expressions>" }] }
  },
  "credentials": { "anthropicApi": { "id": "<ANTHROPIC_API_KEY_HERE>", "name": "Anthropic account" } }
}
```

**Option B: HTTP Request to `https://api.anthropic.com/v1/messages`** (use when the LangChain node isn't installed)

```jsonc
{
  "type": "n8n-nodes-base.httpRequest",
  "parameters": {
    "method": "POST",
    "url": "https://api.anthropic.com/v1/messages",
    "authentication": "genericCredentialType",
    "genericAuthType": "httpHeaderAuth",
    "sendHeaders": true,
    "headerParameters": { "parameters": [
      { "name": "anthropic-version", "value": "2023-06-01" },
      { "name": "content-type", "value": "application/json" }
    ]},
    "sendBody": true,
    "specifyBody": "json",
    "jsonBody": "={ \"model\": \"claude-haiku-4-5-20251001\", \"max_tokens\": 1024, \"messages\": [...] }",
    "options": { "timeout": 30000 }
  },
  "credentials": { "httpHeaderAuth": { "id": "REPLACE_WITH_ANTHROPIC_CREDENTIAL_ID", "name": "Anthropic API Key" } }
}
```

Always set a `timeout` (we use 30s) on HTTP-based AI calls.

### Defensive JSON parser

LLM output is unreliable enough that *every* AI call is followed by a Code node that parses defensively:

```js
const items = $input.all();
const results = [];

for (const item of items) {
  const apiResponse = item.json;
  let parsed;
  try {
    const rawText = apiResponse.content[0].text;
    const cleaned = rawText.replace(/```json|```/g, '').trim();
    parsed = JSON.parse(cleaned);
  } catch (e) {
    parsed = {
      category: 'FYI', priority: 'low',
      summary: 'Could not classify (parse error)',
      suggested_action: 'archive', draft_reply: '', confidence: 'low'
    };
  }

  const originalEmail = $('📬 Watch Gmail Inbox').first().json;
  results.push({ json: { /* merge originalEmail + parsed */ } });
}

return results;
```

Three things to copy:

1. Strip ` ```json ` and ``` ``` ``` fences before parsing — Claude sometimes adds them despite instructions.
2. The `catch` block must produce a *valid downstream object* with safe defaults (e.g. category `FYI`, action `archive`). Never `throw` from a parser node — it kills the whole batch.
3. Pull the original input back via `$('<trigger node name>').first().json` so downstream nodes don't have to re-look it up.

### Switch / router

Switch nodes use `outputKey: <CategoryName>` per branch and a `fallbackOutput: "extra"` named via `renameFallbackOutput` for the default case. Keep route conditions exact-match on a parsed-and-cleaned field (e.g. `$json.category`), not a raw LLM string.

### Log node

Every workflow has exactly one `📋 Log Action` Code node, downstream of the parser, that prints a one-line audit log:

```js
const data = $input.first().json;
console.log(`[AI Organizer] ${new Date().toISOString()}`);
console.log(`  From:     ${data.from}`);
console.log(`  Subject:  ${data.subject}`);
console.log(`  Category: ${data.category} (${data.confidence} confidence)`);
console.log(`  Action:   ${data.suggested_action}`);
return $input.all();   // pass through unchanged
```

The log node is a pass-through — it never modifies items. Keep the prefix (`[AI Organizer]`, `[Invoice Extractor]`, etc.) consistent so n8n's execution logs are greppable.

### Final tagging step

The last node in any inbound-processing workflow tags the item as processed (Gmail label `AI/Reviewed`, Outlook category `AI-Processed`, DB column `processed_at`, etc.) so the next poll skips it. This is the other half of the idempotency contract.

---

## 4. Sanitization (pre-commit checklist)

Run these checks **before** writing/saving JSON to `workflows/`:

- [ ] All `credentials.<type>.id` values are placeholders (`<OAUTH2_ID_HERE>`, `<ANTHROPIC_API_KEY_HERE>`, `REPLACE_WITH_*_CREDENTIAL_ID`). Search the JSON for any 16+ char alphanumeric blob inside a `credentials` block — those are real IDs.
- [ ] No real email addresses in node parameters or comments. (Search for `@` in the JSON.)
- [ ] No real customer/account names in prompts or labels.
- [ ] Workflow `name` field is Title Case, prefixed with `AI ` if applicable.
- [ ] Every node name has the right leading emoji.
- [ ] Top-level `versionId`, `id`, `meta.instanceId`, `staticData`, `tags`, `triggerCount`, `active` are stripped.
- [ ] JSON parses: `python -m json.tool workflows/<file>.json > /dev/null` exits 0.
- [ ] Filename is `kebab-case.json` and matches the workflow's job (not `Untitled-3.json`).
- [ ] `README.md` *Available workflows* table has a row for the new file.

The first item is the most common foot-gun. n8n exports include the credential ID even though it omits the secret itself. The ID alone won't grant access, but it leaks the customer's account structure and is a strong signal of carelessness with secrets — replace it.

---

## 5. Review checklist

When asked to review or audit a workflow (existing or proposed):

**Correctness**
- [ ] Trigger has an idempotency filter (label/category/query exclusion) or there's a downstream `🔍 Skip Already Processed` IF gate.
- [ ] AI call is followed by a defensive JSON parser with a `catch` fallback.
- [ ] Switch/router conditions are exact-match on a sanitized field.
- [ ] Final node marks the item as processed.
- [ ] Expressions referencing `$('node name')` use the *current* node name (not a stale rename).

**Robustness**
- [ ] HTTP-based AI calls set a `timeout`.
- [ ] AI prompts ask for "JSON only, no markdown, no backticks" and are paired with a fence-stripping parser.
- [ ] Destructive operations (delete, mark-as-spam, send) are gated behind a high-confidence branch or a human approval node.
- [ ] One `📋 Log Action` node exists.

**Hygiene**
- [ ] Sanitization checklist (§ 4) passes.
- [ ] Node names use emoji prefixes consistently.
- [ ] `connections` references match current node names.

**Observability**
- [ ] Log line includes timestamp, source identifier, classification result, action taken.
- [ ] Workflow name is descriptive enough that a stranger seeing only the n8n executions list could tell what it does.

If any check fails, fix it (or flag it for the human) before approving.

---

## 6. Common mistakes

- **Renaming a node without updating `connections` and `$('node name')` expressions.** Search the whole JSON for the old name when you rename.
- **Forgetting the idempotency filter** because the workflow worked once in testing. It will spam your customer the second time it runs.
- **Letting the AI prompt return prose.** Always: "Return ONLY a valid JSON object. No markdown, no backticks, no explanation."
- **Throwing from a parser node.** Use a `catch` with safe defaults; n8n's "Continue on Fail" is not a substitute.
- **Committing real credential IDs** because n8n's exporter included them. Replace, always.
- **Putting two unrelated workflows in one file** to "save space." One workflow per file. Always.

---

## 7. Useful expressions cheat sheet

```js
{{ $json.field }}                       // current item's field
{{ $('Node Name').item.json.field }}    // a specific upstream node's first item
{{ $('Node Name').first().json.field }} // same, more explicit
{{ $now }}                              // current Date in n8n's tz
{{ $now.toISO() }}                      // ISO timestamp
{{ $execution.id }}                     // execution ID (for logs)
{{ $workflow.name }}                    // workflow name (for logs)
```

In Code nodes, use `$input.all()` to get all incoming items (returns `[{ json, binary? }, ...]`) and `$input.first()` for the first one. Always return `[{ json: ... }, ...]` shape.
