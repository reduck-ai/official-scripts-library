# Surfshark login (Google SSO)

Sign in to your Surfshark account with Google and open your account dashboard.

- Site: my.surfshark.com
- Address: `reduck/my.surfshark.com/login_with_google`
- Updated: 2026-12-01 (v7)
- Author: Reduck AI (reduck)

## About

Use it before other Surfshark scripts. It closes the cookie banner and goes through the Google sign-in steps for you. It needs a browser signed in to a Google account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/my.surfshark.com/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/my.surfshark.com/login_with_google
```

## Input

- `email` (string, optional): Google account to pick in the chooser. Omit to use the first/only account.

## Output

- `url` (string, required)
- `loggedIn` (boolean, required)
- `account` (string | null, optional)

## FAQ

### What does "Surfshark login (Google SSO)" do?

Log into Surfshark (my.surfshark.com) via Google SSO: dismisses the cookie banner, drives the OAuth redirect (account chooser + consent confirm) and lands on the account dashboard.

### What information do I need to provide?

Optional: email.

### What does it return?

It returns url, account, loggedIn.

### Do I need to be logged in to my.surfshark.com?

Yes. It acts as you on my.surfshark.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for my.surfshark.com.

### Does it change anything on my.surfshark.com, or only read data?

It makes changes on my.surfshark.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/my.surfshark.com/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/my.surfshark.com/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/my.surfshark.com/login_with_google
