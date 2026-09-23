## 4: Configuration

You can find the full configuration in [`config.yaml.example`](https://github.com/andatoshiki/omni/blob/master/config.yaml.example) at the root of this project.

### 4.1: Minimal configuration

This example enables one DeepSeek model and one private Telegram user:

```yaml
providers:
  - name: deepseek
    type: deepseek
    enabled: true
    api_key: "replace-with-provider-key"
    api_base: ""
    models:
      - name: deepseek-chat
        max_context_tokens: 65536
        input_price: 0.27
        output_price: 1.10

database:
  backend: "sqlite"
  sqlite:
    path: "omni.db"

global:
  initial_prompt: >-
    You are a helpful assistant. Use Telegram-compatible Markdown when
    formatting improves readability. Do not use LaTeX formatting.
  temperature: 1.3
  max_reply_tokens: 2048
  max_context_tokens: 8192
  history_size: 4
  sender_context: "groups"

telegram:
  bot_token: "replace-with-telegram-token"
  allowed_user_ids:
    - 123456789
  admin_user_ids: []
  allowed_group_ids: []
```

The parser rejects unknown fields, additional YAML documents, missing required values, duplicate provider names, and invalid numeric limits. This strict behavior catches obsolete options such as `groups` and `chat_command` during startup.

### 4.2: Provider configuration

Each item under `providers` defines one independently named backend.

| Field | Required | Meaning |
| --- | --- | --- |
| `name` | Yes | Unique provider name displayed in model selection |
| `type` | Recommended | `anthropic`, `bedrock`, `azure`, `cloudflare`, `cohere`, `deepseek`, `google`, `groq`, `huggingface`, `mistral`, `ollama`, `openai`, `perplexity`, `together`, `xai`, or `custom` |
| `enabled` | No | Enables the provider; defaults to `true` when omitted |
| `api_key` | Yes when enabled | Credential sent to the provider |
| `api_base` | No | Base endpoint; an empty value uses the type's default |
| `aws_region` | No | AWS Region for Bedrock (e.g. `us-east-1`); if omitted, falls back to environment |
| `aws_access_key` | No | AWS Access Key for Bedrock; if omitted, falls back to environment/IAM |
| `aws_secret_key` | No | AWS Secret Key for Bedrock; if omitted, falls back to environment/IAM |
| `api_version` | No | Azure OpenAI API version (e.g. `2024-02-15-preview`) |
| `cloudflare_account_id` | No | Cloudflare account ID for Workers AI |
| `timeout` | No | Per-provider HTTP timeout for connection and time-to-first-byte (e.g. `30s`, `1m`); defaults to no timeout |
| `models` | Yes when enabled | Models available through chat and `/model` |

If `type` is omitted, a provider named `anthropic`, `azure`, `bedrock`, `cloudflare`, `cohere`, `deepseek`, `google`, `groq`, `huggingface`, `mistral`, `ollama`, `openai`, `perplexity`, `together`, or `xai` inherits the matching type. Every other provider name defaults to `custom`.

Default base endpoints are:

| Provider type | Default base endpoint |
| --- | --- |
| `anthropic` | `https://api.anthropic.com` |
| `azure` | `https://%s.openai.azure.com` (formatted with `api_base` value) |
| `bedrock` | *(Uses AWS SDK regional endpoint)* |
| `cloudflare` | `https://api.cloudflare.com/client/v4/accounts/%s/ai/run` |
| `cohere` | `https://api.cohere.com` |
| `deepseek` | `https://api.deepseek.com` |
| `google` | `https://generativelanguage.googleapis.com/v1beta/openai/` |
| `groq` | `https://api.groq.com/openai/v1` |
| `huggingface` | `https://api-inference.huggingface.co/v1` |
| `mistral` | `https://api.mistral.ai/v1` |
| `ollama` | `http://localhost:11434/v1` |
| `openai` | `https://api.openai.com/v1` |
| `perplexity` | `https://api.perplexity.ai` |
| `together` | `https://api.together.xyz/v1` |
| `xai` | `https://api.x.ai/v1` |
| `custom` | `https://api.openai.com/v1` |

Disabled providers remain in the YAML file but are not loaded into the runtime registry or model menu. At least one provider must be enabled.

Anthropic uses its native Messages API and requires an Anthropic Console API key; it does not require a sign-in proxy. Its temperature range is `0` to `1`. When the global `global.temperature` is above `1`, every enabled Anthropic model must set a valid model-level `temperature` override or configuration validation will stop startup.

```yaml
- name: anthropic
  type: anthropic
  api_key: "replace-with-anthropic-api-key"
  models:
    - name: claude-sonnet-4-6
      temperature: 0.7
```

Azure OpenAI uses a resource-name as `api_base` and requires an `api_version`:

```yaml
- name: azure
  type: azure
  api_key: "your-azure-key"
  api_base: "my-resource-name"
  api_version: "2024-02-15-preview"
  models:
    - name: my-gpt-4-deployment
```

Cloudflare Workers AI requires a `cloudflare_account_id`:

```yaml
- name: cloudflare
  type: cloudflare
  api_key: "your-cf-api-token"
  cloudflare_account_id: "your-account-id"
  models:
    - name: "@cf/meta/llama-3-8b-instruct"
```

Cohere uses its native v2 API through the official Go SDK:

```yaml
- name: cohere
  type: cohere
  api_key: "your-cohere-key"
  models:
    - name: command-r-plus-08-2024
```

Hugging Face uses an OpenAI-compatible adapter:

```yaml
- name: huggingface
  type: huggingface
  api_key: "your-hf-token"
  models:
    - name: meta-llama/Llama-3.1-8B-Instruct
```

### 4.3: Model configuration

Each enabled provider must expose at least one model.

| Field | Required | Meaning |
| --- | --- | --- |
| `name` | Yes | Model identifier sent to the provider API |
| `input_price` | No | USD per one million prompt tokens |
| `output_price` | No | USD per one million completion tokens |
| `max_reply_tokens` | No | Model-specific reply limit; `0` inherits the global limit |
| `max_context_tokens` | No | Model-specific context limit; `0` inherits the global limit |
| `temperature` | No | Model-specific override; `0` to `2` generally and `0` to `1` for Anthropic |
| `thinking` | No | Provider-neutral reasoning controls described below |

The first model of the first enabled provider is the default. A selection made through `/model` is persisted per Telegram chat.

Pricing values are informational. Omni uses them for `/usage` estimates and does not perform billing.

#### 4.3.1: Thinking and reasoning controls

Add an optional `thinking` block to a model when you want to control its reasoning mode or depth:

```yaml
models:
  - name: deepseek-reasoner
    thinking:
      mode: enabled
      effort: high
```

The available fields are:

| Field | Values | Behavior |
| --- | --- | --- |
| `mode` | `auto`, `enabled`, `disabled` | Uses the provider default, explicitly enables reasoning, or explicitly disables it |
| `effort` | `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max` | Provider-specific reasoning depth; not every provider accepts every level |
| `budget_tokens` | `-1`, `0`, or a positive integer | Provider-specific reasoning-token budget; positive values must be lower than the model's effective `max_reply_tokens` |

`effort` and `budget_tokens` are mutually exclusive. Omitting the entire block preserves the provider's existing generation controls, while Omni still displays reasoning text or summaries that the provider exposes during ordinary interactive chat. Invalid or unsupported combinations stop configuration loading instead of being silently ignored.

Provider behavior differs:

| Provider | Supported configuration and preview behavior |
| --- | --- |
| DeepSeek | Supports `mode` and `effort`; `budget_tokens` is rejected. `minimal`/`low` map to `low`, `medium`/`high`/`xhigh` map to `high`, and `max` remains `max`. Streams provider `reasoning_content`. |
| OpenAI | Chat Completions supports `reasoning_effort` but does not expose contentful reasoning summaries. Users see the neutral expandable thinking callout until answer text arrives. Active reasoning uses `max_completion_tokens` and omits temperature. |
| Other OpenAI-compatible providers | Support the portable effort field when their endpoint implements `reasoning_effort`; exact model capability errors remain provider errors. `budget_tokens` is rejected. |
| Anthropic | `mode: auto` uses adaptive thinking and may combine with `low`, `medium`, `high`, `xhigh`, or `max` effort. `mode: enabled` uses manual thinking and requires `budget_tokens` of at least `1024`. Thinking summaries are streamed; active thinking omits temperature. |
| Google Gemini | Gemini 2.5 models use `budget_tokens`; Gemini 3 models use `minimal`, `low`, `medium`, or `high` effort. Gemini 3 does not accept `mode: disabled`. Omni requests and displays Gemini thought summaries. |
| Amazon Bedrock | Configured thinking controls are currently limited to Claude model IDs and follow the Anthropic rules. Reasoning preview availability remains model-dependent. |
| Cloudflare and Cohere | Explicit `thinking` blocks are rejected because their current Omni adapters do not expose portable reasoning controls. |

Examples:

```yaml
# Anthropic adaptive thinking
- name: claude-sonnet-4-6
  temperature: 0.7
  thinking:
    mode: auto
    effort: high

# Anthropic manual thinking
- name: claude-sonnet-4-6
  max_reply_tokens: 8192
  temperature: 0.7
  thinking:
    mode: enabled
    budget_tokens: 4096

# Gemini 2.5 token budget
- name: gemini-2.5-flash
  thinking:
    mode: auto
    budget_tokens: 1024

# Gemini 3 effort level
- name: gemini-3-flash-preview
  thinking:
    mode: enabled
    effort: high
```

Thinking text is not a uniform artifact across APIs. DeepSeek exposes a reasoning stream, Anthropic and Gemini expose provider-generated summaries, and Bedrock behavior depends on the selected model. Omni only displays text explicitly returned by the configured provider; it does not manufacture a reasoning transcript.

### 4.4: Global configuration

| Field | Default | Validation and behavior |
| --- | --- | --- |
| `initial_prompt` | Empty | System message prepended to every model request |
| `summary_prompt` | Concise overview and bullet prompt | Instruction used by `/summary`; blank values use the built-in default |
| `temperature` | `1.3` | Must be between `0` and `2` |
| `max_reply_tokens` | `2048` | Must be greater than `0` |
| `max_context_tokens` | `8192` | Must be greater than `max_reply_tokens` |
| `history_size` | `4` | Maximum persisted history message entries; must be greater than `0` |
| `sender_context` | `"groups"` | Controls identity labels: `"groups"` (group chats only), `"all"`, or `"off"` |
| `session_timeout` | `"15m"` | Duration after which an idle session is automatically closed (e.g. `"10m"`, `"1h"`) |
| `max_sessions_displayed` | `10` | Maximum number of sessions shown per page in the `/conversation` menu |
| `title_model` | Empty | Dedicated fast model for background session title generation (e.g. `"gemini-2.5-flash"`); falls back to the current chat model when blank |
| `summary_prompt` | Built-in default | Custom prompt template for the `/summary` command; the default asks for a concise summary of recent messages |

Before a request is sent, Omni reserves `max_reply_tokens` inside the active context limit. It keeps the newest history entries that fit and drops older entries from the request. A model-level `max_context_tokens` overrides the global value for that model.

### 4.5: Database configuration

Omni uses a discriminated union pattern for database configurations. The `database.backend` field chooses which storage backend to load: `"sqlite"`, `"mysql"`, `"postgres"`, or `"mongodb"`.

```yaml
database:
  backend: "sqlite" # "sqlite", "mysql", "postgres", or "mongodb"

  sqlite:
    path: "omni.db" # Required if backend is sqlite

  mysql:
    host: "127.0.0.1" # Required if backend is mysql
    port: 3306        # Required if backend is mysql
    user: "omni_user" # Required if backend is mysql
    password: "supersecretpassword"
    db_name: "omni"   # Required if backend is mysql

  postgres:
    host: "127.0.0.1" # Required if backend is postgres
    port: 5432         # Required if backend is postgres
    user: "omni_user"  # Required if backend is postgres
    password: "supersecretpassword"
    db_name: "omni"    # Required if backend is postgres
    sslmode: "require" # Optional: "disable", "require", "verify-ca", "verify-full"

  mongodb:
    uri: "mongodb://omni_user:password@127.0.0.1:27017/?authSource=admin"
    db_name: "omni"
```

For SQLite (`database.sqlite.path`), a relative path is resolved from the directory containing the loaded YAML file. The parent directory must already exist and be writable by the bot process.

MySQL, PostgreSQL, and MongoDB connections are established at startup. Omni creates the required SQL tables or MongoDB collections and indexes automatically. All four backends implement the same `storage.Store` interface, so backend selection does not change bot behavior.

For MongoDB, `database.mongodb.uri` accepts both `mongodb://` and `mongodb+srv://` connection strings, including replica-set, authentication, and TLS options. `database.mongodb.db_name` is the database in which Omni creates its collections and is required separately; omit the database path from the URI to keep that selection unambiguous. Treat the URI as a secret when it contains credentials.

> **Breaking Change:** Previous versions used `database.path` at the root of the database object. It is now properly scoped under `database.sqlite.path` via the `backend` selector.

### 4.6: Telegram access configuration

| Field | Meaning |
| --- | --- |
| `bot_token` | Telegram Bot API token |
| `allowed_user_ids` | Users allowed to interact in private chats |
| `admin_user_ids` | Startup-notification recipients who are also automatically allowed private users |
| `allowed_group_ids` | Numeric group or supergroup chat IDs allowed to use the bot |

Example:

```yaml
telegram:
  bot_token: "replace-with-telegram-token"
  allowed_user_ids:
    - 123456789
  admin_user_ids:
    - 987654321
  allowed_group_ids:
    - -1001234567890
```

Group authorization applies to the entire chat. Any member whose message reaches the bot can interact inside an allowed group. Per-user authorization is enforced for private messages, not for individual members of an allowed group.

### 4.7: Finding Telegram IDs

Send a message to the bot and inspect its structured logs. Incoming message metadata includes `chat_id`, `user_id`, message size, and chat type. Prompt and response bodies are excluded from routine logs.

For a group ID while privacy mode is enabled:

1. Add the bot to the group.
2. Send a command or a message beginning with the bot's username.
3. Find the negative `chat_id` in the log output.
4. Add that value to `telegram.allowed_group_ids`.
5. Restart Omni to reload the configuration.
