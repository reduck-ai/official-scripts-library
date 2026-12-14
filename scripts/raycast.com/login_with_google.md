# Raycast login (Google SSO)

Sign in to your Raycast account on raycast.com with Google.

- Site: raycast.com
- Address: `reduck/raycast.com/login_with_google`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

Use it before other Raycast scripts. It goes through Google's account chooser and consent screen. If the browser is already signed in, it returns at once. It tells you the Raycast account email. It needs a browser signed in to Google, with a Google account that already has a Raycast account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/raycast.com/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/raycast.com/login_with_google
```

## Input

- `email` (string, optional): Google account to pick in the chooser. Omit to use the first account listed.

## Output

- `url` (string, required)
- `already` (boolean, required)
- `loggedIn` (boolean, required)
- `account` (string | null, optional): Raycast account email

## FAQ

### What does "Raycast login (Google SSO)" do?

Log into your Raycast account on raycast.com with Google sign-in, handling Google's account chooser and consent screen. Returns straight away if this browser is already signed in, and reports the Raycast account email. Optionally pass which Google account to use. Needs a browser already signed in to Google and a Google account that already has a Raycast account.

### What information do I need to provide?

Optional: email.

### What does it return?

It returns url, account, already, loggedIn.

### Do I need to be logged in to raycast.com?

No. It only uses pages of raycast.com that are reachable without signing in.

### Does it change anything on raycast.com, or only read data?

It makes changes on raycast.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/raycast.com/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/raycast.com/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/raycast.com/login_with_google
