# Get current Pennylane user

Automatically get current Pennylane user on app.pennylane.com. Check which Pennylane account this browser is signed in to: email and name.

- Site: app.pennylane.com
- Address: `reduck/app.pennylane.com/get_current_user`
- Updated: 2026-11-30 (v4)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Pennylane scripts. If the browser is signed out, the run fails and asks you to sign in. It needs a browser signed in to Pennylane.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/app.pennylane.com/get_current_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/app.pennylane.com/get_current_user
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)

## FAQ

### What does "Get current Pennylane user" do?

Report which Pennylane account this browser is signed in as: email and name. When the browser is signed out, the run fails with a signed-out error that says to sign in to Pennylane.

### How do I automatically get current Pennylane user on app.pennylane.com?

Ask an AI agent connected to Reduck to run reduck/app.pennylane.com/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.pennylane.com/get_current_user

### Is there a app.pennylane.com API to get current Pennylane user?

You do not need one. "Get current Pennylane user" drives the real app.pennylane.com pages in a browser, so it works whether or not app.pennylane.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, loggedIn.

### Do I need to be logged in to app.pennylane.com?

Yes. It acts as you on app.pennylane.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for app.pennylane.com.

### Does it change anything on app.pennylane.com, or only read data?

It only reads. It looks things up on app.pennylane.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/app.pennylane.com/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.pennylane.com/get_current_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/app.pennylane.com/get_current_user
