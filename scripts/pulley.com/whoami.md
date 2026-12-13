# Pulley whoami (signed-in account)

Check which Pulley account this browser is signed in to, with its companies and its number of cap tables with equity.

- Site: pulley.com
- Address: `reduck/pulley.com/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Pulley scripts. You also get the name, email, user id, whether two-factor sign-in is on and when the account was made. If the browser is signed out, the run fails with an error that says so.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/pulley.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/pulley.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `has2fa` (boolean | null, optional)
- `userId` (string | null, optional)
- `companies` (array, optional)
- `createdAt` (string | null, optional)
- `workspace` (object | null, optional)
- `stakeholderCount` (integer | null, optional)

## FAQ

### What does "Pulley whoami (signed-in account)" do?

Report which Pulley account this browser is signed in as: the user id, email, name, whether two-factor auth is on, when the account was created, the companies it belongs to, and on how many cap tables it holds equity. Fails with a signed-out error when no Pulley account is signed in, so it can be used to check a session before running other Pulley scripts.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, has2fa, userId, evidence, loggedIn, companies, createdAt, workspace, stakeholderCount.

### Do I need to be logged in to pulley.com?

Yes. It acts as you on pulley.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for pulley.com.

### Does it change anything on pulley.com, or only read data?

It only reads. It looks things up on pulley.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/pulley.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/pulley.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/pulley.com/whoami
