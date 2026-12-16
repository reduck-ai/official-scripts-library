# Search Slack messages

Automatically search Slack messages on slack.com. Search the messages of your Slack workspace, with Slack's search filters.

- Site: slack.com
- Address: `reduck/slack.com/search_messages`
- Updated: 2026-11-30 (v8)
- Author: Reduck AI (reduck)

## About

Use it to find a past message, a decision or a link. You can filter by person, channel, date or exact phrase, as in Slack's own search. Each call returns one page of results. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/search_messages`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/search_messages
```

## Input

- `query` (string, required): Search query, incl. Slack modifiers like from:@alice in:#general after:2026-01-01.
- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com, from slack.com/list_workspaces.
- `page` (integer, optional): 1-based page number.
- `sort` (string, optional): timestamp (newest or oldest first) or score (relevance).
- `count` (integer, optional): Results per page.
- `sortDir` (string, optional): Sort direction.

## Output

- `query` (string, required)
- `total` (integer, required)
- `matches` (array, required)
- `page` (integer, optional)
- `pageCount` (integer | null, optional)

## FAQ

### What does "Search Slack messages" do?

Full-text search across the workspace's messages, supporting Slack's modifiers (from:@user, in:#channel, before:/after:date, "exact phrase"). One page per call. Requires login.

### How do I automatically search Slack messages on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/search_messages, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/search_messages

### Is there a slack.com API to search Slack messages?

You do not need one. "Search Slack messages" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: query, workspaceDomain. Optional: page, sort, count, sortDir.

### What does it return?

It returns page, query, total, matches, pageCount.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It only reads. It looks things up on slack.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/search_messages, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/search_messages

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/search_messages
