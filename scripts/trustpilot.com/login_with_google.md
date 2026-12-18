# Trustpilot login (Google SSO)

Sign in to your Trustpilot consumer account with Google and get the account email.

- Site: trustpilot.com
- Address: `reduck/trustpilot.com/login_with_google`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Run it before other Trustpilot scripts, so that the browser is signed in. It picks the Google account and accepts the consent screen. If the browser is already signed in, it stops at once. The Google account must already have a Trustpilot account. It needs a browser signed in to Google.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/trustpilot.com/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/trustpilot.com/login_with_google
```

## Input

- `email` (string, optional): Google account to pick in the chooser. Omit to use the first account listed.

## Output

- `url` (string, required)
- `already` (boolean, required)
- `loggedIn` (boolean, required)
- `account` (string | null, optional): Trustpilot account email

## FAQ

### What does "Trustpilot login (Google SSO)" do?

Log into Trustpilot (consumer account) with Google sign-in, handling Google's account chooser and consent screen. Returns straight away if this browser is already signed in, and reports the Trustpilot account email. Optionally pass which Google account to use. Needs a browser already signed in to Google and a Google account that already has a Trustpilot account.

### What information do I need to provide?

Optional: email.

### What does it return?

It returns url, account, already, loggedIn.

### Do I need to be logged in to trustpilot.com?

No. It only uses pages of trustpilot.com that are reachable without signing in.

### Does it change anything on trustpilot.com, or only read data?

It makes changes on trustpilot.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/trustpilot.com/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/trustpilot.com/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/trustpilot.com/login_with_google
