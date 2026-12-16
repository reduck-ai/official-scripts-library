# Invite to Slack channel

Automatically invite to Slack channel on slack.com. Add one or more members to a Slack channel and see who was added and who failed.

- Site: slack.com
- Address: `reduck/slack.com/invite_to_channel`
- Updated: 2026-12-01 (v2)
- Author: Reduck AI (reduck)

## About

Give it the channel name or id and the users as handles or user ids. It adds them to the channel as you. The answer lists the users that were added and the ones that failed. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/invite_to_channel`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/invite_to_channel
```

## Input

- `users` (array, required): Members to add: @handles or user ids (U…).
- `channel` (string, required): Channel name/#name or id (C…).
- `workspaceDomain` (string, optional): Workspace host. Defaults to the active workspace.

## Output

- `ok` (boolean, required)
- `channel` (string, required)
- `invited` (array, required)
- `failed` (array, optional)

## FAQ

### What does "Invite to Slack channel" do?

Add one or more members to a channel, identified by channel name/id and users given as @handles or user ids (U…). Returns which users were added and any that failed. Requires login.

### How do I automatically invite to Slack channel on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/invite_to_channel, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/invite_to_channel

### Is there a slack.com API to invite to Slack channel?

You do not need one. "Invite to Slack channel" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: channel, users. Optional: workspaceDomain.

### What does it return?

It returns ok, failed, channel, invited.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It makes changes on slack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/invite_to_channel, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/invite_to_channel

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/invite_to_channel
