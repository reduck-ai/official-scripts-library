# Slack whoami (signed-in account)

Check which Slack account this browser is signed in to: name, email, user id and workspace.

- Site: slack.com
- Address: `reduck/slack.com/whoami`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Slack scripts. The workspace is the one this browser used last. If the browser is signed out, the run fails and asks you to sign in to app.slack.com.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slack.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slack.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `team` (string | null, optional)
- `email` (string | null, optional)
- `teamId` (string | null, optional)
- `userId` (string | null, optional)
- `teamUrl` (string | null, optional)
- `workspace` (object, optional)

## FAQ

### What does "Slack whoami (signed-in account)" do?

Report which Slack account this browser is signed in as: the user's name, email, user id and the workspace the app opens (the one this browser last used). If the browser is not signed in to Slack, the run fails with a signed-out error that asks you to sign in to app.slack.com; loggedIn is true on every answer.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, team, email, teamId, userId, teamUrl, evidence, loggedIn, workspace.

### Do I need to be logged in to slack.com?

Yes. It acts as you on slack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for slack.com.

### Does it change anything on slack.com, or only read data?

It only reads. It looks things up on slack.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slack.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slack.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slack.com/whoami
