# Rename Slack channel

Automatically rename Slack channel on slack.com. Rename a Slack channel by its name or id.

- Site: slack.com
- Address: `reduck/slack.com/rename_channel`
- Updated: 2026-12-01 (v4)
- Author: Reduck AI (reduck)

## About

Use it to tidy up channel names in a workspace. The new name follows Slack's rules: lower case, with hyphens in place of spaces and other characters. It renames the channel as you and returns the channel id and new name. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/rename_channel`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/rename_channel
```

## Input

- `name` (string, required): New channel name. Slack normalizes it (lowercase, hyphens); the output gives the name Slack kept.
- `channel` (string, required): Channel id (C…/G…). Get it from slack.com/list_channels.
- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com. Confirm with the user which workspace to target before running.

## Output

- `ok` (boolean, required)
- `name` (string, required)
- `channel` (string, required)
- `unchanged` (boolean, optional)
- `workspace` (string, optional)
- `previousName` (string, optional)

## FAQ

### What does "Rename Slack channel" do?

Rename a channel (by name or id). The new name is normalized to Slack's rules (lowercased, spaces/invalid chars → hyphens). Returns the channel id and new name. Requires login.

### How do I automatically rename Slack channel on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/rename_channel, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/rename_channel

### Is there a slack.com API to rename Slack channel?

You do not need one. "Rename Slack channel" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: channel, name, workspaceDomain.

### What does it return?

It returns ok, name, channel, unchanged, workspace, previousName.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It makes changes on slack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/rename_channel, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/rename_channel

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/rename_channel
