# Get current Asana user

Automatically get current Asana user on asana.com. Check which Asana account this browser is signed in to: name, email and user id.

- Site: asana.com
- Address: `reduck/asana.com/get_current_user`
- Updated: 2026-11-30 (v7)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Asana scripts. If the browser is signed out, the run fails and asks you to sign in. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asana.com/get_current_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asana.com/get_current_user
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `gid` (string | null, optional)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional)

## FAQ

### What does "Get current Asana user" do?

Report which Asana account this browser is signed in as: name, email and user gid. When the browser is not signed in to Asana, the run fails with a signed-out error that says to sign in, so it can be used to check a session before running other Asana scripts.

### How do I automatically get current Asana user on asana.com?

Ask an AI agent connected to Reduck to run reduck/asana.com/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asana.com/get_current_user

### Is there a asana.com API to get current Asana user?

You do not need one. "Get current Asana user" drives the real asana.com pages in a browser, so it works whether or not asana.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns gid, name, email, userId, loggedIn.

### Do I need to be logged in to asana.com?

Yes. It acts as you on asana.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for asana.com.

### Does it change anything on asana.com, or only read data?

It only reads. It looks things up on asana.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asana.com/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asana.com/get_current_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asana.com/get_current_user
