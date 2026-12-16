# List Slack channel bookmarks

Automatically list Slack channel bookmarks on slack.com. List the bookmarks pinned to the header of a Slack channel.

- Site: slack.com
- Address: `reduck/slack.com/list_bookmarks`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Give it the channel by name or id. Use it to find the key links of a channel. You get each bookmark's title, link and type. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/list_bookmarks`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/list_bookmarks
```

## Input

- `channel` (string, required): Channel id (C… or G…). Get it from slack.com/list_channels.
- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com.

## Output

- `channel` (string, required)
- `bookmarks` (array, required)

## FAQ

### What does "List Slack channel bookmarks" do?

List a channel's bookmarks (the links pinned to its header) by channel name or id. Returns each bookmark's id, title, link and type. Requires login.

### How do I automatically list Slack channel bookmarks on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/list_bookmarks, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/list_bookmarks

### Is there a slack.com API to list Slack channel bookmarks?

You do not need one. "List Slack channel bookmarks" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: channel, workspaceDomain.

### What does it return?

It returns channel, bookmarks.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It only reads. It looks things up on slack.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/list_bookmarks, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/list_bookmarks

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/list_bookmarks
