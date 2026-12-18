# Trello whoami (signed-in account)

Check which Trello account this browser is signed in to: username, full name, email and member id.

- Site: trello.com
- Address: `reduck/trello.com/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Trello scripts. If the browser is signed out, the run fails and asks you to sign in. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/trello.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/trello.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `id` (string | null, optional)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional)
- `username` (string | null, optional)

## FAQ

### What does "Trello whoami (signed-in account)" do?

Report which Trello account this browser is signed in as: the member id, username, full name and email. When the browser is not signed in to Trello, the run fails with a sign-in error that says to sign in and retry.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, name, email, userId, evidence, loggedIn, username.

### Do I need to be logged in to trello.com?

Yes. It acts as you on trello.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for trello.com.

### Does it change anything on trello.com, or only read data?

It only reads. It looks things up on trello.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/trello.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/trello.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/trello.com/whoami
