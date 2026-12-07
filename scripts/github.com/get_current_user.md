# Get current GitHub user

Automatically get current GitHub user on github.com. Check which GitHub account this browser is signed in to: login, display name and avatar.

- Site: github.com
- Address: `reduck/github.com/get_current_user`
- Updated: 2026-12-01 (v7)
- Author: Reduck AI (reduck)

## About

A quick check to run before other GitHub scripts. If the browser is signed out, the run fails and asks you to sign in to github.com. It needs a browser signed in to GitHub.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/github.com/get_current_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/github.com/get_current_user
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `login` (string | null, optional)
- `avatarUrl` (string | null, optional)

## FAQ

### What does "Get current GitHub user" do?

Report which GitHub account this browser is signed in as: the login, display name and avatar URL. When the browser is signed out of GitHub, the run fails with a signed-out error asking you to sign in to github.com.

### How do I automatically get current GitHub user on github.com?

Ask an AI agent connected to Reduck to run reduck/github.com/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/github.com/get_current_user

### Is there a github.com API to get current GitHub user?

You do not need one. "Get current GitHub user" drives the real github.com pages in a browser, so it works whether or not github.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, login, loggedIn, avatarUrl.

### Do I need to be logged in to github.com?

Yes. It acts as you on github.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for github.com.

### Does it change anything on github.com, or only read data?

It only reads. It looks things up on github.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/github.com/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/github.com/get_current_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/github.com/get_current_user
