---
name: setup-saaskit
description: >
  Configures SaaSKit so a project has env credentials, a redirect
  URI, and a first login URL.
  Use when the user wants to setup SaaSKit or add login to this app.
  It does not write login/callback/session code (that's `implement-saaskit`).
---

# Setup SaaSKit

Give this project env credentials, a registered redirect URI, and a first login URL. Then stop.

## Guardrails

- **Credentials stay with the developer.** The developer pastes credential values into the env file themselves. You write the names, point to the dashboard, and check that values arrived by counting, never by reading them. This keeps `SCALEKIT_CLIENT_SECRET` out of the chat and out of your context.
- **MUST** keep `SCALEKIT_REDIRECT_URI` identical to the dashboard Allowed callback URL, character for character.
- Stop at the first login URL: `implement-saaskit` writes the login, callback, and session code.

## Step 1 — Write the env names

Pick the env file: the project's existing one, else `.env`. When it is missing and a `.env.example` exists, copy `.env.example` to it. Then add each name that is still missing:

```bash
SCALEKIT_ENVIRONMENT_URL=<paste from dashboard>
SCALEKIT_CLIENT_ID=<paste from dashboard>
SCALEKIT_CLIENT_SECRET=<paste from dashboard>
SCALEKIT_REDIRECT_URI=
```

Make sure `.gitignore` covers the env file.

**Done when:** all four names are in the env file, and `git check-ignore -q <env file>` exits 0 (or the folder isn't a git repo).

## Step 2 — Paste the API credentials

Tell the developer:

1. Open [app.scalekit.com](https://app.scalekit.com) → **Developers → Settings → API Credentials**. Self-hosted: use that admin dashboard.
2. Copy the **Environment URL** and **Client ID** into `SCALEKIT_ENVIRONMENT_URL` and `SCALEKIT_CLIENT_ID` in the env file.
3. Under **Client secrets**, click **Generate new secret**. It is shown once: paste it into `SCALEKIT_CLIENT_SECRET` straight away, and save. Lines copied from `.env.example` may hold sample values; replace those too.
4. Type `continue`.

Then check without printing any value (the commands say `.env`; use the env file from Step 1). With a `.env.example` in the folder, count the Scalekit credential lines that differ from it:

```bash
diff <(grep -E '^SCALEKIT_(ENVIRONMENT_URL|CLIENT_ID|CLIENT_SECRET)=' .env.example) <(grep -E '^SCALEKIT_(ENVIRONMENT_URL|CLIENT_ID|CLIENT_SECRET)=' .env) | grep -c '^>'
```

Without one, count the placeholders left: `grep -c '<paste from dashboard>' .env`.

**Done when:** the first count is `3`, or the placeholder count is `0`, and `grep -cE '^SCALEKIT_(ENVIRONMENT_URL|CLIENT_ID|CLIENT_SECRET)=.+' .env` prints `3`. Otherwise, name the line that still needs a value and repeat this step.

## Step 3 — Register the redirect URI

Pick the callback URL: the project's existing callback path when it has one, else `http://localhost:3000/auth/callback`.

Tell the developer to add that exact URL in the dashboard under **Authentication → Redirect URLs → Allowed callback URLs**, then type `continue`. Write the same string into `SCALEKIT_REDIRECT_URI`; it is not a secret.

**Done when:** the developer has confirmed the dashboard lists the URL, and `SCALEKIT_REDIRECT_URI` in the env file matches it exactly.

## Step 4 — Produce the first login URL

Use the Scalekit SDK already in the project. Install `@scalekit-sdk/node` only when the repo has no Scalekit SDK yet.

```js
import { ScalekitClient } from '@scalekit-sdk/node';

const scalekit = new ScalekitClient(
  process.env.SCALEKIT_ENVIRONMENT_URL,
  process.env.SCALEKIT_CLIENT_ID,
  process.env.SCALEKIT_CLIENT_SECRET
);

const loginUrl = scalekit.getAuthorizationUrl(process.env.SCALEKIT_REDIRECT_URI, {
  scopes: ['openid', 'profile', 'email', 'offline_access']
});
console.log(loginUrl);
```

If the repo is Python, call `get_authorization_url` on `scalekit-sdk-python` with the same env names. Do not implement the callback or session here.

The URL looks like `<SCALEKIT_ENVIRONMENT_URL>/oauth/authorize?...`.

**Done when:** that authorization URL is printed, or the user has a one-liner that prints it.

## Step 5 — Name the next skill and stop

- Next.js App Router → name `implement-saaskit-nextjs`. Stop.
- Django, FastAPI, or Flask → name `implement-saaskit-python`. Stop.
- Anything else → name `implement-saaskit`. Stop.

**Done when:** one of those skills is named, and this skill has stopped.

## Reach for

- If the Scalekit plugin or CLI is missing, give the developer the install guide to follow: https://docs.scalekit.com/dev-kit/build-with-ai/full-stack-auth/
- `run-dryrun` to check credentials after this wizard
- `deploy-self-hosted` for an on-prem environment
- `setup-agentkit` if the user wanted connections and tools

## Live lookups

- Docs index: https://docs.scalekit.com/llms.txt
- MCP: https://mcp.scalekit.com
