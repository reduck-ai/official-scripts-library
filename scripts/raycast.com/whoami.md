# Raycast whoami (signed-in account)

Check which Raycast account this browser is signed in to, and whether it has Pro features.

- Site: raycast.com
- Address: `reduck/raycast.com/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Raycast scripts. You get the user id, username, name and email. If the browser is signed out, the run fails and asks you to sign in to raycast.com.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/raycast.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/raycast.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `handle` (string | null, optional)
- `hasPro` (boolean | null, optional)
- `userId` (string | null, optional)
- `username` (string | null, optional)

## FAQ

### What does "Raycast whoami (signed-in account)" do?

Report which Raycast account this browser is signed in as: the user id, username, name, email and whether it has Pro features. When the browser is signed out, the run fails with a signed-out error asking you to sign in to raycast.com.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, handle, hasPro, userId, evidence, loggedIn, username.

### Do I need to be logged in to raycast.com?

Yes. It acts as you on raycast.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for raycast.com.

### Does it change anything on raycast.com, or only read data?

It only reads. It looks things up on raycast.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/raycast.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/raycast.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/raycast.com/whoami
