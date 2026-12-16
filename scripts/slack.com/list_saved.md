# List Slack saved items

Automatically list Slack saved items on slack.com. List the items in your Slack Saved view that are still in progress.

- Site: slack.com
- Address: `reduck/slack.com/list_saved`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Use it to see the messages you saved for later. You get the items as Slack returns them, with Slack's counts per view, and a cursor when there are more. Archived and completed items are not included. It needs a browser signed in to your Slack workspace.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/list_saved`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/list_saved
```

## Input

- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com.

## Output

- `items` (array, required)
- `counts` (object | null, optional)
- `nextCursor` (string | null, optional)

## FAQ

### What does "List Slack saved items" do?

List the items in your Slack Saved view (in progress, not archived or completed), as Slack returns them, with Slack's counts per view and a cursor when there are more. Requires login and the workspace host.

### How do I automatically list Slack saved items on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/list_saved, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/list_saved

### Is there a slack.com API to list Slack saved items?

You do not need one. "List Slack saved items" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: workspaceDomain.

### What does it return?

It returns items, counts, nextCursor.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It only reads. It looks things up on slack.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/list_saved, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/list_saved

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/list_saved
