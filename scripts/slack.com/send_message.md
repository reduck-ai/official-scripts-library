# Send Slack message

Automatically send Slack message on slack.com. Post a message to a Slack channel, a DM or a thread.

- Site: slack.com
- Address: `reduck/slack.com/send_message`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

Use it to send updates or alerts from an agent. Give a channel name or id, or a user for a direct message. You can reply inside a thread and also send the reply to the channel. It posts as you and gives back the message's link. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/send_message`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/send_message
```

## Input

- `text` (string, required): Message text (supports Slack mrkdwn).
- `channel` (string, required): Channel or DM id (C…/G…/D…). Get it from slack.com/list_channels or slack.com/list_dms.
- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com. Confirm with the user which workspace to target before running.
- `threadTs` (string, optional): Parent message ts to reply in its thread.
- `broadcast` (boolean, optional): When replying in a thread, also post to the channel.

## Output

- `ok` (boolean, required)
- `ts` (string, required)
- `channel` (string, required)
- `permalink` (string | null, optional)
- `workspace` (string, optional)

## FAQ

### What does "Send Slack message" do?

Post a message to a channel or DM, identified by name ('social', '#social'), channel/DM id (C…/D…), or a user (@handle or U…) for a direct message. Pass threadTs to reply inside a thread (with broadcast to also send it to the channel). Returns the new message ts, channel id and permalink. Requires login.

### How do I automatically send Slack message on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/send_message, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/send_message

### Is there a slack.com API to send Slack message?

You do not need one. "Send Slack message" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: channel, text, workspaceDomain. Optional: threadTs, broadcast.

### What does it return?

It returns ok, ts, channel, permalink, workspace.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It makes changes on slack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/send_message, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/send_message

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/send_message
