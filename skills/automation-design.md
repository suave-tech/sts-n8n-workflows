# Skill: automation-design

**Use when:** the user describes an automation in vague terms ("I want X to happen when Y"), asks which trigger to use, asks how to make a workflow safe to re-run, asks about error handling, or wants help scoping a new workflow before any JSON gets written.

This skill covers *what* an automation should do; the `n8n-workflow` skill covers *how* to express it as n8n JSON. Use this one first when requirements are fuzzy.

---

## 1. Scope the automation before building

Before writing any JSON, get clear answers to these five questions. If the user hasn't volunteered them, ask.

1. **What event starts this?** A new email? A scheduled time? A webhook? A row in a database?
2. **What's the success outcome?** "An invoice gets filed in folder X." "A reply draft appears in the inbox." Be specific.
3. **What's the failure mode?** What's the worst that happens if this runs twice on the same input? If the LLM mis-classifies? If the API times out?
4. **Who's the human in the loop?** Are we autonomously sending replies, or only drafting them for review? What does the user want to *approve* vs. *automate*?
5. **What's the volume?** 5 items a day? 5,000? This decides polling vs. webhook, batch vs. per-item, and whether you can afford an LLM call per item.

A two-paragraph summary of the answers should live in the workflow `name` (short) and ideally in a comment node at the top of the canvas.

---

## 2. Choosing a trigger

| Situation | Use | Why |
|---|---|---|
| External system can call us | **Webhook** | Real-time, no polling cost, no missed events. |
| External system can't call us, but supports server-side filters | **Polling trigger with filter** (e.g. Gmail `q:` query) | Avoids re-processing, but has poll-interval lag. |
| External system can't filter | **Polling + IF gate** (Outlook pattern) | Same as above, but the "skip already processed" check moves into the workflow. |
| Recurring time-based job | **Schedule / Cron trigger** | Daily reports, hourly syncs. |
| Manual / on-demand | **Manual trigger** + `Execute Workflow` from another workflow | Useful for sub-workflows. |

Default poll interval for inbox-style automations: **5 minutes.** Tighter than that and you'll hit API rate limits; looser feels broken to humans.

---

## 3. Idempotency: the most important rule

Any workflow that processes inbound items **must** be safe to run twice on the same input. Two halves to this contract:

**Half 1 — filter at the trigger** so already-processed items don't enter the workflow:
- Gmail: `-label:AI/Reviewed` in the trigger query.
- Outlook: `IF` node checking `categories` doesn't contain `AI-Processed`.
- DB-driven: `WHERE processed_at IS NULL` in the trigger query.
- Webhook-driven: dedupe by event ID (use a Code node with a small in-memory set, or a key-value store).

**Half 2 — mark as processed at the end** so the filter has something to filter on:
- Gmail: add the `AI/Reviewed` label.
- Outlook: add the `AI-Processed` category.
- DB-driven: `UPDATE … SET processed_at = NOW()`.

Both halves must be present. One without the other is broken — half 1 alone never marks anything; half 2 alone keeps re-processing because the filter doesn't see the marker.

**Why the marker comes last.** If a downstream node fails (API down, parse error), the marker doesn't get added, and the next poll picks the item back up automatically. That's the retry behavior we want.

---

## 4. Error handling

Three categories, three responses:

### Transient errors (timeouts, 5xx, rate limits)

Don't try to handle them in-workflow. Let n8n's execution fail; the next poll will retry. Set timeouts (30s for AI calls), and use n8n's per-node "Retry on Fail" sparingly — too many retries on a stuck dependency just delay the inevitable failure.

### Predictable bad input (malformed LLM JSON, missing fields)

Handle inline with safe defaults. Example: if the AI returns prose instead of JSON, the parser node returns a `category: 'FYI', action: 'archive'` fallback rather than throwing. The item still gets logged and tagged as processed; the human can spot-check the log.

### Unexpected errors

Use n8n's **Error Workflow** setting (Workflow → Settings → Error Workflow) to route exceptions to a notification workflow that pings Slack/email. Don't silently swallow.

