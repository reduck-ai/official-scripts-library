# Get Slack Do-Not-Disturb

Automatically get Slack Do-Not-Disturb on slack.com. Check the Slack Do Not Disturb state of you or another user: on or off, its schedule and any active snooze.

- Site: slack.com
- Address: `reduck/slack.com/get_dnd`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Use it to know if a person can get notifications now, before you send a message. You get whether Do Not Disturb is on, its scheduled hours and any snooze in progress. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/get_dnd`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/get_dnd
```

## Input

- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com.
- `user` (string, optional): Member id (U… or W…) to read. Leave out to read your own. Get it from slack.com/list_members.

## Output

- `dndEnabled` (boolean, required)
- `nextEnd` (integer | null, optional)
- `nextStart` (integer | null, optional)
- `snoozeEnabled` (boolean | null, optional)
- `snoozeEndtime` (integer | null, optional)

## FAQ

### What does "Get Slack Do-Not-Disturb" do?

Get your (or another user's) Do-Not-Disturb state: whether DND is on, its scheduled window, and any active snooze. Requires login.

### How do I automatically get Slack Do-Not-Disturb on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/get_dnd, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/get_dnd

### Is there a slack.com API to get Slack Do-Not-Disturb?

You do not need one. "Get Slack Do-Not-Disturb" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: workspaceDomain. Optional: user.

### What does it return?

It returns nextEnd, nextStart, dndEnabled, snoozeEnabled, snoozeEndtime.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It only reads. It looks things up on slack.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/get_dnd, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/get_dnd

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/get_dnd
