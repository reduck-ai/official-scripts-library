# Canva whoami (signed-in account)

Check which Canva account this browser is signed in to: user id, email, display name and username.

- Site: canva.com
- Address: `reduck/canva.com/whoami`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Canva scripts. If the browser is signed out, the run fails with a signed-out error. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canva.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canva.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional)
- `username` (string | null, optional)
- `displayName` (string | null, optional)

## FAQ

### What does "Canva whoami (signed-in account)" do?

Report which Canva account this browser is signed in as: the user id, email, display name and username. Fails with a signed-out error when the browser is not signed in to Canva.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, userId, evidence, loggedIn, username, displayName.

### Do I need to be logged in to canva.com?

Yes. It acts as you on canva.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for canva.com.

### Does it change anything on canva.com, or only read data?

It only reads. It looks things up on canva.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canva.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canva.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canva.com/whoami
