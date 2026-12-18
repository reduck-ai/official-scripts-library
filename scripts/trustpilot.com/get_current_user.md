# Trustpilot get current user (signed-in account)

Check which Trustpilot account this browser is signed in to: email and display name.

- Site: trustpilot.com
- Address: `reduck/trustpilot.com/get_current_user`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Trustpilot scripts. It reads the account settings. If the browser is signed out, the run fails with a sign-in error. It needs a browser signed in to Trustpilot.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/trustpilot.com/get_current_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/trustpilot.com/get_current_user
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `displayName` (string | null, optional)

## FAQ

### What does "Trustpilot get current user (signed-in account)" do?

Report which Trustpilot account this browser is signed in as: email and display name from account settings. Fails with a sign-in error when the browser is not signed in to Trustpilot.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, loggedIn, displayName.

### Do I need to be logged in to trustpilot.com?

Yes. It acts as you on trustpilot.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for trustpilot.com.

### Does it change anything on trustpilot.com, or only read data?

It only reads. It looks things up on trustpilot.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/trustpilot.com/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/trustpilot.com/get_current_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/trustpilot.com/get_current_user
