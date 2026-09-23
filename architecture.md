## 7: Architecture

### 7.1: Package layout

```text
.
├── main.go
├── config.yaml.example
├── internal
│   ├── bot
│   ├── command
│   ├── config
│   ├── logging
│   ├── providers
│   │   └── platforms
│   ├── storage
│   ├── telegramhtml
│   ├── update
│   └── version
├── Dockerfile
├── go.mod
└── go.sum
```

| Package | Responsibility |
| --- | --- |
| `internal/config` | Strict YAML loading, defaults, normalization, and validation |
| `internal/bot` | Telegram update routing, commands, callbacks, streaming, images, and message delivery |
| `internal/command` | Independent command handlers for every Telegram command with shared bot context |
| `internal/providers` | Enabled-provider registry, model resolution, and provider adapter boundary |
| `internal/providers/platforms` | Native adapters for Anthropic, Cohere, and Google plus OpenAI-compatible adapters for Azure, Cloudflare, DeepSeek, Groq, Hugging Face, Mistral, Ollama, OpenAI, Perplexity, Together, and xAI |
| `internal/storage` | Multi-backend database layer (SQLite, MySQL, PostgreSQL, MongoDB) with session management, conversation history, model preferences, exports, and usage records |
| `internal/telegramhtml` | Markdown rendering and sanitized Telegram HTML output |
| `internal/update` | Self-update mechanism that fetches the latest GitHub release, verifies checksums, and atomically replaces the running binary |
| `internal/version` | Build-time version, commit, and Go runtime information |
| `internal/logging` | Structured application logging and safe text metrics |

### 7.2: Startup flow

1. Parse CLI flags (`--help`, `--version`, `--config`, `omni update`).
2. Configure the structured logger.
3. Resolve and validate the YAML configuration.
4. Build the registry from enabled providers.
5. Open the configured database (SQLite, MySQL, PostgreSQL, or MongoDB) and initialize its schema or indexes.
6. Initialize the Telegram client.
7. Call Telegram `getMe` and store the bot username for mention matching.
8. Register the command menu.
9. Notify configured administrators that the bot started.
10. Poll for updates until the process context is cancelled.

### 7.3: Message flow

1. Ignore updates without a supported text or photo message.
2. Check the private-user or group-chat allowlist.
3. Route recognized management commands.
4. Strip a valid leading bot mention when present.
5. Accept direct private messages or replies targeting the bot.
6. Resolve the active session (create a new one if the previous session timed out).
7. Load the chat's selected model and recent session history.
8. Prepare text or image content and enforce the context budget.
9. Create the same expandable Telegram thinking callout before opening the provider stream in private chats and groups.
10. Normalize provider output into separate reasoning and answer deltas. Reasoning updates only the temporary preview; the first answer delta irreversibly replaces it.
11. Normalize outer answer whitespace while preserving internal formatting, then persist the final answer, bounded history, session metadata, and any returned token usage. Provider reasoning is not persisted.
12. Trigger asynchronous session title generation when needed.
