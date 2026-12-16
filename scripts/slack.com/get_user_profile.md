# Get Slack user profile

Automatically get Slack user profile on slack.com. Get the full profile of one Slack member: name, title, email, timezone and status.

- Site: slack.com
- Address: `reduck/slack.com/get_user_profile`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Give a member id from List Slack members. You also see if the member is an admin, an owner, a bot or a guest. The email shows only when the workspace makes it visible. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/get_user_profile`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/get_user_profile
```

## Input

- `user` (string, required): Member id (U… or W…). Get it from slack.com/list_members.
- `workspaceDomain` (string, optional): Workspace host, e.g. acme.slack.com. Defaults to the active workspace.

## Output

- `id` (string, required)
- `tz` (string | null, optional)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `image` (string | null, optional)
- `phone` (string | null, optional)
- `title` (string | null, optional)
- `is_bot` (boolean, optional)
- `deleted` (boolean, optional)
- `is_admin` (boolean, optional)
- `is_owner` (boolean, optional)
- `tz_label` (string | null, optional)
- `real_name` (string | null, optional)
- `status_text` (string | null, optional)
- `display_name` (string | null, optional)
- `status_emoji` (string | null, optional)
- `is_restricted` (boolean, optional)
- `is_ultra_restricted` (boolean, optional)

## FAQ

### What does "Get Slack user profile" do?

Get one Slack member's full profile by member id (get it from List Slack members). Returns handle, real and display name, title, email (when visible), timezone, status and admin, owner, bot and guest flags. An id the workspace does not know is reported as such. Requires login.

### How do I automatically get Slack user profile on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/get_user_profile, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/get_user_profile

### Is there a slack.com API to get Slack user profile?

You do not need one. "Get Slack user profile" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Required: user. Optional: workspaceDomain.

### What does it return?

It returns id, tz, name, email, image, phone, title, is_bot, deleted, is_admin, is_owner, tz_label, real_name, status_text, display_name, status_emoji, is_restricted, is_ultra_restricted.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It only reads. It looks things up on slack.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/get_user_profile, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/get_user_profile

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/get_user_profile
