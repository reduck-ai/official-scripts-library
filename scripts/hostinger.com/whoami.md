# Hostinger whoami (signed-in account)

Check which Hostinger account this browser is signed in to: the account email.

- Site: hostinger.com
- Address: `reduck/hostinger.com/whoami`
- Updated: 2026-11-30 (v2)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Hostinger scripts. If the browser is signed out, it says so as a normal answer, not an error. It needs a browser signed in to Hostinger to return an account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hostinger.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hostinger.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `email` (string | null, optional)

## FAQ

### What does "Hostinger whoami (signed-in account)" do?

Report which Hostinger (hPanel) account this browser is signed in as: the account email. Being signed out is reported as a normal answer (loggedIn false), not an error, so it can be used to check a session before running other Hostinger scripts.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns email, evidence, loggedIn.

### Do I need to be logged in to hostinger.com?

Yes. It acts as you on hostinger.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for hostinger.com.

### Does it change anything on hostinger.com, or only read data?

It only reads. It looks things up on hostinger.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hostinger.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hostinger.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hostinger.com/whoami
