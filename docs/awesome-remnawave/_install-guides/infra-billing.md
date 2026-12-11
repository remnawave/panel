### Key Features

- **35+ providers with API sync** — Timeweb Cloud, Hetzner Cloud, Hostkey, netcup, HostBill, ISPsystem BILLmanager, Selectel, 4VPS.SU, Netlen, Beget Cloud, Porkbun, Spaceship, Vultr, Linode, Aeza, VDSina, RUVDS, Cloudflare, StormWall, NetAngels, Yandex Cloud, Double Servers, OpenRouter, HostUp, HostVDS / CloudCore, DataPacket, Tube-Hosting, Gcore, NodeHost, ishosting, Akenai, AWS, Google Cloud, Cloud.ru, VK Cloud, plus manual entries for providers without an API
- **Several accounts per provider** — each with its own credentials, balance, sync status and optional SOCKS5 proxy
- **Automated syncing** — on a schedule or on demand: balances, account currency, servers and services, billing dates, daily balance snapshots
- **Payment imports** — top-ups, charges, paid invoices or usage, depending on what the provider API exposes; manual entries via the payments journal
- **Analytics & forecasting** — monthly/yearly spend, breakdowns by provider, project, country, type and currency, upcoming charges with balance coverage, and balance runway
- **Projects** — group services (e.g. panel vs. nodes) and see spend per project
- **Multi-currency** — amounts kept in their own currency and converted to a base one (Central Bank of Russia rates or manual)
- **Telegram alerts** — low balance, upcoming charges and sync errors, optionally through a SOCKS5 proxy
- **REST API and MCP server** — API tokens (read-only or full) for scripts and for any MCP client at `/api/mcp`
- **Secure by design** — sign in with a password, passkey (WebAuthn) or Telegram; provider tokens encrypted with AES-256-GCM
- **English and Russian UI**, light and dark themes

### Installation (production)

Requirements: Docker + the Docker Compose plugin, a domain, and a reverse proxy with TLS in front (login does not work without HTTPS — the session cookie is `Secure`). The image is pulled from GHCR (`ghcr.io/mishkatik/infra-billing`).

```bash
# 1. Directory
mkdir -p /opt/infra-billing && cd /opt/infra-billing

# 2. Download the prod compose file and the example config into .env
curl -fsSL -o docker-compose.yml https://raw.githubusercontent.com/mishkatik/infra-billing/main/docker-compose-prod.yml
curl -fsSL -o .env https://raw.githubusercontent.com/mishkatik/infra-billing/main/.env.example

# 3. Generate the encryption key (GNU sed; '#' separator because base64 can contain '/')
sed -i "s#^ENCRYPTION_KEY=.*#ENCRYPTION_KEY=$(openssl rand -base64 32)#" .env

# 4. Database password — the same value in POSTGRES_PASSWORD and in DATABASE_URL
pw=$(openssl rand -hex 24) && sed -i "s/^POSTGRES_PASSWORD=.*/POSTGRES_PASSWORD=$pw/" .env && sed -i "s|^\(DATABASE_URL=\"postgresql://infra:\)[^\@]*\(@.*\)|\1$pw\2|" .env

# 5. Start (migrations run on startup)
docker compose up -d && docker compose logs -f
```

On first open the panel shows a registration screen — create the owner account (login + password; a passkey or Telegram sign-in can be added later in Settings → Sign-in). Complete the setup right after deploying and do not expose the panel before that: the registration screen is open until the owner exists. The panel comes up on `127.0.0.1:8080`; put a reverse proxy with TLS in front of it.

### Reverse proxy + TLS (required)

The container only listens on `127.0.0.1:8080`, so it is not exposed directly. Put a reverse proxy in front that terminates TLS. **Login will not work without HTTPS** (the session cookie is marked `Secure`).

[Caddy](https://caddyserver.com) example (issues the certificate automatically):

```caddy
billing.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

If your proxy limits upstream response time, raise it to at least 120s: a manual sync of all providers can take up to ~2 minutes (in nginx that is `proxy_read_timeout`, 60s by default).

### Updating

Database migrations run when the new image starts and are not rolled back, so take a dump first:

```bash
cd /opt/infra-billing && mkdir -p backups
docker compose exec -T infra-billing-db sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' > backups/infra_billing-$(date +%Y%m%d-%H%M).dump
```

Provider tokens in the dump are encrypted with `ENCRYPTION_KEY` from `.env`, so keep `.env` together with the dumps. Then update:

```bash
cd /opt/infra-billing && docker compose pull && docker compose down && docker compose up -d && docker compose logs -f
```

Rollback, PostgreSQL 17 → 18 upgrade, password recovery and per-provider credential instructions are in the [project README](https://github.com/mishkatik/infra-billing#readme).
