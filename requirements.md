## 2: Requirements

### 2.1: Software

- Go `1.26.4` or a compatible newer toolchain.
- Network access to Telegram and every enabled AI provider.

### 2.2: Accounts and credentials

- A Telegram bot token created with [BotFather](https://t.me/BotFather).
- An API key for at least one enabled AI provider.
- Numeric Telegram user and group IDs for access control.

### 2.3: Telegram privacy mode

Telegram privacy mode can remain enabled. In groups, Telegram normally delivers commands, replies addressed to the bot, and messages that explicitly mention the bot. Omni's leading-mention router is designed for that behavior.

For predictable routing, place the bot username at the beginning of the message:

```text
@your_bot_username What is 2 + 2?
```

A mention later in the message is intentionally ignored by Omni's chat router.
