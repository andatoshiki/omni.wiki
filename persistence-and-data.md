## 6: Persistence and data

### 6.1: Database tables

Omni creates its schema automatically when the database opens on every supported backend.

| Table | Stored data |
| --- | --- |
| `sessions` | Active and archived conversation sessions with auto-generated titles and timestamps |
| `conversations` | Bounded JSON conversation history per session |
| `user_context` | Optional context data per chat |
| `token_usage` | Request-level prompt, completion, and total token counts per user and chat |
| `chat_models` | Persisted provider and model selection per chat |

Legacy `conversations` rows are automatically migrated into the `sessions` table when the database is first opened with a newer Omni version. The migration preserves existing history and creates a default session without data loss.

Conversation turns for the same session are serialized so concurrent updates cannot interleave their saved histories.

Live reasoning previews are ephemeral Telegram presentation state. Omni stores only the final assistant answer in conversation history and summary transcripts; provider reasoning text is not written to the database or included in `/export`.

### 6.2: Memory export

The `/export` command writes `memory_export.json` in the process working directory with file mode `0600`. The export includes each known chat ID, stored messages, and optional context.

The database and export are not encrypted by Omni. Protect them with operating-system permissions, encrypted storage, and an appropriate backup policy.

### 6.3: Ignored runtime files

The repository ignores common local runtime artifacts, including:

- `config.yaml`
- `omni`
- `omni.db` and database sidecar files (SQLite)
- Databases under `data/`
- `memory_export.json`
