# Omni

> A self-hosted Telegram AI assistant with multiple providers, persistent chat memory, streaming replies, image prompts, usage accounting, and native group mentions.

## 1: Overview

### 1.1: What Omni does

Omni connects a Telegram bot to Anthropic, Azure OpenAI, Cloudflare Workers AI, Cohere, DeepSeek, Google, Hugging Face, OpenAI, or another OpenAI-compatible chat completion API. It keeps each Telegram chat isolated in named sessions, remembers recent conversation history, streams model output back into Telegram, and stores operational state in SQLite, MySQL, PostgreSQL, or MongoDB.

Private conversations work like a normal direct message. In an allowed group, users start a message with the bot's username, such as `@your_bot_username Explain this code`, or reply to one of the bot's messages. Omni removes its own username before sending the prompt to the selected model.

### 1.2: Main features

- **Multiple AI providers:** Configure Amazon Bedrock, Anthropic, Azure OpenAI, Cloudflare Workers AI, Cohere, DeepSeek, Google, Groq, Hugging Face, Mistral, Ollama, OpenAI, Perplexity, Together AI, xAI (Grok), and custom OpenAI-compatible endpoints at the same time.
- **Conversation sessions:** Manage multiple isolated chat threads per Telegram conversation with automatic background title generation, configurable session timeouts, and an interactive inline-keyboard browser to switch between past contexts.
- **Reliable sender attribution:** Transparently resolves Telegram sender identities and `@mentions` in group chats to help the AI model distinguish between different participants.
- **Multimodal media:** Natively process images, audio, video, and voice notes (via Google Gemini) directly from Telegram.
- **Document analysis:** Read and analyze text from PDF, DOCX, XLSX, and source code files sent as attachments.
- **Per-model temperature:** Override the global temperature setting independently for each model in configuration.
- **Group media extraction:** Reply to an existing photo, audio, or video message with `@botname` in a group chat to instantly process it.
- **Unsupported-media protection:** Reject audio and video requests when the selected adapter cannot send that media instead of silently discarding attachments.
- **Per-chat model selection:** Use a two-column inline Telegram keyboard to choose a provider and model for each chat.
- **Streaming responses:** Receive an immediate live preview while the model connects and generates, followed by the complete response with dedicated error recovery and configurable HTTP timeouts per provider.
- **Reasoning previews:** Private chats use Telegram animated rich drafts, while groups and topics use expandable thinking callouts. Provider-exposed reasoning is replaced by the answer as soon as answer text begins.
- **Persistent memory:** Store bounded conversation history in SQLite, MySQL, PostgreSQL, or MongoDB and restore it after a restart.
- **Context management:** Estimate tokens, reserve reply space, and drop the oldest history when the request approaches a model's context limit.
- **Usage tracking:** Record prompt, completion, and total token counts per user and chat.
- **Cost estimates:** Calculate approximate input and output costs from configured per-million-token prices.
- **Group privacy support:** Trigger the bot with a leading `@mention` while Telegram privacy mode remains enabled.
- **Access control:** Allow specific private users, administrators, and numeric group chat IDs.
- **Telegram-safe formatting:** Convert model Markdown to sanitized Telegram HTML and fall back to plain text when necessary.
- **Privacy-conscious logs:** Record identifiers and message size metrics without routinely logging prompt or response bodies.
- **Self-updating binary:** Run `omni update` to download and atomically replace the current binary from the latest GitHub release with checksum verification.
- **Container deployment:** Prebuilt Docker image published to GitHub Container Registry on every tagged release.
- **Context summarization:** Use `/summary` to generate a concise AI summary of recent conversation history on demand.

### 1.3: Supported interaction model

| Context | How to start an AI request |
| --- | --- |
| Allowed private chat | Send text or a photo directly |
| Allowed group | Start text or a photo caption with `@your_bot_username` |
| Allowed group reply | Reply to a message previously sent by the bot |
| Command | Use one of the registered management commands |

The legacy `/chat` command is not supported. Direct messages and native group mentions are the intended chat interface.
