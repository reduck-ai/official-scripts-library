# Descript whoami (signed-in account)

Check which Descript account this browser is signed in to: user id, email and name.

- Site: descript.com
- Address: `reduck/descript.com/whoami`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Descript scripts. If the browser is signed out, the run fails and asks you to sign in, then retry. It needs a browser signed in to Descript.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/descript.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/descript.com/whoami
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

### What does "Descript whoami (signed-in account)" do?

Report which Descript account this browser is signed in as: the user id, email and name. When the browser is signed out, it fails with a sign-in error that says to sign in and retry.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, name, email, userId, evidence, loggedIn.

### Do I need to be logged in to descript.com?

Yes. It acts as you on descript.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for descript.com.

### Does it change anything on descript.com, or only read data?

It only reads. It looks things up on descript.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/descript.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/descript.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/descript.com/whoami
