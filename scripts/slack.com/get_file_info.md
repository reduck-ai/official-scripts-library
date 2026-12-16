# Get Slack file info

Automatically get Slack file info on slack.com. Get the details of a Slack file: name, type, size, uploader, date and links.

- Site: slack.com
- Address: `reduck/slack.com/get_file_info`
- Updated: 2026-12-01 (v4)
- Author: Reduck AI (reduck)

## About

Give it the file id. Use it to find who shared a file and to get its link or download link. It only reads data. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/get_file_info`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/get_file_info
```

## Input

- `file` (string, required): File id (F…), e.g. from slack.com/list_files.
- `workspaceDomain` (string, required): Workspace host, e.g. acme.slack.com.

## Output

- `id` (string, required)
- `name` (string | null, optional)
- `size` (integer | null, optional)
- `user` (string | null, optional)
- `title` (string | null, optional)
- `created` (integer | null, optional)
- `channels` (array, optional)
- `filetype` (string | null, optional)
- `permalink` (string | null, optional)
- `urlPrivate` (string | null, optional)

## FAQ

### What does "Get Slack file info" do?

Get metadata for a file by its id (F…): name, title, type, size, uploader, timestamp, and permalink/download URLs. Requires login.

### How do I automatically get Slack file info on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/get_file_info, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/get_file_info

### Is there a slack.com API to get Slack file info?

You do not need one. "Get Slack file info" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: file, workspaceDomain.

### What does it return?

It returns id, name, size, user, title, created, channels, filetype, permalink, urlPrivate.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It only reads. It looks things up on slack.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/get_file_info, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/get_file_info

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/get_file_info
