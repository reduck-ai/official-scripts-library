# Airtable whoami (signed-in account)

Check which Airtable account this browser is signed in to: user id and email.

- Site: airtable.com
- Address: `reduck/airtable.com/whoami`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Airtable scripts. If the browser is signed out, the run fails and asks you to sign in to Airtable. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/airtable.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/airtable.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `id` (string | null, optional): Airtable user id, e.g. usrXXXXXXXXXXXXXX.
- `email` (string | null, optional)
- `userId` (string | null, optional): Same as id (whoami format).

## FAQ

### What does "Airtable whoami (signed-in account)" do?

Report which Airtable account this browser is signed in as: the user id and email. When the browser is signed out, the run fails with a signed-out error that says to sign in to Airtable and retry.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, email, userId, evidence, loggedIn.

### Do I need to be logged in to airtable.com?

Yes. It acts as you on airtable.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for airtable.com.

### Does it change anything on airtable.com, or only read data?

It only reads. It looks things up on airtable.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/airtable.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/airtable.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/airtable.com/whoami
