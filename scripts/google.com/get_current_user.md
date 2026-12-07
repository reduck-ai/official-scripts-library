# Get Current Google User

Automatically get Current Google User on google.com. Check which Google account this browser is signed in to: display name and email.

- Site: google.com
- Address: `reduck/google.com/get_current_user`
- Updated: 2026-11-30 (v7)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Google scripts. If the browser is signed out, the run fails and asks you to sign in. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/google.com/get_current_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/google.com/get_current_user
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)

## FAQ

### What does "Get Current Google User" do?

Report which Google account this browser is signed in as: display name and email, read from Google's account button on myaccount.google.com. When the browser is not signed in, the run fails with a signed-out error that says to sign in, so it can be used to check a Google session before running other Google scripts.

### How do I automatically get Current Google User on google.com?

Ask an AI agent connected to Reduck to run reduck/google.com/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/google.com/get_current_user

### Is there a google.com API to get Current Google User?

You do not need one. "Get Current Google User" drives the real google.com pages in a browser, so it works whether or not google.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, loggedIn.

### Do I need to be logged in to google.com?

Yes. It acts as you on google.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for google.com.

### Does it change anything on google.com, or only read data?

It only reads. It looks things up on google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/google.com/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/google.com/get_current_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/google.com/get_current_user
