# Get current Lovable user

Automatically get current Lovable user on lovable.dev. Check which Lovable account this browser is signed in to: id, email, name, photo and email status.

- Site: lovable.dev
- Address: `reduck/lovable.dev/get_current_user`
- Updated: 2026-11-30 (v7)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Lovable scripts. It also tells you if the email is verified. If the browser is signed out, the run fails and asks you to sign in to lovable.dev. It needs a browser signed in to Lovable.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lovable.dev/get_current_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lovable.dev/get_current_user
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `id` (string | null, optional)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional)
- `photoUrl` (string | null, optional)
- `displayName` (string | null, optional)
- `emailVerified` (boolean | null, optional)

## FAQ

### What does "Get current Lovable user" do?

Report which Lovable account this browser is signed in as: user id, email, display name, photo and whether the email is verified. When the browser is signed out of Lovable, the run fails with a signed-out error asking you to sign in to lovable.dev.

### How do I automatically get current Lovable user on lovable.dev?

Ask an AI agent connected to Reduck to run reduck/lovable.dev/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lovable.dev/get_current_user

### Is there a lovable.dev API to get current Lovable user?

You do not need one. "Get current Lovable user" drives the real lovable.dev pages in a browser, so it works whether or not lovable.dev offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, name, email, userId, loggedIn, photoUrl, displayName, emailVerified.

### Do I need to be logged in to lovable.dev?

Yes. It acts as you on lovable.dev: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for lovable.dev.

### Does it change anything on lovable.dev, or only read data?

It only reads. It looks things up on lovable.dev and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lovable.dev/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lovable.dev/get_current_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lovable.dev/get_current_user
