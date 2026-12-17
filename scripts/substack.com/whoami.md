# Substack whoami (signed-in account)

Check which Substack account this browser is signed in to: handle, name, email and user id.

- Site: substack.com
- Address: `reduck/substack.com/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Substack scripts. If the browser is signed out, the run fails and asks you to sign in to Substack. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/substack.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/substack.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `handle` (string | null, optional)
- `userId` (string | null, optional)
- `username` (string | null, optional)

## FAQ

### What does "Substack whoami (signed-in account)" do?

Report which Substack account this browser is signed in as: the @handle, display name, email and numeric user id. When the browser is signed out, the run fails with a signed-out error that says to sign in to Substack.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, handle, userId, evidence, loggedIn, username.

### Do I need to be logged in to substack.com?

Yes. It acts as you on substack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for substack.com.

### Does it change anything on substack.com, or only read data?

It only reads. It looks things up on substack.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/substack.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/substack.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/substack.com/whoami
