# Dust login (Google SSO)

Sign in to Dust with your Google account and land in your Dust workspace.

- Site: dust.tt
- Address: `reduck/dust.tt/login_with_google`
- Updated: 2026-12-01 (v6)
- Author: Reduck AI (reduck)

## About

Use it before other Dust scripts. It goes through the Google account chooser and consent screen as you. If you are already signed in, it returns at once with the Dust account and workspace. You can choose which Google account to use. It needs a browser signed in to Google.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dust.tt/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dust.tt/login_with_google
```

## Input

- `email` (string, optional): Google account to pick in the chooser. Omit to use the first account listed.

## Output

- `url` (string, required)
- `already` (boolean, required): true when a session already existed and no sign-in was needed
- `loggedIn` (boolean, required)
- `account` (string | null, optional)
- `workspace` (string | null, optional): Dust workspace id

## FAQ

### What does "Dust login (Google SSO)" do?

Log into Dust with Continue with Google, handling the Google account chooser and consent screen, and land in your Dust workspace. Returns straight away if you are already signed in, and reports the Dust account and workspace. Optionally pass which Google account to use. Needs a browser that is already signed in to Google.

### What information do I need to provide?

Optional: email.

### What does it return?

It returns url, account, already, loggedIn, workspace.

### Do I need to be logged in to dust.tt?

No. It only uses pages of dust.tt that are reachable without signing in.

### Does it change anything on dust.tt, or only read data?

It makes changes on dust.tt, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dust.tt/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dust.tt/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dust.tt/login_with_google
