# Get current Google Docs/Sheets user

Automatically get current Google Docs/Sheets user on docs.google.com. Check which Google account Google Docs and Sheets use in this browser: name and email.

- Site: docs.google.com
- Address: `reduck/docs.google.com/get_current_user`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Google Docs or Sheets scripts. If the browser is signed out of Google, the run fails and asks you to sign in. It needs a browser signed in to Google.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/docs.google.com/get_current_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/docs.google.com/get_current_user
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)

## FAQ

### What does "Get current Google Docs/Sheets user" do?

Report which Google account Google Docs/Sheets is signed in as in this browser: display name and email. When the browser is not signed in to Google, the run fails with a signed-out error that says to sign in, so it can be used to check a session before running other Docs or Sheets scripts.

### How do I automatically get current Google Docs/Sheets user on docs.google.com?

Ask an AI agent connected to Reduck to run reduck/docs.google.com/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/docs.google.com/get_current_user

### Is there a docs.google.com API to get current Google Docs/Sheets user?

You do not need one. "Get current Google Docs/Sheets user" drives the real docs.google.com pages in a browser, so it works whether or not docs.google.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, loggedIn.

### Do I need to be logged in to docs.google.com?

Yes. It acts as you on docs.google.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for docs.google.com.

### Does it change anything on docs.google.com, or only read data?

It only reads. It looks things up on docs.google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/docs.google.com/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/docs.google.com/get_current_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/docs.google.com/get_current_user
