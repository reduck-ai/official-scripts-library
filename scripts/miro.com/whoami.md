# Miro whoami (signed-in account)

Check which Miro account this browser is signed in to, with its teams.

- Site: miro.com
- Address: `reduck/miro.com/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Miro scripts. You get the user id, email, name, the team in use and each team the account belongs to. If the browser is signed out or the session expired, the run fails and asks you to sign in to Miro.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/miro.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/miro.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `teams` (array, optional)
- `userId` (string | null, optional)
- `workspace` (object | null, optional)

## FAQ

### What does "Miro whoami (signed-in account)" do?

Report which Miro account this browser is signed in as: the user id, email, name, the team in use, and every team it belongs to. When the browser is signed out or the session expired, the run fails with a signed-out error asking you to sign in to Miro.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, teams, userId, evidence, loggedIn, workspace.

### Do I need to be logged in to miro.com?

Yes. It acts as you on miro.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for miro.com.

### Does it change anything on miro.com, or only read data?

It only reads. It looks things up on miro.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/miro.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/miro.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/miro.com/whoami
