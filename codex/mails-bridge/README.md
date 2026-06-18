# Mails Bridge — Codex Setup

## Quick install (CLI)

```bash
# Clone the repo first
git clone https://github.com/pavankalyanm/mcp-plugins.git

# Add the server to Codex
codex mcp add mails-bridge -- uv run --directory /path/to/mcp-plugins/claude/mails-bridge/server python main.py
```

## Manual install

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.mails-bridge]
command = "uv"
args = ["run", "python", "main.py"]
cwd = "/path/to/mcp-plugins/claude/mails-bridge/server"
```

Update the `cwd` path to where you cloned the repo.

## Available tools

Once connected, all 16 email tools are available:

- `email_add_account` — Add any email account (auto-detects Gmail, Outlook, Yahoo, iCloud, etc.)
- `email_remove_account` / `email_list_accounts` / `email_supported_providers`
- `email_search` / `email_read_message` / `email_read_thread`
- `email_create_draft` / `email_send` / `email_list_drafts`
- `email_list_folders` / `email_move_message`
- `email_mark_read` / `email_mark_unread` / `email_star_message`
- `email_get_profile`
