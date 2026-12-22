# Changelog

AgentKit and SaaSKit are versioned separately and released together. Each release is tagged per kit: `agentkit-vX.Y.Z` and `saaskit-vX.Y.Z`. Versions follow the table in [AGENTS.md](./AGENTS.md#semver).

## Unreleased: saaskit 2.3.0

### Changed

- saaskit: `setup-saaskit` writes the four env names with placeholders, and the developer pastes the credential values into the env file. The agent checks them by counting, so `SCALEKIT_CLIENT_SECRET` never passes through the chat (the pattern Snyk rated W007 HIGH in `setup-agentkit`). Minor: the steps change who writes the values.
- saaskit: `setup-saaskit` points the developer at the install guide when the plugin or CLI is missing, in place of running `npx @scalekit-inc/cli setup -y` (the pattern Snyk rated E004 CRITICAL in `setup-agentkit`).

## Unreleased: agentkit 2.4.1

### Changed

- agentkit: `setup-agentkit` runs as a five-stage wizard, like `setup-tool-pack`: each reply opens with `Stage N of 5`, and each human stage is one dashboard task with its click path, ending in `continue`. When the folder holds a complete example (an `AGENTS.md` with a Connection Name table), it walks the developer through that example's connections and hands back to its run steps. Connections stay a dashboard step for the developer.
- agentkit: `setup-agentkit` writes the three credential names to `.env` with placeholders, and the developer pastes in the values. The agent checks them by counting placeholders, so `SCALEKIT_CLIENT_SECRET` never passes through the chat (Snyk W007).
- agentkit: `setup-agentkit` points the developer at the install guide when the plugin or CLI is missing, in place of running `npx @scalekit-inc/cli setup -y` (Snyk E004, W013).

- agentkit: `setup-tool-pack` creates a pack folder: a new folder named after the pack, inside the current directory, holding an `AGENTS.md` (use case, tools, starter prompt) and a `CLAUDE.md` that imports it. Claude Code registers the pack from inside that folder, and the first run starts there.
- agentkit: `setup-tool-pack` tells the user to run every command in a separate terminal window, at each step that has one, so the wizard session stays open.
- agentkit: `setup-tool-pack` speaks only about the agent it runs in: its own commands, menus and file names, with no steps for other agents.
- agentkit: `setup-tool-pack` adds the Scalekit MCP server directly in agents the CLI doesn't set up (Grok and others): `grok mcp add`, a generic `mcpServers` entry, or the `mcp-remote` bridge, from `references/clients.md`. Grok also gets a tool pack snippet.
- `setup-scalekit` gives the developer the install command to run in a separate terminal and waits for `continue`, in place of running `npx @scalekit-inc/cli setup -y` itself (the pattern Snyk rated E004 CRITICAL in `setup-agentkit`). It still checks the plugin is installed before it picks a kit.

## Unreleased: agentkit 2.4.0

### Added

- agentkit: `setup-tool-pack` creates a tool pack through the Scalekit MCP server, adds it to the coding agent, and walks the user to a first result. The Tool Packs page at scalekit.com/tool-packs invokes it.
- agentkit: **tool pack** is defined in `CONTEXT.md`.

### Changed

- agentkit: `setup-agentkit` points at `setup-tool-pack` for tool packs.

## 2026-10-28: agentkit 2.3.2, saaskit 2.2.3

### Added

- Cursor Marketplace listing: `scalekit-agentkit` and `scalekit-saaskit`, each with a logo and tags. Claude, Codex, and Copilot still publish `agentkit` and `saaskit`.
- `SECURITY.md` with a private reporting route and a 3 business day acknowledgement target.
- README sections for Cursor, Terms, and Privacy.

### Changed

- Connector and tool counts read 1,100+ connectors and 55,000+ tools everywhere a count is stated.
- `setup-agentkit` and `setup-saaskit` no longer point at `setup-scalekit`. When the plugin or CLI is missing they point at `npx @scalekit-inc/cli setup -y`.
- `integrate-agentkit-host` points OpenClaw users at the published ClawHub skill.

### Fixed

- agentkit: `integrate-agentkit-host/scripts/pyproject.toml` declares `requests`, which `tool_exec.py` imports.

### Removed

- The local AXIS eval adapters are no longer published. Both are still ignored in `.gitignore` for local runs.

## 2026-10-04: agentkit 2.3.1, saaskit 2.2.2

### Changed

- `setup-scalekit` runs the CLI non-interactively and no longer prints the client secret.
- Portable skills install from `scalekit-inc/authstack`. `scalekit-inc/skills` is retired.

## 2026-10-01: agentkit 2.3.0, saaskit 2.2.1

### Fixed

- agentkit: `integrate-agentkit` follows the docs quickstart golden path and uses current LangChain 1.x and ADK Runner samples.
- agentkit: `expose-agentkit-mcp` adds a Node Virtual MCP path and requires a Gmail connection. The Gmail-without-a-connection fallback is gone.
- agentkit: `tool_exec.py` never prints access or refresh tokens.
- saaskit: CSRF state and callback error handling, and the sessions link.
- `patch-from-axis` no longer shows up in `npx skills` installs.

Earlier releases are in the git history.
