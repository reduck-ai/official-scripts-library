# Linear whoami (signed-in account)

Check which Linear account this browser is signed in to: name, email and workspace.

- Site: linear.app
- Address: `reduck/linear.app/whoami`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Linear scripts. You can also give a workspace link to read that workspace; a workspace that the account is not in fails with a clear error. If the browser is signed out, the run fails and asks you to sign in to linear.app.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/linear.app/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/linear.app/whoami
```

## Input

- `workspaceUrl` (string, optional): Workspace slug (from its Linear URL). Defaults to whatever workspace the account lands on.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `workspace` (string | null, optional): Workspace slug the profile page opened in

## FAQ

### What does "Linear whoami (signed-in account)" do?

Report which Linear account this browser is signed in as: name, email and the workspace slug. Optionally pass `workspaceUrl` to read a specific workspace; a workspace this account does not belong to fails with an error that says so. When the browser is signed out of Linear, the run fails with a signed-out error asking you to sign in to linear.app.

### What information do I need to provide?

Optional: workspaceUrl.

### What does it return?

It returns name, email, loggedIn, workspace.

### Do I need to be logged in to linear.app?

Yes. It acts as you on linear.app: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for linear.app.

### Does it change anything on linear.app, or only read data?

It only reads. It looks things up on linear.app and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/linear.app/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/linear.app/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/linear.app/whoami
