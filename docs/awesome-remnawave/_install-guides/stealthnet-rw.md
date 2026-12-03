### Features

- **Bot, web cabinet and Mini App** – Clients buy and renew in the Telegram bot, in the web cabinet on your domain or in the Telegram Mini App. Sign-in with Telegram, e-mail, Google, Apple or Yandex. Clients see Russian or English.
- **Remnawave** – A subscription is created or extended in Remnawave right after payment and retried if Remnawave does not answer. Plans set periods, prices, device and traffic limits and squads. Nodes, squads and hosts are managed from the admin panel, and two-way sync moves users between the panel and Remnawave.
- **Payments** – More than 20 payment providers (YooKassa, Platega, CloudPayments, Crypto Pay, Heleket, Tribute and others), Telegram Stars, client balance, auto-renewal and refunds.
- **Migration** – Clients, subscriptions, balances, plans, promo codes, referrals and payment history are imported from Bedolaga, Remnawave Telegram Shop, Remnashop, Minishop and Chill Remna bot right in the admin panel. Subscriptions stay with the same Remnawave users, so links do not change.
- **Admin panel** – Works on desktop and mobile: clients, support, money, plans, infrastructure, modules and an audit log. Admin roles per section and 2FA.
- **Modules** – Promo codes, gifts, referrals, broadcasts to the bot and e-mail, contests, anti-bot, analytics and more. Your own modules connect over signed events and a scoped API key.

### Installation

Requirements: a Linux server with Docker (the installer can install Docker when run as root), your main domain pointed at the server, ports 80 and 443 for the HTTPS certificate, and a running Remnawave with nodes. Prebuilt images are x86_64; on ARM the installer builds from source in 10–20 minutes.

```bash
git clone https://github.com/STEALTHNET-APP/STEALTHNET-RW-SYSTEM.git && STEALTHNET-RW-SYSTEM/install.sh
```

The installer asks for the domain and the owner's e-mail, generates the database password and the encryption key, starts the panel and PostgreSQL in Docker, gets a certificate through Caddy and prints the addresses and the owner's password. The landing page opens on the domain, the admin panel and the cabinet on `/admin` and `/cabinet`.

- If ports 80 and 443 are taken, for example by the Remnawave nginx, the installer leaves them alone and writes ready Caddy and nginx blocks to `deploy/proxy-snippet.txt`.
- If Remnawave runs on the same server, the panel joins `remnawave-network` and reaches it at `http://remnawave:3000`.

Connecting Remnawave, the bot, plans and payments is described in the [operator guide](https://github.com/STEALTHNET-APP/STEALTHNET-RW-SYSTEM/blob/main/docs/guide/first-launch.md) (in Russian).

### Updating

```bash
sudo stealthnet update
```

The owner can also update from the admin panel. A copy of the database and `deploy/.env` is saved before each update.
