# Surfshark whoami (signed-in account)

Check which Surfshark account this browser is signed in to: the account email.

- Site: surfshark.com
- Address: `reduck/surfshark.com/whoami`
- Updated: 2026-11-30 (v3)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Surfshark scripts. If the browser is signed out, the run fails and asks you to sign in to my.surfshark.com. It needs a browser signed in to Surfshark.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/surfshark.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/surfshark.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `email` (string | null, optional)

## FAQ

### What does "Surfshark whoami (signed-in account)" do?

Report which Surfshark account this browser is signed in as: the account email. When the browser is signed out of Surfshark, the run fails with a signed-out error asking you to sign in to my.surfshark.com.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns email, evidence, loggedIn.

### Do I need to be logged in to surfshark.com?

Yes. It acts as you on surfshark.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for surfshark.com.

### Does it change anything on surfshark.com, or only read data?

It only reads. It looks things up on surfshark.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/surfshark.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/surfshark.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/surfshark.com/whoami
