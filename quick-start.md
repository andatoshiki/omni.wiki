## 3: Quick start

### 3.1: Prepare the configuration

From the repository root, copy the example and restrict access to the resulting file:

```sh
cp config.yaml.example config.yaml
chmod 600 config.yaml
```

Edit `config.yaml` and set at least these values:

- `providers[0].api_key`
- `telegram.bot_token`
- At least one ID under `telegram.allowed_user_ids`, `telegram.admin_user_ids`, or `telegram.allowed_group_ids`

Never commit `config.yaml`. It contains credentials and is ignored by the repository.

### 3.2: Build the bot

Download dependencies, run the test suite, and compile the binary:

```sh
go mod download
go test ./...
go build -o omni .
```

The default build creates `omni` in the repository root.

### 3.3: Run the bot

Place `config.yaml` beside the binary and start Omni:

```sh
./omni
```

Omni resolves the default configuration path relative to the executable, not the shell's current directory.

Use either flag to load a different configuration file:

```sh
./omni -c /absolute/path/to/config.yaml
./omni --config /absolute/path/to/config.yaml
```

The process handles `SIGINT` and `SIGTERM`, stops Telegram polling, and closes the database before exiting.

### 3.4: Docker installation

Each version tag publishes an image to GitHub Container Registry. Pull a published version:

```sh
docker pull ghcr.io/andatoshiki/omni:<version>
```

A release tag such as `v1.2.3` publishes the `1.2.3`, `1.2`, `1`, and `v1.2.3` image tags. Use a concrete version tag for predictable deployments.

Run Omni with bind-mounted configuration and data directories:

```sh
docker run -d \
  --name omni \
  -v /opt/omni/config.yaml:/app/config.yaml \
  -v /opt/omni/data:/app/data \
  ghcr.io/andatoshiki/omni:<version>
```

The image exposes no network ports. All communication is outbound to the Telegram Bot API and configured AI providers. Set `database.sqlite.path` to a path under `/app/data/` so the database persists across container restarts.

To build the image locally from the repository root:

```sh
docker build -t omni .
```
