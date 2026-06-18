# MCP Plugins

A marketplace of MCP (Model Context Protocol) plugins for **Claude Code** and **OpenAI Codex CLI**.

## Install

### Claude Code

```
Add marketplace → paste this repo URL
```

Claude reads `.claude-plugin/marketplace.json` and lists available plugins for one-click install.

### Codex CLI

Clone the repo, then follow the setup in each plugin's `codex/` folder:

```bash
git clone https://github.com/pavankalyanm/mcp-plugins.git
```

## Plugins

| Plugin | Description | Providers |
|--------|-------------|-----------|
| [mails-bridge](claude/mails-bridge/) | Multi-account email via IMAP/SMTP | Gmail, Outlook, Yahoo, iCloud, AOL, Zoho, Fastmail, ProtonMail, custom |

## Structure

```
mcp-plugins/
├── .claude-plugin/
│   └── marketplace.json     ← Claude marketplace manifest
├── claude/
│   └── mails-bridge/
│       ├── .claude-plugin/   ← plugin metadata
│       ├── .mcp.json         ← MCP server config
│       ├── server/           ← shared server code
│       └── skills/           ← Claude skills
├── codex/
│   └── mails-bridge/
│       ├── config.toml       ← Codex config
│       └── README.md         ← setup instructions
```

- `claude/<plugin>/` — full Claude plugin with server code, skills, and MCP config
- `codex/<plugin>/` — Codex config pointing to the shared server in `claude/`

## Requirements

- Python 3.11+
- [uv](https://docs.astral.sh/uv/) package manager
