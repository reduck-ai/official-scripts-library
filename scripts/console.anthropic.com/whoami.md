# Anthropic Console whoami (signed-in account)

Check which Anthropic Console account this browser is signed in to, with its organizations and roles.

- Site: console.anthropic.com
- Address: `reduck/console.anthropic.com/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Anthropic Console scripts. You get the user's ids, email and name, the organization in use, and each organization the account belongs to with its role. If the browser is signed out, the run fails and asks you to sign in.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/console.anthropic.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/console.anthropic.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `uuid` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional)
- `workspace` (object | null, optional)
- `organizations` (array, optional)

## FAQ

### What does "Anthropic Console whoami (signed-in account)" do?

Report which Anthropic Console account this browser is signed in as: the user id, uuid, email, name, the organization in use, and every organization it belongs to with its role. When the browser is signed out, the run fails with a signed-out error asking you to sign in to the Anthropic Console.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, uuid, email, userId, evidence, loggedIn, workspace, organizations.

### Do I need to be logged in to console.anthropic.com?

Yes. It acts as you on console.anthropic.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for console.anthropic.com.

### Does it change anything on console.anthropic.com, or only read data?

It only reads. It looks things up on console.anthropic.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/console.anthropic.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/console.anthropic.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/console.anthropic.com/whoami
