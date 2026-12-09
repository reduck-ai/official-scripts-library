# Lucid whoami (signed-in account)

Check which Lucid account this browser is signed in to: name, email and user id.

- Site: lucid.app
- Address: `reduck/lucid.app/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Lucid scripts, for Lucidchart and Lucidspark. If the browser is signed out, the run fails and asks you to sign in to lucid.app. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lucid.app/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lucid.app/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `id` (string | null, optional)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional)

## FAQ

### What does "Lucid whoami (signed-in account)" do?

Report which Lucid (Lucidchart / Lucidspark) account this browser is signed in as: the user id, email and name. When the browser is signed out of Lucid, the run fails with a message asking you to sign in to lucid.app, so it can be used to check a session before running other Lucid scripts.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, name, email, userId, evidence, loggedIn.

### Do I need to be logged in to lucid.app?

Yes. It acts as you on lucid.app: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for lucid.app.

### Does it change anything on lucid.app, or only read data?

It only reads. It looks things up on lucid.app and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lucid.app/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lucid.app/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lucid.app/whoami
