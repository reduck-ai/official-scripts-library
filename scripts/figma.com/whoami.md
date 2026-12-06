# Figma whoami (signed-in account)

Check which Figma account this browser is signed in to: name, email and user id.

- Site: figma.com
- Address: `reduck/figma.com/whoami`
- Updated: 2026-11-30 (v4)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Figma scripts. If the browser is signed out, the run fails and asks you to sign in to figma.com. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/figma.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/figma.com/whoami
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

### What does "Figma whoami (signed-in account)" do?

Report which Figma account this browser is signed in as: the user id, email and name. When the browser is signed out of Figma, the run fails with a signed-out error asking you to sign in to figma.com.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, name, email, userId, evidence, loggedIn.

### Do I need to be logged in to figma.com?

Yes. It acts as you on figma.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for figma.com.

### Does it change anything on figma.com, or only read data?

It only reads. It looks things up on figma.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/figma.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/figma.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/figma.com/whoami
