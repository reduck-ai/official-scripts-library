# Notion login (Google SSO, app.notion.com)

Sign in to Notion with your Google account and get the email of the Notion account.

- Site: app.notion.com
- Address: `reduck/app.notion.com/login_with_google`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Use it before other Notion scripts when the browser is signed out. It goes through the Google account chooser and consent screen, and you can name the Google account to use. If the browser is already signed in to Notion, it returns at once. It needs a browser signed in to Google, with a Google account that already has a Notion account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/app.notion.com/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/app.notion.com/login_with_google
```

## Input

- `email` (string, optional): Google account to pick in the chooser. Omit to use the first account listed.

## Output

- `url` (string, required)
- `already` (boolean, required)
- `loggedIn` (boolean, required)
- `account` (string | null, optional): Notion account email

## FAQ

### What does "Notion login (Google SSO, app.notion.com)" do?

Log into Notion (app.notion.com) with Continue with Google, handling the Google account chooser and consent screen. Returns straight away if this browser is already signed in, and reports the Notion account email. Optionally pass which Google account to use. Needs a browser already signed in to Google and a Google account that already has a Notion account.

### What information do I need to provide?

Optional: email.

### What does it return?

It returns url, account, already, loggedIn.

### Do I need to be logged in to app.notion.com?

No. It only uses pages of app.notion.com that are reachable without signing in.

### Does it change anything on app.notion.com, or only read data?

It makes changes on app.notion.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/app.notion.com/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.notion.com/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/app.notion.com/login_with_google
