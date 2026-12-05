# Dealroom whoami

Check which Dealroom account this browser is signed in to: email, name and user id.

- Site: dealroom.co
- Address: `reduck/dealroom.co/whoami`
- Updated: 2026-11-30 (v10)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Dealroom scripts. If the browser is signed out, the run fails and asks you to sign in to app.dealroom.co. It needs a browser signed in to Dealroom.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dealroom.co/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dealroom.co/whoami
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `id` (string | null, optional): Dealroom user id
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional): Dealroom user id (whoami format)

## FAQ

### What does "Dealroom whoami" do?

Report which Dealroom account this browser is signed in as: email, name and user id. When the browser is signed out of Dealroom, the run fails with a signed-out error asking you to sign in to app.dealroom.co.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, name, email, userId, loggedIn.

### Do I need to be logged in to dealroom.co?

Yes. It acts as you on dealroom.co: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for dealroom.co.

### Does it change anything on dealroom.co, or only read data?

It only reads. It looks things up on dealroom.co and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dealroom.co/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dealroom.co/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dealroom.co/whoami
