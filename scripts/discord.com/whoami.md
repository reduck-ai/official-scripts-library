# Discord whoami (signed-in account)

Check which Discord account this browser is signed in to: username, display name and email.

- Site: discord.com
- Address: `reduck/discord.com/whoami`
- Updated: 2026-11-30 (v8)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Discord scripts. If the browser is signed out, or if Discord is open in another tab of the same account, the run fails and says so.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/discord.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/discord.com/whoami
```

## Input

It takes no input.

## Output

- `name` (string | null, required): The display name Discord shows.
- `email` (string | null, required)
- `userId` (string, required)
- `loggedIn` (boolean, required): Always true: signed out is a SignedOutError.
- `username` (string | null, required)

## FAQ

### What does "Discord whoami (signed-in account)" do?

Report which Discord account this browser is signed in as: the user id, username, display name and email. Fails with a signed-out error when the browser is not signed in to Discord, or when Discord is open in another tab of the same account.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, userId, loggedIn, username.

### Do I need to be logged in to discord.com?

Yes. It acts as you on discord.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for discord.com.

### Does it change anything on discord.com, or only read data?

It only reads. It looks things up on discord.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/discord.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/discord.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/discord.com/whoami
