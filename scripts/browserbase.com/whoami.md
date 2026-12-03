# Browserbase whoami (signed-in account)

Check which Browserbase account this browser is signed in to, with its organizations and roles.

- Site: browserbase.com
- Address: `reduck/browserbase.com/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

You get the user id, email, name, account creation date, and each organization with its slug and your role. Other Browserbase scripts take that slug. If the browser is signed out, the run fails. It needs a browser signed in to Browserbase.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/browserbase.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/browserbase.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional)
- `createdAt` (string | null, optional)
- `workspace` (object | null, optional)
- `organizations` (array, optional)

## FAQ

### What does "Browserbase whoami (signed-in account)" do?

Report which Browserbase account this browser is signed in as: the user id, email, name, account creation date, and every organization it belongs to with its slug (the org other Browserbase scripts take) and role. Fails with a sign-in error when the browser is not signed in to Browserbase.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, userId, evidence, loggedIn, createdAt, workspace, organizations.

### Do I need to be logged in to browserbase.com?

Yes. It acts as you on browserbase.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for browserbase.com.

### Does it change anything on browserbase.com, or only read data?

It only reads. It looks things up on browserbase.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/browserbase.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/browserbase.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/browserbase.com/whoami
