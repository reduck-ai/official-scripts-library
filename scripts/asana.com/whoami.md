# Asana whoami (signed-in account)

Check which Asana account this browser is signed in to: name, email and user id.

- Site: asana.com
- Address: `reduck/asana.com/whoami`
- Updated: 2026-12-01 (v4)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Asana scripts. If the browser is signed out, the run fails and asks you to sign in to app.asana.com.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asana.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asana.com/whoami
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `gid` (string | null, optional)
- `name` (string | null, optional)
- `email` (string | null, optional)

## FAQ

### What does "Asana whoami (signed-in account)" do?

Report which Asana account this browser is signed in as: name, email and user gid. When the browser is signed out of Asana, the run fails with a signed-out error asking you to sign in to app.asana.com.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns gid, name, email, loggedIn.

### Do I need to be logged in to asana.com?

Yes. It acts as you on asana.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for asana.com.

### Does it change anything on asana.com, or only read data?

It only reads. It looks things up on asana.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asana.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asana.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asana.com/whoami
