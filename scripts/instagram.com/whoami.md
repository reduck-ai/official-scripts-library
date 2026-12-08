# Instagram whoami (signed-in account)

Check which Instagram account this browser is signed in to: user id, username and name.

- Site: instagram.com
- Address: `reduck/instagram.com/whoami`
- Updated: 2026-11-30 (v9)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Instagram scripts. If the browser is signed out, the run fails and asks you to sign in to instagram.com. It needs a browser signed in to Instagram.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/instagram.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/instagram.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `id` (string | null, optional)
- `name` (string | null, optional)
- `userId` (string | null, optional)
- `username` (string | null, optional)

## FAQ

### What does "Instagram whoami (signed-in account)" do?

Report which Instagram account this browser is signed in as: the user id, @username and name. When the browser is signed out of Instagram, the run fails with a signed-out error asking you to sign in to instagram.com.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, name, userId, evidence, loggedIn, username.

### Do I need to be logged in to instagram.com?

Yes. It acts as you on instagram.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for instagram.com.

### Does it change anything on instagram.com, or only read data?

It only reads. It looks things up on instagram.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/instagram.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instagram.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/instagram.com/whoami
