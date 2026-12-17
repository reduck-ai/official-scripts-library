# Threads whoami (signed-in account)

Check which Threads account this browser is signed in to: user id and username.

- Site: threads.com
- Address: `reduck/threads.com/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Threads scripts. If the browser is signed out, the run fails and asks you to sign in to threads.com. It needs a browser signed in to Threads.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/threads.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/threads.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `id` (string | null, optional)
- `userId` (string | null, optional)
- `username` (string | null, optional)

## FAQ

### What does "Threads whoami (signed-in account)" do?

Report which Threads account this browser is signed in as: the user id and @username. When the browser is signed out of Threads, the run fails with a signed-out error asking you to sign in to threads.com.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, userId, evidence, loggedIn, username.

### Do I need to be logged in to threads.com?

Yes. It acts as you on threads.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for threads.com.

### Does it change anything on threads.com, or only read data?

It only reads. It looks things up on threads.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/threads.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/threads.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/threads.com/whoami
