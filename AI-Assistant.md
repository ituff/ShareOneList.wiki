[English](AI-Assistant) | [简体中文](AI-助手)

# AI Assistant (Ask AI)

ShareOneList ships a built-in AI assistant on the **Home** page. It combines cloud file search with a streaming chat that is grounded in your own OneDrive / SharePoint files — you bring your own model provider, and your files stay in your Microsoft 365 tenant.

- **Where:** Home page → type in the central box → choose **Search files** or **Ask AI**
- **Bring your own model:** any OpenAI-compatible provider or Azure OpenAI
- **Grounding:** answers are based on your cloud files first; citations are clickable

## 1. Configure a model provider

Open **Settings → AI Assistant** and add a provider.

| Setting | Description |
|---|---|
| Preset | OpenAI, Azure OpenAI, DeepSeek, Alibaba DashScope, Moonshot (Kimi), Zhipu (GLM), Ollama (local), Custom. A preset only pre-fills the fields — everything stays editable. |
| Kind | `OpenAI-compatible` or `Azure OpenAI` |
| Base URL | e.g. `https://api.openai.com/v1`. For Azure: `https://{resource}.openai.azure.com` plus an API version |
| API Key | Stored in the OS secure store — Windows Credential Manager / macOS Keychain. It is **never** written to the JSON config file, never logged, and the UI only ever shows a masked hint (e.g. `sk-…abcd`). |
| Models | One or more model IDs with display names. The model ID box offers a fuzzy-matched dropdown fetched from the provider's `/models` endpoint (Azure has no such endpoint — type the deployment name manually). |

**Default model.** The first saved model becomes the default automatically. Exactly one default exists at any time; switching it is one click on the provider card. A provider that owns the default model cannot be deleted until you pick another default.

**Test connection.** Each provider card has a *Test connection* button. It sends a minimal chat request and distinguishes **network unreachable** from **authentication failed / API error**, so you know whether to fix the proxy or the key.

**Using a local model?** Point a preset at Ollama (`http://localhost:11434/v1`) or any on-prem OpenAI-compatible gateway and nothing about your files ever leaves the machine except the requests the app already makes to Microsoft Graph.

## 2. Chat

The chat view supports:

- **Streaming output** — tokens arrive progressively; a **Stop** button cancels the upstream request while keeping what was already generated.
- **Model selector** — every model from every provider is listed, default marked; you can switch mid-conversation.
- **Multi-turn conversations** — history is persisted locally in SQLite (`chat_history.db`); reopen past conversations from the conversation list.
- **Inline errors + retry** — failures render inside the conversation (no modal popups) with a retry button.
- **Reasoning models** — chain-of-thought streams are rendered as a collapsible, muted "thinking" block.

## 3. How answers are grounded in your files

Before each question the app automatically builds cloud context:

1. Your question is split into keywords and searched **in parallel across all logged-in accounts** (and, when the [Drive Catalog](Drive-Catalog-Sitemap) already knows relevant folders, across those SharePoint libraries too).
2. Top matching files are gathered; for the first few small text / Office / PDF files, the app **extracts an excerpt of the actual content** so the model can answer about what's *inside* the documents.
3. The context files are rendered as **citation chips** under the answer — click one to open the file preview.
4. Folders that turned out to be relevant are written back to the [Drive Catalog](Drive-Catalog-Sitemap), so the next similar question finds them even faster.

The system prompt (held by the app, not spoofable from the chat box) enforces four rules on the model:

1. Answer from the user's cloud files first, and say which files the answer came from.
2. If the needed information is not in the cloud files or the conversation, the model must **ask you before falling back to general knowledge** — and must label such answers as *not based on cloud files*.
3. Never invent file names, paths, or contents.
4. Answer in the user's language.

## 4. Privacy, in plain words

- **What is sent to the model provider:** the conversation text, file names/paths of matched files, excerpts of the few files it read, and (if enabled) your [AI memories](AI-Memory).
- **What is not sent:** your Microsoft credentials or access tokens — the app talks to Microsoft Graph and to the model provider separately.
- The chat entry point always shows a notice that conversation and selected file content are sent to the selected model provider. Choose a local Ollama model if you want the AI step to stay fully offline.
- Chat history, memories, and the catalog live only on this machine.

## See also

- [[AI-Memory]] — the assistant's long-term memory of your preferences
- [[Drive-Catalog-Sitemap]] — how the app learns where your files live across sites
- [[Getting-Started-Guide]] — first-run setup
