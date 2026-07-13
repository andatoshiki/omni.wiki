## 12: Security

### 12.1: Credential handling

- Keep Telegram and provider tokens out of source control, logs, screenshots, and support messages.
- Store `config.yaml` with restrictive permissions such as `0600`.
- Rotate a token immediately if it is exposed.
- Use a dedicated service account with access only to required files and directories.

### 12.2: Access boundaries

- Private chats are authorized by Telegram user ID.
- Group chats are authorized by numeric chat ID and then shared by all members whose updates reach the bot.
- Administrators currently receive startup notifications and inherit private-user access.
- `/export` requires the sender to be explicitly listed under `allowed_user_ids` or `admin_user_ids`; group allowlisting alone is insufficient.
- Other management commands are not restricted to administrators.

### 12.3: Stored and logged data

The configured database backend stores session metadata, conversation history, model choices, and token usage. Routine structured logs omit prompt and response bodies but include identifiers, usernames, sizes, model names, timing, and token metrics.

Review storage, log retention, group membership, and export access according to the sensitivity of the conversations handled by your deployment.
