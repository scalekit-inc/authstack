---
name: setup-scalekit
description: >
  Installs Scalekit, then picks AgentKit or SaaSKit for the project.
  Use when the user wants to install Scalekit, add the plugin, or
  decide which kit to use.
  It does not configure a dashboard connection (that's `setup-agentkit`)
  or set app login env (that's `setup-saaskit`).
---

# Setup Scalekit

Get the Scalekit plugin into the developer's coding agent and pick AgentKit or SaaSKit. Then name the next skill and stop: `setup-agentkit` or `setup-saaskit` runs the kit's own wizard.

## How to run it

- **The developer installs.** Every install command in this skill is one the developer runs. You give it to them and check the result. This keeps a package install in the developer's hands, where they can read it before it runs.
- **Separate terminal:** this terminal is running you, so the developer runs each command in a **separate terminal**. Say "Open a new terminal window and run:", give the command in its own code block, and wait for them to type `continue`.
- **Stop rule:** when an install fails, show the error the developer pastes, explain it in plain words, and stop at that step.

## Step 1: Install

Skip this step when the plugin or skills pack is already installed (the check below passes).

Give the developer the command for their tool:

| Tool | Command |
|------|---------|
| Any detected agent | `npx @scalekit-inc/cli setup` |
| Claude Code, Cursor, Codex or Copilot only | `npx @scalekit-inc/cli setup claude` (or `cursor`, `codex`, `copilot`) |
| Other agents (skills only) | `npx @scalekit-inc/cli skills install` |

The CLI runs an interactive wizard in their terminal. For repeated use, `npm install -g @scalekit-inc/cli` and then `scalekit setup` work the same way. CLI flags: https://docs.scalekit.com/agentkit/coding-agents/

When the CLI can't run on their machine, give them the native install for their tool instead:

- **Claude Code** (typed at the Claude Code prompt, not in a terminal): `/plugin marketplace add scalekit-inc/authstack`, then `/plugin install agentkit@authstack` (or `saaskit@authstack`).
- **GitHub Copilot:** `copilot plugin marketplace add scalekit-inc/authstack`, then `copilot plugin install agentkit@authstack`.
- **Other agents:** `npx skills add scalekit-inc/authstack --all`. `--all` puts the next named skill on disk, not only the two wizards.

They type `continue`. Then check:

| Tool | Check |
|------|--------|
| Claude Code | After a session restart, `/plugin list` shows `agentkit` and/or `saaskit`. |
| GitHub Copilot | `copilot plugin list` shows the plugin. |
| Cursor / Codex | After re-opening the tool, authstack plugins or skills are available. |
| Other (skills CLI) | The chosen skill folder exists on disk (for example `setup-agentkit/SKILL.md` in the tool's skills directory). |

**Done when:** the check for the developer's tool passes.

## Step 2: Pick the kit

| Kit | Pick when the user needs |
|-----|--------------------------|
| AgentKit | connections, token vault, tools |
| SaaSKit | app login, sessions, SSO, SCIM, MCP server auth, API keys |

Ask which kit only when the user has not already named one.

**Done when:** the user has one kit: AgentKit or SaaSKit.

## Step 3: Name the next skill and stop

- AgentKit → name `setup-agentkit`.
- SaaSKit → name `setup-saaskit`.

Tell the user the next skill name and stop here; that skill starts its own wizard when they invoke it.

**Done when:** `setup-agentkit` or `setup-saaskit` is named, and this skill has stopped.

## Reference

- The marketplace is `authstack`. Its plugins are `agentkit` and `saaskit`. Cursor lists them as `scalekit-agentkit` and `scalekit-saaskit`.
- Plugins and portable skills both install from `scalekit-inc/authstack`. `scalekit-inc/skills` is retired.
- Docs index: https://docs.scalekit.com/llms.txt
- MCP: https://mcp.scalekit.com
