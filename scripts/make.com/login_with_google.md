# Make login (Google SSO)

Sign in to Make with your Google account and open your Make organization dashboard.

- Site: make.com
- Address: `reduck/make.com/login_with_google`
- Updated: 2026-12-02 (v9)
- Author: Reduck AI (reduck)

## About

Use it to start a Make session before other Make scripts. It clicks Continue with Google, picks the Google account and accepts the consent screen as you. You can choose which Google account to use. If you are already signed in, it stops at once and tells you the Make account and organization. It needs a browser signed in to Google.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/make.com/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/make.com/login_with_google
```

## Input

- `email` (string, optional): Google account to pick in the chooser. Omit to use the first account listed.

## Output

- `url` (string, required)
- `already` (boolean, required): true when a session already existed and no sign-in was needed
- `loggedIn` (boolean, required)
- `account` (string | null, optional)
- `workspace` (string | null, optional): Make organization id

## FAQ

### What does "Make login (Google SSO)" do?

Log into Make (formerly Integromat) with Continue with Google, handling the Google account chooser and consent screen, and land on your Make organization dashboard. Returns straight away if you are already signed in, and reports the Make account and organization. Optionally pass which Google account to use. Needs a browser that is already signed in to Google.

### What information do I need to provide?

Optional: email.

### What does it return?

It returns url, account, already, loggedIn, workspace.

### Do I need to be logged in to make.com?

No. It only uses pages of make.com that are reachable without signing in.

### Does it change anything on make.com, or only read data?

It makes changes on make.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/make.com/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/make.com/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/make.com/login_with_google
