# Numerous login (Google SSO)

Sign in to Numerous.ai with your Google account and open your account portal.

- Site: numerous.ai
- Address: `reduck/numerous.ai/login_with_google`
- Updated: 2026-11-30 (v9)
- Author: Reduck AI (reduck)

## About

Use it to start a Numerous.ai session before other scripts. It goes through Google's account chooser and signs in as you. It needs a browser signed in to Google.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/numerous.ai/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/numerous.ai/login_with_google
```

## Input

- `email` (string, optional): Google account to pick in the chooser. Omit to use the first/only account.

## Output

- `url` (string, required)
- `loggedIn` (boolean, required)
- `account` (string | null, optional)

## FAQ

### What does "Numerous login (Google SSO)" do?

Log into Numerous.ai using your connected Google account. Signs in via Google's account chooser and lands on your Numerous.ai account portal.

### What information do I need to provide?

Optional: email.

### What does it return?

It returns url, account, loggedIn.

### Do I need to be logged in to numerous.ai?

Yes. It acts as you on numerous.ai: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for numerous.ai.

### Does it change anything on numerous.ai, or only read data?

It makes changes on numerous.ai, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/numerous.ai/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/numerous.ai/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/numerous.ai/login_with_google
