## 11: Troubleshooting

### 11.1: Configuration file not found

The default path is `config.yaml` beside the executable. If the file lives elsewhere, pass `--config` with an absolute path.

### 11.2: Unknown YAML field

Omni intentionally rejects obsolete or misspelled keys. Remove legacy `groups` and `chat_command` sections. Configure groups only through `telegram.allowed_group_ids`.

### 11.3: Bot ignores a private message

- Confirm the sender's numeric ID is in `allowed_user_ids` or `admin_user_ids`.
- Restart the process after changing YAML.
- Inspect the warning log for `user not allowed`.

### 11.4: Bot ignores a group message

- Confirm the negative chat ID is in `allowed_group_ids`.
- Start the message with the exact bot username or reply to a bot message.
- Keep Telegram privacy mode behavior in mind: ordinary unmentioned group messages may never reach the process.
- Inspect the warning log for `group not allowed`.

### 11.5: Provider request fails

- Confirm the provider is enabled and has a non-empty API key.
- Verify `api_base` matches the provider's expected root endpoint.
- Confirm the configured model name exists for that account and endpoint.
- Check whether a custom provider supports streaming chat completions and usage metadata.

### 11.6: Prompt exceeds the context budget

Increase the applicable `max_context_tokens`, reduce `max_reply_tokens`, shorten the current prompt, or select a model with a larger configured context window. Omni can discard old history, but it cannot shrink the system prompt and current request below the reserved budget.

### 11.7: Database connection fails (MySQL / PostgreSQL / MongoDB)

- For MySQL and PostgreSQL, confirm the host, port, user, password, and `db_name` are correct.
- For PostgreSQL, set `sslmode` to `require` when connecting to a managed cloud instance; use `disable` for local development.
- For MongoDB, confirm `database.mongodb.uri` and `database.mongodb.db_name` are correct. Percent-encode reserved characters in URI credentials.
- Ensure the database server is reachable from the bot's network.
- For SQL backends, the database and user must already exist; Omni creates the tables automatically. MongoDB creates its database and collections on first use when the configured account has permission.

### 11.8: Session-related issues

- If sessions do not appear in `/conversation`, confirm the database backend is writable and the `sessions` table or collection was created during startup.
- If titles are blank, verify the `title_model` is a valid model name accessible to an enabled provider. Use `"provider_name / model_name"` syntax to disambiguate when multiple providers expose the same model name.
- If sessions close too quickly, increase `global.session_timeout` (e.g. `"1h"` or `"4h"`).

### 11.9: Image prompt fails

- Confirm the image is no larger than 20 MiB after Telegram download.
- Select a model that accepts image content parts.
- Verify that Telegram returned a downloadable image file.
- Add a short caption to make the desired image task explicit.

### 11.10: Thinking preview is missing or never shows details

- Native animated drafts are private-chat-only. Groups and topics use an expandable normal message instead.
- Some providers expose controls but no reasoning text. OpenAI Chat Completions therefore shows only the neutral `Thinking…` state before the answer.
- Confirm the model's `thinking` block uses a supported mode, effort, or budget. Omni rejects structurally invalid combinations during startup; exact model capability errors may still come from the provider.
- If a private rich draft request fails, Omni deliberately falls back to an ordinary editable message for that turn.
- A provider connection timeout remains a real request failure. The immediate preview makes the wait visible but does not extend the configured provider `timeout`.
