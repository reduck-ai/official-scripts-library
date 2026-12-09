# Invite user(s) to Linear workspace

Automatically invite user(s) to Linear workspace on linear.app. Invite one or more teammates to a Linear workspace by email.

- Site: linear.app
- Address: `reduck/linear.app/create_user`
- Updated: 2026-11-30 (v9)
- Author: Reduck AI (reduck)

## About

It sends invitations as you, and each person joins with the workspace's default role. It does not set a role for each member. If an address is outside the workspace's domain, it confirms the invitation anyway. It needs a browser signed in to Linear.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/linear.app/create_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/linear.app/create_user
```

## Input

- `emails` (array, required): Email addresses to invite.
- `workspaceUrl` (string, optional): Workspace URL slug (e.g. 'acme'). Defaults to the active workspace.

## Output

- `invited` (array, required)
- `workspaceUrl` (string, required)

## Example output

Shape only: placeholder values generated from the output schema, not a real run.

```json
{
  "invited": [
    {}
  ],
  "workspaceUrl": "https://example.com/item/123"
}
```

## FAQ

### What does "Invite user(s) to Linear workspace" do?

Invite one or more teammates to a Linear workspace by email. Linear memberships are invitation-based, so this sends invitations rather than creating accounts. Everyone joins with the workspace's default role; per-member roles are a Business-plan feature and are not set here. If Linear warns that an address is outside the workspace's domain, the invitation is confirmed anyway. Defaults to the currently active workspace; pass workspaceUrl to target another. Requires being signed in to Linear.

### How do I automatically invite user(s) to Linear workspace on linear.app?

Ask an AI agent connected to Reduck to run reduck/linear.app/create_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/linear.app/create_user

### Is there a linear.app API to invite user(s) to Linear workspace?

You do not need one. "Invite user(s) to Linear workspace" drives the real linear.app pages in a browser, so it works whether or not linear.app offers an API for this.

### What information do I need to provide?

Required: emails. Optional: workspaceUrl.

### What does it return?

It returns invited, workspaceUrl.

### Do I need to be logged in to linear.app?

Yes. It acts as you on linear.app: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for linear.app.

### Does it change anything on linear.app, or only read data?

It makes changes on linear.app, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/linear.app/create_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/linear.app/create_user

### Who maintains it?

It is one of Reduck's official scripts.

### Is there a Linear API to invite teammates to a Linear workspace?

Not an official one you can use for this: it needs no Linear API key or OAuth app, only your signed-in browser. This script works as an unofficial Linear API for it: typed input, JSON output, callable from an AI agent over MCP, from the CLI, or over REST.

### How do I invite teammates to a Linear workspace programmatically?

Call this script with its arguments and read the JSON it returns. It drives Linear in a real browser session, so there is no API key to request and nothing to reverse-engineer yourself.

Source: https://reduck.ai/explore/scripts/reduck/linear.app/create_user
