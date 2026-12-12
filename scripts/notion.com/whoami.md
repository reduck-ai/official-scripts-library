# Notion whoami (signed-in account)

Check which Notion account this browser is signed in to, with its workspaces.

- Site: notion.com
- Address: `reduck/notion.com/whoami`
- Updated: 2026-11-30 (v4)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Notion scripts. You get the user id, email, name and the workspaces of the account. If the browser is signed out, the run stops with a sign-in error.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/notion.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/notion.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional)
- `workspace` (object | null, optional)
- `workspaces` (array, optional)
- `currentWorkspace` (string | null, optional)

## FAQ

### What does "Notion whoami (signed-in account)" do?

Report which Notion account this browser is signed in as: the user id, email and name, plus the workspaces it belongs to. When the browser is signed out of Notion, it stops with a sign-in error instead of returning an answer.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, userId, evidence, loggedIn, workspace, workspaces, currentWorkspace.

### Do I need to be logged in to notion.com?

Yes. It acts as you on notion.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for notion.com.

### Does it change anything on notion.com, or only read data?

It only reads. It looks things up on notion.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/notion.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/notion.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/notion.com/whoami
