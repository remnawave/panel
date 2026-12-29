### ✨ Features

#### 📊 Dashboard and statistics

- **Overview:** online users, subscription status and traffic trends.
- **Traffic history:** users, nodes, node groups and squads.
- **Monitoring:** panel resource usage, node metrics and HTTP request statistics.

#### 👥 Users

- **Management:** search, filter, sort, create, edit and delete.
- **Subscriptions:** expiration, extension, reissue, key rotation, traffic quotas and reset policy. Bulk edit, extend, reset traffic and delete.
- **Access:** status, squads, tags and HWID limits; view and remove HWID devices.
- **Connection:** copy subscription URLs and keys, display subscription QR codes.
- **Activity:** IP connections, subscription requests, accessible nodes.

#### 🖥️ Nodes and hosts

- **Node monitoring:** status, online counts, Xray versions and uptime.
- **Node management:** create, edit, enable, disable, restart, reset traffic and perform bulk actions.
- **Configuration:** profiles, inbounds, quotas, traffic multipliers and tags.
- **Hosts:** create and edit hosts, connection settings, visibility and squad access.
- **Diagnostics:** IP connections, node metadata and geolocation.

#### ⚙️ Configuration and subscriptions

- **Squads:** internal and external squads, members, inbounds and accessible nodes.
- **Xray:** edit profiles, view computed configurations and manage snippets.
- **Subscriptions:** templates, page settings, import and export.
- **Global settings:** messages, response headers, HWID, response rules and SRR rule testing.
- **Editors:** JSON and YAML with a preview of changes before confirmation.

#### 🛠️ Administration tools

- **Diagnostics:** HWID and SRH inspectors, sessions explorer and Torrent Blocker reports.
- **Configuration:** view panel settings, generate node keys and X25519 key pairs.
- **Infrastructure billing:** providers, expenses, due dates and payment history.

#### 🎨 Interface and personalization

- **Liquid Glass:** floating navigation and adjustable rendering quality.
- **Themes:** light, graphite and OLED; follow system appearance.
- **Color:** color wheel, hue, saturation and brightness, HEX input and reset to the default accent.
- **Adaptability:** phone and tablet layouts, Russian and English, offline demo mode.

### ⬇️ Download

1. Download RW App from the [latest release](https://github.com/hofxzu/rw-app/releases/latest).
2. Check panel compatibility in the release notes and install the APK on Android 8.0 or later.
3. Open the app and enter your panel HTTPS address and API token.

Try the demo to explore the interface without connecting to a server.

### 🔐 Security

- HTTPS with Android certificate validation and no automatic redirects to other addresses.
- Saved panel addresses and API tokens are encrypted locally with Android Keystore.
- Unlock saved connections with device authentication; sensitive screens are protected from capture.
- App data backups are disabled and generated keys are not stored automatically.

See the [security policy and vulnerability reporting guidance](https://github.com/hofxzu/rw-app/blob/main/SECURITY.md#security-and-privacy).
