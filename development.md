## 9: Development

### 9.1: Test suite

Run every unit and integration-style package test:

```sh
go test ./...
```

The suite covers configuration validation, authorization helpers, mention parsing, token budgeting, UTF-8 message splitting, image prompt construction, provider behavior, multi-backend persistence, session management, self-update mechanics, safe error formatting, and Telegram HTML rendering.

### 9.2: Static checks

Run formatting and vet checks before submitting changes:

```sh
go fmt ./...
go vet ./...
```

`go fmt` rewrites Go source files, so run it only when the working tree contains changes you intend to format.

### 9.3: Focused package tests

```sh
go test ./internal/bot
go test ./internal/command
go test ./internal/config
go test ./internal/providers/...
go test ./internal/storage
go test ./internal/telegramhtml
go test ./internal/update
```
