# Delete Slack file

Automatically delete Slack file on slack.com. Delete a Slack file that you own, by its id.

- Site: slack.com
- Address: `reduck/slack.com/delete_file`
- Updated: 2026-12-01 (v4)
- Author: Reduck AI (reduck)

## About

Use it to remove a file you shared. It deletes the file as you, and you cannot undo it. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/delete_file`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/delete_file
```

## Input

- `file` (string, required): File id (F…) to delete. Permanent.
- `channel` (string, required): Id of the channel or DM where the file was shared (C…/D…/G…). Get it from slack.com/list_channels.
- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com. Confirm with the user which workspace to target before running.

## Output

- `ok` (boolean, required)
- `file` (string, required)
- `channel` (string, optional)
- `workspace` (string, optional)

## FAQ

### What does "Delete Slack file" do?

Delete a file you own by its id (F…). Permanent. Returns the deleted file id. Requires login.

### How do I automatically delete Slack file on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/delete_file, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/delete_file

### Is there a slack.com API to delete Slack file?

You do not need one. "Delete Slack file" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: file, channel, workspaceDomain.

### What does it return?

It returns ok, file, channel, workspace.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It makes changes on slack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/delete_file, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/delete_file

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/delete_file
