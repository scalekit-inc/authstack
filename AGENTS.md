# AGENTS.md

This repo is the authoring tree for the AgentKit and SaaSKit plugins.

It is also the only source for portable installs: `npx skills add scalekit-inc/authstack` and docs.scalekit.com/.well-known/agent-skills/index.json both read the `SKILL.md` files here. `scalekit-inc/skills` is retired; don't copy skills to it.

The four tool-specific repos (`claude-code-authstack`, `cursor-authstack`, `codex-authstack`, `github-copilot-authstack`) are archived. Do not copy skills back into them.

Claude, Codex, and Copilot marketplace plugin names stay `agentkit` and `saaskit`. Do not add a third. Cursor publishes the same two kits as `scalekit-agentkit` and `scalekit-saaskit`.

## Layout

```
skills/setup-scalekit/     # router: install + pick a kit
kits/agentkit/             # AgentKit plugin + skills
kits/agentkit/host/        # Hermes-installable runtime (not a plugin skill)
kits/saaskit/              # SaaSKit plugin + skills
scripts/validate.sh        # writing-bar + marketplace names
```

## Invocation

Every skill is **model-invoked**. Do not set `disable-model-invocation`.

After `npx @scalekit-inc/cli setup`, English is the normal path. "Setup AgentKit in this project" must fire `setup-agentkit`.

`setup-scalekit` names the kit. The next skill is `setup-agentkit` or `setup-saaskit`. Those two stay model-invoked so a user who already installed the CLI can skip the router.

| Skill | Fires on |
|-------|----------|
| `setup-scalekit` | "install Scalekit", "which kit", "add the plugin" |
| `setup-agentkit` | "setup AgentKit", "add AgentKit to this project" |
| `setup-saaskit` | "setup SaaSKit", "add login to this app" |
| `integrate-agentkit` | "AgentKit in app code", "connected account", "authorization link" |
| `integrate-agentkit-host` | "OpenClaw", "Hermes", "clawhub install", "always-on host" |
| `setup-tool-pack` | "set up a tool pack", "virtual MCP server", pasted scalekit.com/tool-packs prompt |
| `discover-connectors` | "what connectors", "connector tools" |
| `expose-agentkit-mcp` | "expose AgentKit over MCP" |
| `implement-saaskit` | "add SaaSKit login", "callback", "logout" |
| `implement-saaskit-nextjs` | "SaaSKit Next.js", "App Router auth" |
| `implement-saaskit-python` | "SaaSKit Django/FastAPI/Flask" |
| `manage-saaskit-sessions` | "session", "refresh", "revoke" |
| `implement-access-control` | "roles", "permissions", "RBAC" |
| `implement-sso` | "SSO", "SAML", "OIDC", "Modular SSO" |
| `implement-scim` | "SCIM", "provision users" |
| `add-mcp-oauth` | "MCP OAuth", "protect my MCP server" |
| `add-api-auth` | "API key", "client credentials" |
| `migrate-to-saaskit` | "migrate to SaaSKit", "replace Auth0/Clerk" |
| `run-dryrun` | "test auth", "dryrun" |
| `check-agentkit-prod` | "AgentKit production", "go live AgentKit" |
| `check-saaskit-prod` | "SaaSKit production", "go live SaaSKit" |
| `review-scalekit-code` | "review this Scalekit code" |
| `deploy-self-hosted` | "self-hosted Scalekit", "Helm" |

Folder names on disk match the table.

## Writing bar

- One job per skill.
- Description contract: action verb first, then `Use when`, then a sibling `It does not … (that's \`name\`)`.
- Leading words live in `CONTEXT.md`. Do not redefine them here.
- `SKILL.md` stays at or under 200 lines. Put framework and provider dumps in `references/` in the same folder. One hop only.
- Every step ends on a checkable completion criterion.
- Point at the live environment. Do not cache CLI help, `https://docs.scalekit.com/llms.txt`, or MCP output.
- Live lookups: `npx @scalekit-inc/cli --help`, `https://docs.scalekit.com/llms.txt`, `https://mcp.scalekit.com`.
- Connector catalog is https://docs.scalekit.com/agentkit/connectors.md. Do not copy connector pages into this repo.
- Prompt the positive. A prohibition is a last-resort guardrail.

## Semver

| Change | Bump |
|--------|------|
| Rename a skill, or rewrite steps so an old run does the wrong thing | major |
| New skill, new `references/` file, new trigger branch | minor |
| Line-budget split, typo, leading-word swap that keeps the same process | patch |
| Plugin rename, marketplace path change, MCP filename change | do not do (the Cursor `scalekit-*` names are the one approved rename) |

This revamp is a **major** plugin bump because skill names change.

## After a skill edit

1. `scripts/validate.sh` must pass.
2. Update the catalog in `README.md` if you add, rename, or remove a skill.
