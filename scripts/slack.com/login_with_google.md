# Slack login (Google SSO)

Sign in to a Slack workspace with your Google account and open it.

- Site: slack.com
- Address: `reduck/slack.com/login_with_google`
- Updated: 2026-12-01 (v10)
- Author: Reduck AI (reduck)

## About

Use it before other Slack scripts when the browser is signed out. Give it the workspace name, as in myteam for myteam.slack.com, and optionally which Google account to use. It goes through Google's account chooser and consent screens. Your Google account must already have access to the workspace.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/login_with_google
```

## Input

- `workspace` (string, required): Slack workspace subdomain to open, e.g. "myteam" for myteam.slack.com. Must be one your Google account can access.
- `email` (string, optional): Google account to pick in the chooser. Omit to use the first/only account.

## Output

- `url` (string, required)
- `loggedIn` (boolean, required)
- `workspace` (string, required)
- `teamId` (string | null, optional)
- `userId` (string | null, optional)
- `account` (string | null, optional)
- `already` (boolean, optional)

## FAQ

### What does "Slack login (Google SSO)" do?

Log into a Slack workspace using Sign in with Google, then open that workspace. Handles Google's account chooser and consent along the way. Pass the workspace subdomain (e.g. "myteam" for myteam.slack.com) and optionally which Google account to use; your Google account must already have access to the workspace.

### What information do I need to provide?

Required: workspace. Optional: email.

### What does it return?

It returns url, teamId, userId, account, already, loggedIn, workspace.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It makes changes on slack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/login_with_google
