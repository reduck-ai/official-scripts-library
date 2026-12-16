# Remove member from Slack channel

Automatically remove member from Slack channel on slack.com. Remove a member from a Slack channel.

- Site: slack.com
- Address: `reduck/slack.com/kick_from_channel`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Give it the channel name or id and the member's handle or id. It removes the member as you and returns the channel and the removed user. You must have the permission to remove members from that channel. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/kick_from_channel`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/kick_from_channel
```

## Input

- `user` (string, required): User @handle or id (U…) to remove.
- `channel` (string, required): Channel name/#name or id (C…).
- `workspaceDomain` (string, optional): Workspace host, e.g. acme.slack.com. Defaults to the active workspace.

## Output

- `ok` (boolean, required)
- `user` (string, required)
- `channel` (string, required)

## FAQ

### What does "Remove member from Slack channel" do?

Remove (kick) a member from a channel, by channel name/id and user @handle or id (U…). Requires login and permission. Returns the channel and removed user.

### How do I automatically remove member from Slack channel on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/kick_from_channel, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/kick_from_channel

### Is there a slack.com API to remove member from Slack channel?

You do not need one. "Remove member from Slack channel" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: channel, user. Optional: workspaceDomain.

### What does it return?

It returns ok, user, channel.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It makes changes on slack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/kick_from_channel, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/kick_from_channel

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/kick_from_channel
