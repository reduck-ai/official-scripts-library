# Mistral Admin whoami (signed-in account)

Check which Mistral account the Mistral admin console uses in this browser: id, email and name.

- Site: admin.mistral.ai
- Address: `reduck/admin.mistral.ai/whoami`
- Updated: 2026-11-30 (v4)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Mistral admin scripts. If the browser is signed out, the run fails and asks you to sign in and try again. It needs a browser signed in to the Mistral admin console.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/admin.mistral.ai/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/admin.mistral.ai/whoami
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

### What does "Mistral Admin whoami (signed-in account)" do?

Report which Mistral account the Mistral admin console is signed in as in this browser: account id, email and name. When the browser is signed out, it fails with a sign-in error that says to sign in and retry.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, name, email, userId, evidence, loggedIn.

### Do I need to be logged in to admin.mistral.ai?

Yes. It acts as you on admin.mistral.ai: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for admin.mistral.ai.

### Does it change anything on admin.mistral.ai, or only read data?

It only reads. It looks things up on admin.mistral.ai and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/admin.mistral.ai/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/admin.mistral.ai/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/admin.mistral.ai/whoami
