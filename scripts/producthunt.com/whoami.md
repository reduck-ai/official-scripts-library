# Product Hunt whoami (signed-in account)

Check which Product Hunt account this browser is signed in to: username, name, user id and profile link.

- Site: producthunt.com
- Address: `reduck/producthunt.com/whoami`
- Updated: 2026-12-01 (v4)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Product Hunt scripts. If the browser is signed out, the run fails and asks you to sign in to producthunt.com. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/producthunt.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/producthunt.com/whoami
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `userId` (string | null, optional)
- `username` (string | null, optional)
- `profileUrl` (string | null, optional)

## FAQ

### What does "Product Hunt whoami (signed-in account)" do?

Report which Product Hunt account this browser is signed in as: the @username, display name, numeric user id and profile URL. When the browser is signed out of Product Hunt, the run fails with a signed-out error asking you to sign in to producthunt.com.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, userId, loggedIn, username, profileUrl.

### Do I need to be logged in to producthunt.com?

Yes. It acts as you on producthunt.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for producthunt.com.

### Does it change anything on producthunt.com, or only read data?

It only reads. It looks things up on producthunt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/producthunt.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/producthunt.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/producthunt.com/whoami
