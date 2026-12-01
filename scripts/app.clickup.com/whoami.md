# ClickUp whoami (signed-in account)

Check which ClickUp account this browser is signed in to: full name and email.

- Site: app.clickup.com
- Address: `reduck/app.clickup.com/whoami`
- Updated: 2026-11-30 (v3)
- Author: Reduck AI (reduck)

## About

A quick check to run before other ClickUp scripts. If the browser is signed out, the run fails with a sign-in error. It needs a browser signed in to ClickUp.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/app.clickup.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/app.clickup.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)

## FAQ

### What does "ClickUp whoami (signed-in account)" do?

Report which ClickUp account this browser is signed in as: full name and email. Fails with a sign-in error when the browser is not signed in to ClickUp.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, evidence, loggedIn.

### Do I need to be logged in to app.clickup.com?

Yes. It acts as you on app.clickup.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for app.clickup.com.

### Does it change anything on app.clickup.com, or only read data?

It only reads. It looks things up on app.clickup.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/app.clickup.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.clickup.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/app.clickup.com/whoami
