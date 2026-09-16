## 5: Telegram usage

### 5.1: Private chats

An allowed user can send ordinary text directly:

```text
Summarize the differences between TCP and UDP.
```

No chat command or username prefix is required in a private conversation.

### 5.2: Group chats

In an allowed group, place the bot username first:

```text
@your_bot_username Summarize the last decision in this thread.
```

The username match is case-insensitive. Omni removes the matched mention and surrounding whitespace before calling the model. A longer, different username is not treated as a match.

When `sender_context` is enabled (the default for groups), Omni will automatically prepend `[telegram speaker: Name]` labels to user messages and format replies to preserve the flow of multi-user conversations.

Users can also reply directly to a message from the bot. The replied-to text is included as assistant context for the new request.

### 5.3: Photo prompts

Omni downloads the largest available Telegram photo variant and sends it as an image content part to the selected model.

- The maximum downloaded image size is 20 MiB.
- The detected media type must begin with `image/`.
- A photo without a caption receives the default prompt `What is in this image?`.
- In groups, start the photo caption with `@your_bot_username` unless the photo is sent as a reply to the bot.
- The selected provider and model must support the supplied multimodal request format.
- Anthropic accepts JPEG, PNG, GIF, and WebP photos through its native Messages API. Audio and video remain unsupported and are rejected before a request is sent.

Only a textual placeholder and optional caption are stored in conversation history; raw image bytes are not persisted in SQLite.

### 5.4: Document parsing

Omni extracts text from document attachments natively and adds it to the prompt context. Supported formats include PDF, DOCX, XLSX, and standard text or code files (e.g., `.go`, `.py`, `.md`).

- The maximum downloaded document size is 20 MiB.
- In groups, start the document caption with `@your_bot_username` or reply to the bot.
- The raw document is not saved to disk; text extraction happens entirely in memory.

### 5.5: Commands

| Command | Behavior |
| --- | --- |
| `/model` | Open an inline keyboard and persist the selected provider and model for the chat |
| `/ping` | Check the bot's network latency |
| `/version` | Display build and Go runtime information |
| `/clear` | Delete the current session's persisted and in-memory conversation history |
| `/new` | Start a fresh conversation session with a clean history |
| `/conversation` | Browse, switch to, or delete previously saved conversation sessions |
| `/summary` | Summarize the last N messages (default 20, max 100) using the current AI model |
| `/usage` | Show this user's token totals in the current chat and estimate cost when pricing is configured |
| `/setprompt` | Set a custom system prompt for the current chat |
| `/clearprompt` | Restore the configured default system prompt |
| `/export` | Export all stored conversations; restricted to explicitly allowed users and administrators |
| `/summary [count]` | Summarize the newest stored messages; defaults to `20` and caps values above `100` |
| `/help` | Display the command summary |
| `/start` | Display the welcome message in a private chat |

The router also recognizes `!` as a command prefix. Telegram privacy mode may not deliver `!` commands from groups, so `/` is the reliable prefix there.

`/export` exports all stored chats, not only the current chat. The sender must be listed under `telegram.allowed_user_ids` or `telegram.admin_user_ids`, including when invoking the command from an allowed group.

### 5.6: Conversation sessions

Omni organizes conversation history into named sessions. Each private chat or group can have multiple independent sessions, each with its own bounded history and AI-generated title.

- A new Telegram chat automatically creates an initial session.
- Use `/new` to start a fresh session with a separate context window. The previous session is saved and can be resumed later.
- Use `/conversation` to browse the session list, switch to an earlier session, or delete unwanted sessions. The inline keyboard shows AI-generated titles and timestamps.
- Sessions that are idle beyond `global.session_timeout` are automatically closed. The next message in the chat starts a new session.
- Session titles are generated in the background by a dedicated lightweight model (`global.title_model`) when specified, or by the currently selected model as a fallback.
- The number of sessions shown per page in the browser is controlled by `global.max_sessions_displayed`.

Sessions are stored in the database alongside conversation history using the same logical model in SQLite, MySQL, PostgreSQL, and MongoDB. Changing an existing deployment to another backend requires migrating its stored data separately.

`/summary` excludes the conversation system prompt and Telegram speaker identity metadata. It can only summarize entries retained by `global.history_size`; when fewer than the requested count are stored, it summarizes all available entries.

### 5.7: Streaming and long replies

Omni acknowledges an ordinary AI request before opening the provider stream, so a slow connection or long time-to-first-token does not leave the chat silent.

In a private chat, Omni uses Telegram's animated rich-message draft:

1. A native `Thinking…` draft appears immediately.
2. Provider-exposed reasoning text or summaries update inside the animation.
3. The draft is refreshed every 15 seconds so it remains visible during silent provider periods.
4. The first non-whitespace answer token replaces the thinking block in the same draft.
5. The completed answer is persisted as a rich message, replacing the ephemeral draft.

If Telegram rejects rich drafts for a turn, Omni falls back to an ordinary editable preview without stopping model generation.

Groups and forum topics use a normal reply with an expandable `Thinking…` block because Telegram restricts animated rich drafts to private chats. The same message is edited into the answer when answer text begins, preserving the original topic and reply relationship. Preview updates are rate-limited to approximately one second in private chats and three seconds in groups.

Only reasoning text explicitly returned by the provider can appear. OpenAI Chat Completions, for example, can accept an effort setting but does not provide a contentful reasoning stream, so its preview remains a neutral `Thinking…` animation until the answer begins. Anthropic and Gemini previews are provider-generated summaries rather than raw internal reasoning.

Responses longer than the preview budget are sent in UTF-8-safe chunks. Omni prefers paragraph, newline, and word boundaries when splitting text.

Reasoning previews are HTML-escaped and size-bounded. They are temporary display state and are not added to conversation history, summary transcripts, exports, final answer text, or routine logs. A provider failure before answer text replaces the preview with an error; a failure after answer streaming begins preserves the partial answer with an interruption notice.

### 5.8: Formatting behavior

Model output is rendered through a Telegram-safe HTML conversion layer. Raw HTML is sanitized, supported Markdown is converted, and malformed formatted sends fall back to plain text.

The example system prompt asks models for Telegram-compatible Markdown and discourages LaTeX because Telegram does not render mathematical notation natively.