**Rule of thumb:** the workflow should fail loudly on bugs, fail quietly with safe defaults on bad data, and fail invisibly (i.e., retry) on transient infrastructure issues.

---

## 5. Human-in-the-loop vs. autonomous

Default to **human-in-the-loop** for any action that's hard to undo:

- Sending an email → create a *draft*, don't send.
- Deleting / archiving → label or move to a review folder, don't delete.
- Charging a card / making a purchase → never. Notify a human and stop.
- Posting publicly → never autonomous. Notify and stop.

Things that are reasonable to fully automate:

- Tagging / labeling.
- Routing into folders.
- Logging and reporting.
- Drafting (not sending).
- Read-only data syncs into internal stores.

When in doubt, ask the user explicitly: "Should this *do* X, or *suggest* X for review?" Defaulting to suggest is almost never wrong; defaulting to do has bitten us.

---

## 6. Observability

Every workflow needs three things:

1. **A `📋 Log Action` Code node** that prints one structured line per item. Greppable from n8n's execution view.
2. **A descriptive workflow `name`** so executions are recognizable in the UI without opening them.
3. **A consistent log prefix** (`[AI Organizer]`, `[Invoice Extractor]`) so logs from multiple workflows can be filtered.

If the workflow runs frequently (>100 executions/day), also consider:

- A daily/weekly digest workflow that summarizes execution counts and failures.
- Routing important branches (e.g. `Urgent` classifications) to Slack so a human sees them in real time, even if the per-item log only goes to n8n.

---

## 7. LLM-specific design notes

When a workflow calls an LLM, treat the LLM like an unreliable but cheap third-party API:

- **Prompt for strict JSON.** "Return ONLY a valid JSON object — no markdown, no explanation, no backticks." This wording works; weaker phrasings don't.
- **Pin the schema in the prompt.** Specify the exact keys and their allowed values (e.g. `"category": "Newsletter|NeedsReply|Invoice|FYI|Urgent|Spam"`).
- **Pin the model.** Hardcode the model ID (e.g. `claude-haiku-4-5-20251001`) so behavior doesn't shift under you when defaults change.
- **Truncate inputs.** `($json.body || '').substring(0, 2000)` — most LLM cost in our workflows is wasted on long email signatures and quoted history.
- **Choose the smallest model that works.** Haiku is the right default for classification/routing/summarization. Reach for Sonnet only when Haiku is measurably wrong on your data.
- **Always have a non-LLM fallback path.** The defensive parser's catch block is the simplest version: if the LLM response is unusable, classify the item as the safest possible category (`FYI` / `archive`) and let a human catch it.

Cost sanity check: at ~5-min polling on a normal inbox, you're looking at ~50-300 LLM calls/day. With Haiku that's pennies. If a workflow is going to do thousands of LLM calls per day, surface that in the design conversation before you build.

---

## 8. Composing workflows

Two patterns for keeping things modular:

**Sub-workflows via `Execute Workflow`.** If a sequence of nodes (e.g. "extract → classify → log") is reused across multiple parent workflows, factor it into its own workflow and call it. Pay attention to data shape contracts at the boundary.

**Branching via Switch / Router.** If one trigger fans out into different actions per category, use a Switch node with named outputs (`outputKey: "Urgent"`, `outputKey: "NeedsReply"`, etc.) and a renamed fallback. Don't chain IF nodes — Switch is more readable and easier to extend.

---

## 9. When *not* to build a workflow

Sometimes the right answer is "this shouldn't be an n8n workflow."

- One-shot tasks → write a script, run it once, throw it away.
- Workflows that need stateful, complex logic spanning days → use a real backend, not n8n.
- Workflows that need dozens of nodes to express a single concept → that concept probably belongs in a Code node or sub-workflow, not unrolled.
- Workflows that are mainly "call API → call API → call API" with no branching → consider a small backend script; n8n's value is in the trigger + UI + observability, not in chaining HTTP calls.

If you sense the user is reaching for n8n where it's not a fit, push back and propose the alternative.
