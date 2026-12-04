# Cursor login (Google SSO)

Sign in to Cursor with your Google account and land on the Cursor dashboard.

- Site: cursor.com
- Address: `reduck/cursor.com/login_with_google`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

Run it before other Cursor scripts so the browser is signed in. It clicks Continue with Google and picks the Google account for you. It must run on your own browser, through the Reduck extension, not on a cloud browser. It needs a browser signed in to Google.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cursor.com/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cursor.com/login_with_google
```

## Input

- `email` (string, optional): Google account to pick in the chooser. Omit to use the first/only account.

## Output

- `url` (string, required)
- `loggedIn` (boolean, required)
- `account` (string | null, optional)

## FAQ

### What does "Cursor login (Google SSO)" do?

Log into Cursor via "Continue with Google", driving the account chooser and landing on the Cursor dashboard. Requires running on the extension-paired browser rather than a managed/cloud browser.

### What information do I need to provide?

Optional: email.

### What does it return?

It returns url, account, loggedIn.

### Do I need to be logged in to cursor.com?

No. It only uses pages of cursor.com that are reachable without signing in.

### Does it change anything on cursor.com, or only read data?

It makes changes on cursor.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cursor.com/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cursor.com/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cursor.com/login_with_google
