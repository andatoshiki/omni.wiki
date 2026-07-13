## 8: CLI reference

### 8.1: Flags and subcommands

Omni accepts top-level flags before any subcommand:

```sh
omni --help            # Print usage information with OSC 8 hyperlinks
omni --version         # Print version, commit, build time, and Go runtime
omni --config /path/to/config.yaml  # Load a specific configuration file
omni -c /path/to/config.yaml        # Short form of --config
```

### 8.2: Self-update

The `update` subcommand downloads the latest GitHub release for the current platform and architecture, verifies its SHA-256 checksum, and atomically replaces the running binary:

```sh
omni update
```

The command exits with status 0 on success. On failure the original binary is left untouched. The update mechanism uses the GitHub Releases API and respects the repository's published checksum file.
