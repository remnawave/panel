### Features

- **Code Mode (4 tools instead of 187)** — `search`, `execute`, `docs`, and `whoami` (~833 tokens in `tools/list`) covering the full Remnawave OpenAPI v3.4.11 spec
- **Isolated QuickJS-ng sandbox** — run multi-step API workflows in a single `execute` call with memory, stack, timeout, and request limits (no filesystem, shell, or arbitrary network access)
- **Single Streamable HTTP `/mcp` endpoint** — fixed panel origin, permissions enforced strictly by Remnawave per API token
- **Skills over MCP (SEP-2640)** — serves the `remnawave-mcp` skill directly over `/mcp` (`skills/list`, `skills/get`, `resources/read`)
- **Native single binary** — 3.8 MiB Linux `x86_64` binary, ~2.6 ms cold start, ~7.3 MiB RSS

### Quick Start (AI Agent Prompt)

```text
Install and configure Remnawave MCP from https://github.com/Hanamantana/rw-p-mcp:
download the latest release, ask me for REMNAWAVE_ORIGIN and REMNAWAVE_API_TOKEN,
start the server on http://127.0.0.1:8787/mcp, add it to my MCP config, and install skills/remnawave-mcp/SKILL.md.
```
