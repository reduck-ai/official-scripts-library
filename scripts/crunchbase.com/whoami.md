# Crunchbase whoami (signed-in account)

Check which Crunchbase account this browser is signed in to: email, first name and last name.

- Site: crunchbase.com
- Address: `reduck/crunchbase.com/whoami`
- Updated: 2026-12-01 (v4)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Crunchbase scripts. If the browser is signed out, the run fails and asks you to sign in to crunchbase.com.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crunchbase.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crunchbase.com/whoami
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `email` (string | null, optional)
- `lastName` (string | null, optional)
- `firstName` (string | null, optional)

## FAQ

### What does "Crunchbase whoami (signed-in account)" do?

Report which Crunchbase account this browser is signed in as: the account email, first name and last name. When the browser is signed out of Crunchbase, the run fails with a signed-out error asking you to sign in to crunchbase.com.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns email, lastName, loggedIn, firstName.

### Do I need to be logged in to crunchbase.com?

Yes. It acts as you on crunchbase.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for crunchbase.com.

### Does it change anything on crunchbase.com, or only read data?

It only reads. It looks things up on crunchbase.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crunchbase.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crunchbase.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crunchbase.com/whoami
