# ngrok whoami (signed-in account)

Check which ngrok account this browser is signed in to: email, account id and plan.

- Site: dashboard.ngrok.com
- Address: `reduck/dashboard.ngrok.com/whoami`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

A quick check to run before other ngrok scripts. If the browser is signed out, the run fails with an error that says so. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dashboard.ngrok.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dashboard.ngrok.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `plan` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional)
- `accountId` (string | null, optional)

## FAQ

### What does "ngrok whoami (signed-in account)" do?

Report which ngrok dashboard account this browser is signed in as: the email, numeric account id and plan (Free, Personal, Pro…). Fails with a signed-out error when the browser is not signed in to ngrok.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns plan, email, userId, evidence, loggedIn, accountId.

### Do I need to be logged in to dashboard.ngrok.com?

Yes. It acts as you on dashboard.ngrok.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for dashboard.ngrok.com.

### Does it change anything on dashboard.ngrok.com, or only read data?

It only reads. It looks things up on dashboard.ngrok.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dashboard.ngrok.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dashboard.ngrok.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dashboard.ngrok.com/whoami
