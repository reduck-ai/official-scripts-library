# GitHub whoami (signed-in account)

Check which GitHub account this browser is signed in to: username, display name and avatar.

- Site: github.com
- Address: `reduck/github.com/whoami`
- Updated: 2026-11-30 (v3)
- Author: Reduck AI (reduck)

## About

A quick check to run before other GitHub scripts. If the browser is signed out, the run fails and asks you to sign in. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/github.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/github.com/whoami
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `login` (string | null, optional)
- `username` (string | null, optional)
- `avatarUrl` (string | null, optional)

## FAQ

### What does "GitHub whoami (signed-in account)" do?

Report which GitHub account this browser is signed in as: the login (username), display name and avatar URL. Fails with a sign-in error when the browser is not signed in to GitHub.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, login, loggedIn, username, avatarUrl.

### Do I need to be logged in to github.com?

Yes. It acts as you on github.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for github.com.

### Does it change anything on github.com, or only read data?

It only reads. It looks things up on github.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/github.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/github.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/github.com/whoami
