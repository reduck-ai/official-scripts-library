# Vercel whoami (signed-in account)

Check which Vercel account this browser is signed in to, with its plan and teams.

- Site: vercel.com
- Address: `reduck/vercel.com/whoami`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Vercel scripts. You get the user id, email, username, plan, default team and each team with its role; other Vercel scripts take the team slug. If the browser is signed out, the run fails and asks you to sign in.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/vercel.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/vercel.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `plan` (string | null, optional)
- `email` (string | null, optional)
- `teams` (array, optional)
- `userId` (string | null, optional)
- `username` (string | null, optional)
- `workspace` (object | null, optional)
- `defaultTeamId` (string | null, optional)

## FAQ

### What does "Vercel whoami (signed-in account)" do?

Report which Vercel account this browser is signed in as: the user id, email, username, plan, default team and every team it belongs to with its role (the team slug other Vercel scripts take). When the browser is not signed in to Vercel, the run fails with a signed-out error asking you to sign in, so it can be used to check a session before running other Vercel scripts.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, plan, email, teams, userId, evidence, loggedIn, username, workspace, defaultTeamId.

### Do I need to be logged in to vercel.com?

Yes. It acts as you on vercel.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for vercel.com.

### Does it change anything on vercel.com, or only read data?

It only reads. It looks things up on vercel.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/vercel.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/vercel.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/vercel.com/whoami
