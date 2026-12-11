### Key Features

- **End-to-end encrypted team vault** — client-side XChaCha20-Poly1305 (libsodium) encryption with Argon2id key derivation and per-member X25519 keys; PostgreSQL 18 stores only ciphertext
- **Secrets & 2FA tools** — logins, API tokens, SSH keys, notes, custom secret fields, built-in TOTP 2FA with local QR scanning, CSV / Bitwarden / KeePass import, version history, and offline rescue CLI (`SVR1.*`)
- **Passkeys & closed team access** — single-password or WebAuthn Passkey (PRF) unlock, invite-only 24-hour registration links, key fingerprint verification, and vault key rotation when revoking a member
- **Remote zero-knowledge MCP server (`/api/mcp`)** — Streamable HTTP JSON-RPC 2.0 endpoint for Claude Code, Cursor, Codex, and T3 Code with `read` / `full` scoped tokens and single-use 60-second `env` injection tickets
- **Infra Billing integration** — live provider/service balance and charge indicators inside vault records, batch inventory import with preview, and direct server-to-server API key push/rotation without exposing secrets to LLMs

### Installation (production)

Requirements: Docker Engine with Compose v2, Node.js >= 22.12 (for initial `.env` generation), a domain, and an HTTPS reverse proxy (`APP_URL` must be an exact HTTPS origin — the app refuses plain HTTP in production). Pre-built `linux/amd64` images are published on GHCR (`ghcr.io/trillvertual/custodian-app`).

```bash
# 1. Download release v0.6.1 and verify SHA-256 checksums
mkdir -p /opt/custodian-download && cd /opt/custodian-download
curl -fsSLO https://github.com/trillvertual/custodian/releases/download/v0.6.1/custodian-0.6.1-source.tar.gz
curl -fsSLO https://github.com/trillvertual/custodian/releases/download/v0.6.1/SHA256SUMS
sha256sum --ignore-missing --check SHA256SUMS

# 2. Extract and generate .env (creates random DB password and SETUP_TOKEN with 0600 permissions)
tar -xzf custodian-0.6.1-source.tar.gz
cd custodian-0.6.1
npm ci
npm run configure -- --url https://vault.example.com
echo 'CUSTODIAN_IMAGE=ghcr.io/trillvertual/custodian-app:v0.6.1' >> .env

# 3. Pull and start (migrations run automatically on startup)
docker compose pull app db
docker compose up -d --no-build --wait --wait-timeout 180
```

Open your HTTPS domain, create the owner account using `SETUP_TOKEN` from `.env`, and store the generated rescue key outside the VPS.

### Reverse proxy + TLS (required)

The container binds only to `127.0.0.1:8080`, and PostgreSQL does not publish a host port. Put a TLS-terminating reverse proxy in front (**HTTPS is required** for `__Host-` session cookies and WebAuthn Passkeys).

[Caddy](https://caddyserver.com) example:

```caddy
vault.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:8080
}
```

### Backup & Updating

Always create a PostgreSQL backup (`pg_dump -Fc`) before upgrading, update `CUSTODIAN_IMAGE` in `.env` to the target release tag (or pinned digest from `release.json`), and restart the app container:

```bash
docker compose exec -T db pg_dump -U vault -d vault -Fc > "vault-backup.dump"
docker compose pull app
docker compose up -d --no-build --wait --wait-timeout 180
curl --fail http://127.0.0.1:8080/api/health
```

See the full [Operations Guide](https://github.com/trillvertual/custodian/blob/v0.6.1/docs/OPERATIONS.md) for backup rotation, rollback, and offline rescue instructions.
