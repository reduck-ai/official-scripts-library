# Attio whoami (signed-in account)

Check which Attio account this browser is signed in to: user id, email, name and workspace.

- Site: attio.com
- Address: `reduck/attio.com/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Attio scripts. If the browser is signed out, the run fails and asks you to sign in to Attio. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/attio.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/attio.com/whoami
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
- `workspace` (object | null, optional)

## FAQ

### What does "Attio whoami (signed-in account)" do?

Report which Attio account this browser is signed in as: the user id, email, name and the workspace the app opened. When the browser is signed out, the run fails with a signed-out error that says to sign in to Attio and retry.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, name, email, userId, evidence, loggedIn, workspace.

### Do I need to be logged in to attio.com?

Yes. It acts as you on attio.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for attio.com.

### Does it change anything on attio.com, or only read data?

It only reads. It looks things up on attio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/attio.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/attio.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/attio.com/whoami
