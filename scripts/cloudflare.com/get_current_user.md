# Cloudflare whoami (signed-in account)

Check which Cloudflare account this browser is signed in to: name, email and user id.

- Site: cloudflare.com
- Address: `reduck/cloudflare.com/get_current_user`
- Updated: 2026-11-30 (v8)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Cloudflare scripts. The name is empty when the profile has none. If the browser is signed out, the run fails and asks you to sign in to dash.cloudflare.com.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cloudflare.com/get_current_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cloudflare.com/get_current_user
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `id` (string | null, optional)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional)
- `displayName` (string | null, optional)

## FAQ

### What does "Cloudflare whoami (signed-in account)" do?

Report which Cloudflare account this browser is signed in as: the user id, email and name (first + last name from the profile; null when none is set). When the browser is signed out of Cloudflare, the run fails with a signed-out error asking you to sign in to dash.cloudflare.com.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, name, email, userId, loggedIn, displayName.

### Do I need to be logged in to cloudflare.com?

Yes. It acts as you on cloudflare.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for cloudflare.com.

### Does it change anything on cloudflare.com, or only read data?

It only reads. It looks things up on cloudflare.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cloudflare.com/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cloudflare.com/get_current_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cloudflare.com/get_current_user
