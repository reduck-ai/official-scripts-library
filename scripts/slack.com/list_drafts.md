# List Slack drafts

Automatically list Slack drafts on slack.com. List your unsent Slack message drafts, with their channels and text.

- Site: slack.com
- Address: `reduck/slack.com/list_drafts`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Use it to find messages you started and did not send. Each draft has its id, the channel or channels it is for, and its text. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/list_drafts`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/list_drafts
```

## Input

- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com.

## Output

- `drafts` (array, required)
- `nextCursor` (string | null, optional)

## FAQ

### What does "List Slack drafts" do?

List your unsent message drafts. Returns each draft's id, destination channel(s) and text. Requires login.

### How do I automatically list Slack drafts on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/list_drafts, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/list_drafts

### Is there a slack.com API to list Slack drafts?

You do not need one. "List Slack drafts" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: workspaceDomain.

### What does it return?

It returns drafts, nextCursor.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It only reads. It looks things up on slack.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/list_drafts, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/list_drafts

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/list_drafts
