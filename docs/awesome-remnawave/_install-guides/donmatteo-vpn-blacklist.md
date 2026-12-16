
# DonMatteo VPN Blacklist

**Community-driven VPN Reputation & Abuse Prevention Platform**

DonMatteo VPN Blacklist is an open-source community ecosystem designed to help VPN project owners and community members identify potentially problematic users before interacting with them.

Our goal is to make user reputation transparent: everyone should be able to understand why a user was added to the registry, review the reported violations, and access the supporting evidence before making decisions.

## 🛡️ Key Features

### 🔍 User Reputation & Transparency

- Search users by Telegram ID, Telegram username, and email address.
- View detailed user records and reported violations.
- Understand the reasons behind blacklist entries.
- Access supporting evidence and case history.
- Review previous bans and unban decisions.

### 🧩 Browser Extension

The browser extension helps identify reported users directly while browsing.

- Automatic real-time highlighting of blacklisted usernames and email addresses.
- Telegram Web integration with visual badges in chat headers.
- Interactive information cards displayed when hovering over highlighted users.
- Quick access to violation descriptions, user IDs, and available case information.
- Works across Telegram Web and other supported browser pages.

### 🗳️ Community Voting & Moderation

Moderation is based on community participation and transparent decisions.

- Community voting on reported violations and ban decisions.
- Weighted voting according to assigned community roles.
- Multiple reports and evidence submissions are grouped into a single case.
- Ban and unban management.
- Full moderation history remains available for review.

### 🌐 External Blacklist Sources

Communities can extend the registry with their own existing blacklist collections.

- Add custom external blacklist sources.
- Connect multiple external databases.
- Support for TXT, CSV, JSON, and GitHub-based lists.
- Combine community reports with connected external sources.
- Manage connected sources through the administration interface.

### 👥 Community Roles & Applications

The platform includes a role-based permission and application system.

- Users can submit requests for additional community roles.
- Role applications can be reviewed by authorized team members.
- Custom roles with configurable permissions.
- Different permissions for voting, moderation, blacklist management, and external sources.
- Weighted voting based on assigned roles.

### 📚 Transparent Case History

- Centralized records of reported users.
- Supporting evidence attached to individual cases.
- Multiple reporters associated with the same case.
- Historical ban and unban records.
- Previously banned users remain searchable after unban.

### 🔄 Automated Public Feeds

The registry provides machine-readable feeds for compatible VPN bots, panels, and CRM systems.

| Feed | Description |
|---|---|
| Verified Blacklist | Confirmed community reports with supporting evidence |
| Merged Blacklist | Community registry combined with connected external sources |
| Email Blacklist | Reported email addresses |
| JSON Feed | Structured records and additional metadata |

**Verified Telegram ID Blacklist**

```text
https://raw.githubusercontent.com/DonMatteoVPN/DonMatteo-VPN-Blacklist/refs/heads/main/blacklist.txt
```

**Merged Blacklist**

```text
https://raw.githubusercontent.com/DonMatteoVPN/DonMatteo-VPN-Blacklist/refs/heads/main/feeds/blacklist-merged.txt
```

**Email Blacklist**

```text
https://raw.githubusercontent.com/DonMatteoVPN/DonMatteo-VPN-Blacklist/refs/heads/main/feeds/emails-blacklist.txt
```

**JSON Feed**

```text
https://raw.githubusercontent.com/DonMatteoVPN/DonMatteo-VPN-Blacklist/refs/heads/main/feeds/blacklist.json
```


### 🔌 Integration with VPN Services

The project provides public, machine-readable TXT and JSON blacklist feeds that can be used as data sources by compatible VPN bots, panels, and CRM systems.

Services that support external blacklist sources can retrieve these feeds directly from GitHub.

The exact integration method and configuration depend on the receiving service and its supported formats. Please refer to the documentation of the respective service for setup instructions.

For broader coverage, use the merged blacklist feed, which combines community reports with connected external sources.


## 🌍 Open-Source & GitHub-Based Infrastructure

The project is built around publicly accessible GitHub repositories, GitHub Pages, and automated GitHub Actions workflows.

The community registry and public feeds are maintained through an open-source infrastructure, without relying on a centralized third-party blacklist database.

## 🔗 Project Links

- **GitHub Repository:** https://github.com/DonMatteoVPN/DonMatteo-VPN-Blacklist
- **Community Portal:** https://donmatteovpn.github.io/DonMatteo-VPN-Blacklist
- **GitHub Releases:** https://github.com/DonMatteoVPN/DonMatteo-VPN-Blacklist/releases

---

**Developed by [DonMatteoVPN](https://github.com/DonMatteoVPN).**
