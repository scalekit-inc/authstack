# MCP client snippets for a tool pack

Fill `<name>`, `<url>` and `<token>` with the pack name, its `mcp_server_url` and the minted token. Give the user only the snippet for their client.

## Claude Code

```bash
claude mcp add --transport http <name> <url> --header "Authorization: Bearer <token>"
```

Run it from inside the home folder: the default local scope ties the pack to that folder. Confirm with `claude mcp list` from the same folder.

## Claude (claude.ai or Desktop)

Settings → Connectors → Add custom connector. Enter `<url>`. Under Request headers add `Authorization` = `Bearer <token>`.

## Cursor

In `~/.cursor/mcp.json`, under `"mcpServers"`:

```json
"<name>": { "url": "<url>", "headers": { "Authorization": "Bearer <token>" } }
```

## VS Code (Copilot)

In `.mcp.json` at the workspace root, or `~/.copilot/mcp-config.json`, under `"mcpServers"`:

```json
"<name>": { "type": "http", "url": "<url>", "headers": { "Authorization": "Bearer <token>" } }
```

Keep the real token out of shared repositories.

## Codex CLI

```bash
export SCALEKIT_TOOLPACK_TOKEN=<token>
```

Then in `~/.codex/config.toml`:

```toml
[mcp_servers.<name>]
url = "<url>"
bearer_token_env_var = "SCALEKIT_TOOLPACK_TOKEN"
```

## Other

An MCP server over Streamable HTTP at `<url>`, with header `Authorization: Bearer <token>`.
