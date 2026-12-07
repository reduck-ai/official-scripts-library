# Google whoami (signed-in account)

Check which Google account this browser is signed in to: display name and email.

- Site: google.com
- Address: `reduck/google.com/whoami`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Google scripts. If the browser is signed out of Google, the run fails and asks you to sign in and try again. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/google.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/google.com/whoami
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)

## FAQ

### What does "Google whoami (signed-in account)" do?

Report which Google account this browser is signed in as: display name and email. When the browser is signed out of Google, it fails with a sign-in error that says to sign in and retry.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, loggedIn.

### Do I need to be logged in to google.com?

Yes. It acts as you on google.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for google.com.

### Does it change anything on google.com, or only read data?

It only reads. It looks things up on google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/google.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/google.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/google.com/whoami
