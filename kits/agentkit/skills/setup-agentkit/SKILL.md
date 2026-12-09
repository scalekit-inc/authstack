---
name: setup-agentkit
description: >
  Configures AgentKit so a project has a dashboard connection, env
  credentials, and a first connector path.
  Use when the user wants to setup AgentKit in this project, add
  AgentKit, or connect GitHub/Gmail/Slack.
  It does not write app-code tool calls (that's `integrate-agentkit`)
  or build a tool pack (that's `setup-tool-pack`).
---

# Setup AgentKit

Give this project a dashboard connection, env credentials, and a first connector path. Then name the next skill and stop: `integrate-agentkit` writes the app-code tool calls.

## Credentials stay with the developer

The developer pastes the three credential values into `.env` themselves. You write the names, point to the dashboard, and check that the values arrived by counting, never by reading them. This keeps `SCALEKIT_CLIENT_SECRET` out of the chat and out of your context.

The SDK reads `SCALEKIT_ENVIRONMENT_URL`, `SCALEKIT_CLIENT_ID`, and `SCALEKIT_CLIENT_SECRET`. Older samples call the URL `SCALEKIT_ENV_URL`; write `SCALEKIT_ENVIRONMENT_URL`.

## Connections

- New environments ship one connection: GitHub, Connection Name `github-connect`. That is the default when the user names no connector.
- Every other connector, Gmail included, needs its own connection in the dashboard.
- Later SDK calls use the **Connection Name** exactly as the dashboard shows it, not the connector slug.
- This skill ends at the **connection**. The **connected account** belongs to `integrate-agentkit`.

## Step 1 — Write the env names

In the project's env file (`.env`, or the env file the project already uses), add each of these lines that is missing:

```bash
SCALEKIT_ENVIRONMENT_URL=<paste from dashboard>
SCALEKIT_CLIENT_ID=<paste from dashboard>
SCALEKIT_CLIENT_SECRET=<paste from dashboard>
```

Make sure `.gitignore` covers that file.

**Done when:** all three names are in the env file and the env file is gitignored.

## Step 2 — Hand the values to the developer

Tell the developer:

1. Open [app.scalekit.com](https://app.scalekit.com) → Developers → Settings → API Credentials.
2. Replace each `<paste from dashboard>` in the env file with the value shown there, and save.
3. Reply `done`.

In the same message, say that the Connection Name is `github-connect` unless they named another connector, and that `integrate-agentkit` comes next. Then wait for `done`.

After `done`, count the placeholders left in the env file (`.env` below), without printing any value:

```bash
grep -c '<paste from dashboard>' .env
```

**Done when:** the count is `0` and none of the three names is empty (`grep -cE '^SCALEKIT_(ENVIRONMENT_URL|CLIENT_ID|CLIENT_SECRET)=.+' .env` prints `3`).

## Step 3 — Create the first connection

Ask which connector to start with only when the user has not named one. GitHub needs no setup: record Connection Name `github-connect`.

If the dashboard already has a row for the named connector, record that Connection Name exactly as shown. Otherwise have the user create it:

**Scalekit Dashboard → AgentKit → Connections → Add connection** → select the connector → set **Connection Name** → Save.

For OAuth connectors that need a provider app, give the user the live guide: https://docs.scalekit.com/agentkit/connections/

Record the Connection Name the user confirms.

**Done when:** a Connection Name that exists in the dashboard is written down (`github-connect` by default).

## Step 4 — Record the first connector path

Keep these three items for the next skill:

- Connector (for example GitHub, Gmail, or Slack)
- Connection Name
- Catalog: https://docs.scalekit.com/agentkit/connectors.md

**Done when:** those three items are known in this session.

## Step 5 — Name the next skill and stop

Name `integrate-agentkit-host` if the user asked for OpenClaw, Hermes, or an always-on host. Otherwise name `integrate-agentkit`, which creates a connected account, an authorization link, and one `execute_tool` call.

**Done when:** the next skill is named and this skill has stopped.

## Reach for

- `discover-connectors` for the live tool catalog
- `integrate-agentkit-host` for OpenClaw or Hermes
- `setup-saaskit` if the user wanted app login
- If the Scalekit plugin or CLI is missing, give the developer the install guide to follow: https://docs.scalekit.com/agentkit/coding-agents/

## Live lookups

- Docs index: https://docs.scalekit.com/llms.txt
- Connector catalog: https://docs.scalekit.com/agentkit/connectors.md
- Scalekit MCP server: https://mcp.scalekit.com (needs no env vars; it does not replace the SDK credentials)
