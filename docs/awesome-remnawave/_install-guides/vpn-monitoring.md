### Key Features

- **Locations and exits** — two Xray Checker instances connect through every subscription entry and download a file through it, so a location that connects but passes no traffic is caught too
- **Quiet alerts** — a Telegram message only after several failures in a row; related failures are merged, and a mass outage is one message
- **Daily summary** — four image cards: overall state, locations by entry, failures by hour, latency
- **Optional checks** — cabinet and any URL (also through a chosen location), YouTube ads and throttling, selfsteal domain and certificate, subscription behind a CDN; with a host install instead of Docker, also node traffic quotas, clients cut off by DPI and conntrack
- **External watchdog** — a small script for another server that reports when the monitoring server, the panel or the bot's webhook is down
- **No open ports, no access to `docker.sock`**

Alerts and cards are in Russian.

### Installation

Requirements: Docker with the Compose plugin on a server that is not one of your exits, a Telegram bot, and a separate Remnawave user for monitoring.

```bash
git clone https://github.com/haku4130/vpn-monitoring.git
cd vpn-monitoring
cp .env.example .env
cp config.example.json config.json
nano .env   # BOT_TOKEN, CHAT_ID, SUBSCRIPTION_URL
docker compose up -d --build
```

A minute later, send yourself a summary with live data:

```bash
docker compose exec alerter sh -c 'python alerter.py --test-summary "$CHAT_ID"'
```

Optional checks, the watchdog and troubleshooting are described in the [installation guide](https://github.com/haku4130/vpn-monitoring/blob/main/docs/INSTALL.md).
