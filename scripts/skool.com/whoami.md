# Skool whoami

Check which Skool account this browser is signed in to: email, name and profile handle.

- Site: skool.com
- Address: `reduck/skool.com/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Skool scripts. If the browser is signed out, the run fails and asks you to sign in. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/skool.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/skool.com/whoami
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `handle` (string | null, optional)
- `username` (string | null, optional)

## FAQ

### What does "Skool whoami" do?

Report which Skool account this browser is signed in as: email, name and profile handle. When the browser is not signed in to Skool, the run fails with a signed-out error asking you to sign in, so it can be used to check a session before running other Skool scripts.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, handle, loggedIn, username.

### Do I need to be logged in to skool.com?

Yes. It acts as you on skool.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for skool.com.

### Does it change anything on skool.com, or only read data?

It only reads. It looks things up on skool.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/skool.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skool.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/skool.com/whoami
