# Make whoami (signed-in account)

Check which Make account this browser is signed in to: user id, email, name and zone.

- Site: make.com
- Address: `reduck/make.com/whoami`
- Updated: 2026-11-30 (v7)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Make scripts. If the browser is signed out, the run fails and asks you to sign in to make.com. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/make.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/make.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `id` (string | null, optional)
- `name` (string | null, optional)
- `zone` (string | null, optional): Make zone host the account lives on, e.g. eu1.make.com.
- `email` (string | null, optional)
- `userId` (string | null, optional)

## FAQ

### What does "Make whoami (signed-in account)" do?

Report which Make (make.com) account this browser is signed in as: the user id, email, name and the zone the account lives on. When the browser is signed out of Make, the run fails with a signed-out error asking you to sign in to make.com.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, name, zone, email, userId, evidence, loggedIn.

### Do I need to be logged in to make.com?

Yes. It acts as you on make.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for make.com.

### Does it change anything on make.com, or only read data?

It only reads. It looks things up on make.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/make.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/make.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/make.com/whoami
