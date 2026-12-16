# Set Slack Do-Not-Disturb

Automatically set Slack Do-Not-Disturb on slack.com. Pause your Slack notifications for a number of minutes, or turn them on again.

- Site: slack.com
- Address: `reduck/slack.com/set_dnd`
- Updated: 2026-12-01 (v4)
- Author: Reduck AI (reduck)

## About

Use it to stay focused during a meeting or a work block. Give the number of minutes, or 0 to resume notifications. It returns the snooze state and its end time. It changes this setting on your account. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/set_dnd`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/set_dnd
```

## Input

- `minutes` (integer, required): Minutes to snooze. 0 ends the current snooze.
- `workspaceDomain` (string, optional): Workspace host, e.g. acme.slack.com. Defaults to the active workspace.

## Output

- `ok` (boolean, required)
- `snoozeEnabled` (boolean, required)
- `snoozeEndtime` (integer | null, optional)

## FAQ

### What does "Set Slack Do-Not-Disturb" do?

Pause Slack notifications for N minutes, or resume them with minutes = 0. Returns the snooze state and end time. Requires login.

### How do I automatically set Slack Do-Not-Disturb on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/set_dnd, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/set_dnd

### Is there a slack.com API to set Slack Do-Not-Disturb?

You do not need one. "Set Slack Do-Not-Disturb" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: minutes. Optional: workspaceDomain.

### What does it return?

It returns ok, snoozeEnabled, snoozeEndtime.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It makes changes on slack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/set_dnd, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/set_dnd

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/set_dnd
