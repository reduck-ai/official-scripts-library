# Edit Slack message

Automatically edit Slack message on slack.com. Edit the text of one of your own Slack messages.

- Site: slack.com
- Address: `reduck/slack.com/update_message`
- Updated: 2026-12-01 (v6)
- Author: Reduck AI (reduck)

## About

Give the channel and the message's timestamp id, with the new text. It replaces the text of the message as you, and you get the channel, the id and the new text. You can edit only your own messages. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/update_message`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/update_message
```

## Input

- `ts` (string, required): The message's ts.
- `text` (string, required): New message text.
- `channel` (string, required): Channel or DM id (C…/D…/G…). Get it from slack.com/list_channels.
- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com. Confirm with the user which workspace to target before running.

## Output

- `ok` (boolean, required)
- `ts` (string, required)
- `channel` (string, required)
- `text` (string | null, optional)
- `workspace` (string, optional)

## FAQ

### What does "Edit Slack message" do?

Edit one of your own messages by channel (name or id) and message ts, replacing its text. Returns the channel, ts and new text. Requires login.

### How do I automatically edit Slack message on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/update_message, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/update_message

### Is there a slack.com API to edit Slack message?

You do not need one. "Edit Slack message" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: channel, ts, text, workspaceDomain.

### What does it return?

It returns ok, ts, text, channel, workspace.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It makes changes on slack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/update_message, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/update_message

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/update_message
