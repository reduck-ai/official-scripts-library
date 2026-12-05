# Dust whoami (signed-in account)

Check which Dust account this browser is signed in to: user id, email, username and name.

- Site: dust.tt
- Address: `reduck/dust.tt/whoami`
- Updated: 2026-11-30 (v7)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Dust scripts. If the browser is signed out, the run fails and asks you to sign in to dust.tt. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dust.tt/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dust.tt/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `id` (string | null, optional): Dust user sId.
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional): Dust user sId.
- `username` (string | null, optional)

## FAQ

### What does "Dust whoami (signed-in account)" do?

Report which Dust account this browser is signed in as: the user id, email, username and name. When the browser is signed out of Dust, the run fails with a signed-out error asking you to sign in to dust.tt.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, name, email, userId, evidence, loggedIn, username.

### Do I need to be logged in to dust.tt?

Yes. It acts as you on dust.tt: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for dust.tt.

### Does it change anything on dust.tt, or only read data?

It only reads. It looks things up on dust.tt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dust.tt/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dust.tt/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dust.tt/whoami
