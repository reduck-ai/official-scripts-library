# Leave Slack channel

Automatically leave Slack channel on slack.com. Leave a Slack channel.

- Site: slack.com
- Address: `reduck/slack.com/leave_channel`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Use it to clean up the channels you follow. Give the channel name or id. It leaves the channel as you and returns the channel's id. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/leave_channel`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/leave_channel
```

## Input

- `channel` (string, required): Channel id (C… or G…). Get it from slack.com/list_channels.
- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com.

## Output

- `ok` (boolean, required)
- `channel` (string, required)

## FAQ

### What does "Leave Slack channel" do?

Leave a channel (by name or id). Returns the channel id. Requires login.

### How do I automatically leave Slack channel on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/leave_channel, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/leave_channel

### Is there a slack.com API to leave Slack channel?

You do not need one. "Leave Slack channel" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: channel, workspaceDomain.

### What does it return?

It returns ok, channel.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It makes changes on slack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/leave_channel, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/leave_channel

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/leave_channel
