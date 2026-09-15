[English](AI-Memory) | [简体中文](AI-记忆)

# AI Memory

AI Memory lets the assistant **remember durable facts about you across conversations** — your work context, preferred file locations, phrasing habits, and explicit instructions. Memories are user-level (app-wide), not tied to a single M365 account.

Everything is stored locally in SQLite (`chat_history.db`) and never synced to any cloud. When a memory is used, it travels to your configured model provider as part of the prompt — same disclosure as the chat content itself.

## 1. Automatic extraction

- Every time the accumulated number of **your** messages in a conversation reaches the threshold (default **6**, configurable to 3 / 6 / 12), the app runs a background extraction with the current default model over the recent message window.
- The extractor keeps only **durable facts**, merges semantic duplicates (keeping the richer phrasing), and prefers the newer side on conflict. It produces at most 20 items, one sentence each, in the language of the conversation.
- Extraction is **best-effort and silent**: it never blocks the chat and never pops errors. If the model outputs malformed JSON, this round is simply discarded and retried next time.
- **Manual** memories and **pinned** memories are never overwritten by automatic extraction.

## 2. How memories are used

When you send a message, enabled memories are injected into the system prompt under *Known user context*, with instructions to reference them naturally and not recite "I remember you told me…". Injection is capped at **20 items / 2000 characters** (pinned first, then most recently used).

**Disclosure.** When an answer actually used memories, a muted line — *"Combined N memories"* — appears under the answer. Click it to expand the exact items, each with a shortcut to edit it in Settings.

## 3. Inline commands

Type these at the start of a chat message:

| Command | Effect |
|---|---|
| `#remember <text>` | Saves the text directly as a memory (no LLM involved) and confirms in the chat. |
| `#forget <keyword>` | Deletes memories whose content matches the keyword and reports how many were removed. |

Normal messages containing `#` are unaffected — only messages *starting* with the keyword are intercepted, and they are never sent to the model.

## 4. Managing memories

**Settings → AI Assistant → Memory:**

- Master switch (on by default) and extraction threshold (3 / 6 / 12).
- Full list with content, source conversation, timestamps, and use count.
- Add, edit, enable/disable, pin, and delete. Delete is a hard delete — the memory is removed immediately and excluded from all future prompts.
- *Extract now* triggers one extraction round manually (useful after switching to a stronger model).

## 5. Storage & privacy

- Memories live in the `memories` table of the local `chat_history.db`; each keeps a traceable link to its source conversation but is **not** deleted when that conversation is deleted.
- Nothing leaves the machine except when a memory is injected into a prompt — which goes only to the model provider you configured, and is covered by the chat privacy notice.
- Disable the master switch and no memory content is ever included in any prompt.

## See also

- [[AI-Assistant]] — the assistant itself
- [[Drive-Catalog-Sitemap]] — the other "black box" made visible: the site map
