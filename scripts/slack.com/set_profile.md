# Set Slack profile

Automatically set Slack profile on slack.com. Change your Slack display name, real name or phone, and get the saved profile back.

- Site: slack.com
- Address: `reduck/slack.com/set_profile`
- Updated: 2026-12-01 (v2)
- Author: Reduck AI (reduck)

## About

Only the fields you give change, and the script reads the profile again to confirm the update. It changes your own profile as you. Title and pronouns are not available, because workspace rules often control them. It needs a browser signed in to Slack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/set_profile`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/set_profile
```

## Input

- `phone` (string, optional): Phone number.
- `realName` (string, optional): Full/real name.
- `displayName` (string, optional): Display name (@-name shown to others).
- `workspaceDomain` (string, optional): Workspace host, e.g. acme.slack.com. Defaults to the active workspace.

## Output

- `ok` (boolean, required)
- `phone` (string | null, optional)
- `realName` (string | null, optional)
- `displayName` (string | null, optional)

## FAQ

### What does "Set Slack profile" do?

Update your own profile: display name, real name and/or phone. Only the fields you pass change; the update is read back and confirmed. Title and pronouns are governed by workspace policy and often not settable via the web session, so they are not exposed here. Requires login.

### How do I automatically set Slack profile on slack.com?

Ask an AI agent connected to Reduck to run reduck/slack.com/set_profile, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/set_profile

### Is there a slack.com API to set Slack profile?

You do not need one. "Set Slack profile" drives the real slack.com pages in a browser, so it works whether or not slack.com offers an API for this.

### What information do I need to provide?

Optional: phone, realName, displayName, workspaceDomain.

### What does it return?

It returns ok, phone, realName, displayName.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It makes changes on slack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/set_profile, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/set_profile

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/set_profile
