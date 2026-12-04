# Cursor whoami (signed-in account)

Check which Cursor account this browser is signed in to: user id, email, name, plan and team.

- Site: cursor.com
- Address: `reduck/cursor.com/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Cursor scripts. If no account is signed in, or the session expired, the run fails with a signed-out error. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cursor.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cursor.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `teamId` (number | null, optional)
- `userId` (string | null, optional)
- `workspace` (object | null, optional)
- `membershipType` (string | null, optional)

## FAQ

### What does "Cursor whoami (signed-in account)" do?

Report which Cursor account this browser is signed in as: the user id, email, name, plan (membership type) and team id. Fails with a signed-out error when no Cursor account is signed in, including an expired session, so it can be used to check a session before running other Cursor scripts.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, teamId, userId, evidence, loggedIn, workspace, membershipType.

### Do I need to be logged in to cursor.com?

Yes. It acts as you on cursor.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for cursor.com.

### Does it change anything on cursor.com, or only read data?

It only reads. It looks things up on cursor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cursor.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cursor.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cursor.com/whoami
