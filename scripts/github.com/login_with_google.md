# GitHub login (Google SSO)

Sign in to GitHub with your Google account and land on your dashboard.

- Site: github.com
- Address: `reduck/github.com/login_with_google`
- Updated: 2026-12-01 (v4)
- Author: Reduck AI (reduck)

## About

Use it before other GitHub scripts that need a signed-in session. It goes through the Google account chooser for you. It needs a browser signed in to Google.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/github.com/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/github.com/login_with_google
```

## Input

- `email` (string, optional): Google account to pick in the chooser. Omit to use the first/only account.

## Output

- `url` (string, required)
- `loggedIn` (boolean, required)
- `account` (string | null, optional): GitHub login handle read back from meta[name="user-login"] on the already-signed-in path, or the Google account picked in the chooser on a fresh sign-in.

## FAQ

### What does "GitHub login (Google SSO)" do?

Log into GitHub via Google sign-in. Drives the account chooser and lands on your GitHub dashboard.

### What information do I need to provide?

Optional: email.

### What does it return?

It returns url, account, loggedIn.

### Do I need to be logged in to github.com?

Yes. It acts as you on github.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for github.com.

### Does it change anything on github.com, or only read data?

It makes changes on github.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/github.com/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/github.com/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/github.com/login_with_google
