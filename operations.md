## 10: Operations

### 10.1: File placement

For a simple deployment, keep the executable and default configuration together:

```text
/opt/omni/
├── omni
├── config.yaml
└── data/
    └── omni.db
```

Set `database.sqlite.path` to `data/omni.db`, ensure `data/` exists, and grant the service account write access to the database directory.

### 10.2: Service example

A minimal systemd unit can run the bot under a dedicated account:

```ini
[Unit]
Description=Omni Telegram AI bot
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=omni
Group=omni
WorkingDirectory=/opt/omni
ExecStart=/opt/omni/omni --config /opt/omni/config.yaml
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

After creating the unit:

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now omni
sudo systemctl status omni
```

### 10.3: Backup guidance

- **SQLite:** Stop the bot or use a SQLite-aware backup method (`.backup` or `VACUUM INTO`) before copying an active database.
- **MySQL / PostgreSQL:** Use the database server's native backup tooling (`mysqldump`, `pg_dump`) or your cloud provider's managed backup feature.
- **MongoDB:** Use `mongodump`, filesystem or volume snapshots, or your managed provider's backup feature.
- Protect backups because conversation history may contain sensitive content.
- Back up `config.yaml` through a secret-management system, not source control.
- Test database and configuration restoration before relying on a backup procedure.
