# Save (star) Slack message

Automatically save (star) Slack message on slack.com. Save a Slack message for later, so it shows in your Saved items.

- Site: slack.com
- Address: `reduck/slack.com/star_message`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Give it the channel name or id and the message's timestamp. Use it to keep track of messages you must come back to. It saves the message as you. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/star_message`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/star_message
```

## Input

- `ts` (string, required): The message's ts.
- `channel` (string, required): Channel or DM id (C…/D…/G…). Get it from slack.com/list_channels.
- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com. Confirm with the user which workspace to target before running.

## Output

- `ok` (boolean, required)
- `ts` (string, required)
- `channel` (string, required)
- `workspace` (string, optional)
- `alreadySaved` (boolean, optional): True when the message was already saved; nothing was changed.

## FAQ

### What does "Save (star) Slack message" do?

Save a message for later (adds it to your Saved items) by channel (name or id) and message ts. Requires login.

### How do I automatically save (star) Slack message on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/star_message, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/star_message

### Is there a slack.com API to save (star) Slack message?

You do not need one. "Save (star) Slack message" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: channel, ts, workspaceDomain.

### What does it return?

It returns ok, ts, channel, workspace, alreadySaved.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It makes changes on slack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/star_message, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/star_message

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/star_message
