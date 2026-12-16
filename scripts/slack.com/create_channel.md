# Create Slack channel

Automatically create Slack channel on slack.com. Create a new Slack channel, public or private, and get its id and name.

- Site: slack.com
- Address: `reduck/slack.com/create_channel`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

Use it to set up a channel for a project or a team. Slack's naming rules apply: the name is made lowercase and spaces become hyphens, so 'test 123' becomes 'test-123'. It creates the channel as you. It needs a browser signed in to Slack, with permission to create channels.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/create_channel`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/create_channel
```

## Input

- `name` (string, required): Channel name. Slack normalizes it (lowercase, hyphens, max 80 chars); the output gives the name Slack kept.
- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com. Confirm with the user which workspace to target before running.
- `isPrivate` (boolean, optional): Create a private channel.

## Output

- `id` (string, required)
- `ok` (boolean, required)
- `name` (string, required)
- `workspace` (string, optional)
- `is_private` (boolean, optional)

## FAQ

### What does "Create Slack channel" do?

Create a new channel. The name is normalized to Slack's rules (lowercased, spaces/invalid chars → hyphens, max 80 chars) so 'test 123' becomes 'test-123'. Pass isPrivate for a private channel. Returns the new channel's id and (normalized) name. Requires login (and permission to create channels).

### How do I automatically create Slack channel on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/create_channel, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/create_channel

### Is there a slack.com API to create Slack channel?

You do not need one. "Create Slack channel" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: name, workspaceDomain. Optional: isPrivate.

### What does it return?

It returns id, ok, name, workspace, is_private.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It makes changes on slack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/create_channel, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/create_channel

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/create_channel
