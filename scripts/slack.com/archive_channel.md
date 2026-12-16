# Archive Slack channel

Automatically archive Slack channel on slack.com. Archive a Slack channel by its id.

- Site: slack.com
- Address: `reduck/slack.com/archive_channel`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Use it to clean up channels that are no longer used. An archived channel is read-only and hidden from the active list, and an admin can restore it. If the channel is already archived, nothing changes. You cannot archive the general channel. It archives the channel as you. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/archive_channel`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/archive_channel
```

## Input

- `channel` (string, required): Channel id (C…/G…). Get it from slack.com/list_channels.
- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com. Confirm with the user which workspace to target before running.

## Output

- `ok` (boolean, required)
- `channel` (string, required)
- `workspace` (string, required)
- `alreadyArchived` (boolean, required)

## FAQ

### What does "Archive Slack channel" do?

Archive a channel by id (C…/G…, from slack.com/list_channels) through the channel's settings. Archived channels are read-only and hidden from the active list (recoverable by an admin). Returns alreadyArchived true and changes nothing when it was archived before. The workspace's general channel cannot be archived. Requires login and the workspace host.

### How do I automatically archive Slack channel on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/archive_channel, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/archive_channel

### Is there a slack.com API to archive Slack channel?

You do not need one. "Archive Slack channel" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: channel, workspaceDomain.

### What does it return?

It returns ok, channel, workspace, alreadyArchived.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It makes changes on slack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/archive_channel, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/archive_channel

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/archive_channel
