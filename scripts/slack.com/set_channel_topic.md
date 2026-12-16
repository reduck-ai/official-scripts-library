# Set Slack channel topic

Automatically set Slack channel topic on slack.com. Set or clear the topic of a Slack channel by its name or id.

- Site: slack.com
- Address: `reduck/slack.com/set_channel_topic`
- Updated: 2026-12-01 (v6)
- Author: Reduck AI (reduck)

## About

The topic is the short line in the channel header. It changes the topic as you. A topic can have 250 characters at most, and a longer one is refused before any change. Give an empty text to clear it. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/set_channel_topic`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/set_channel_topic
```

## Input

- `topic` (string, required): New topic text, up to 250 characters (empty clears).
- `channel` (string, required): Channel id (C…/G…). Get it from slack.com/list_channels.
- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com. Confirm with the user which workspace to target before running.

## Output

- `ok` (boolean, required)
- `channel` (string, required)
- `topic` (string | null, optional)
- `unchanged` (boolean, optional)
- `workspace` (string, optional)

## FAQ

### What does "Set Slack channel topic" do?

Set a channel's topic (the short line shown in the header) by name or id. Topics are limited to 250 characters, and a longer one is refused up front rather than part-way through. Pass an empty string to clear the topic. Returns the applied topic. Requires login.

### How do I automatically set Slack channel topic on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/set_channel_topic, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/set_channel_topic

### Is there a slack.com API to set Slack channel topic?

You do not need one. "Set Slack channel topic" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: channel, topic, workspaceDomain.

### What does it return?

It returns ok, topic, channel, unchanged, workspace.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It makes changes on slack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/set_channel_topic, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/set_channel_topic

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/set_channel_topic
