# Drata whoami (signed-in account)

Check which Drata account this browser is signed in to, with its roles and workspace.

- Site: drata.com
- Address: `reduck/drata.com/whoami`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Drata scripts. If the browser is signed out, the run fails and asks you to sign in to Drata.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/drata.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/drata.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `roles` (array, optional)
- `region` (string | null, optional)
- `userId` (string | null, optional)
- `lastName` (string | null, optional)
- `firstName` (string | null, optional)
- `workspace` (object | null, optional)
- `accountType` (string | null, optional)
- `workspaceSlug` (string | null, optional)

## FAQ

### What does "Drata whoami (signed-in account)" do?

Report which Drata account this browser is signed in as: the user id, email, name, roles, account type, and the workspace and region the app opened. When the browser is signed out, the run fails with a signed-out error asking you to sign in to Drata.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, roles, region, userId, evidence, lastName, loggedIn, firstName, workspace, accountType, workspaceSlug.

### Do I need to be logged in to drata.com?

Yes. It acts as you on drata.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for drata.com.

### Does it change anything on drata.com, or only read data?

It only reads. It looks things up on drata.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/drata.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/drata.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/drata.com/whoami
