# Nike whoami (signed-in account)

Check which Nike Member account this browser is signed in to: the account email.

- Site: nike.com
- Address: `reduck/nike.com/whoami`
- Updated: 2026-12-01 (v4)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Nike scripts. If the browser is signed out, the run fails and asks you to sign in to nike.com. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/nike.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/nike.com/whoami
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `email` (string | null, optional)

## FAQ

### What does "Nike whoami (signed-in account)" do?

Report which Nike Member account this browser is signed in as: the account email. When the browser is signed out of Nike, the run fails with a signed-out error asking you to sign in to nike.com.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns email, loggedIn.

### Do I need to be logged in to nike.com?

Yes. It acts as you on nike.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for nike.com.

### Does it change anything on nike.com, or only read data?

It only reads. It looks things up on nike.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/nike.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nike.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/nike.com/whoami
