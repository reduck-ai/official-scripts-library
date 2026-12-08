# lemlist whoami (signed-in account)

Check which lemlist account this browser is signed in to: user id and email.

- Site: lemlist.com
- Address: `reduck/lemlist.com/whoami`
- Updated: 2026-11-30 (v10)
- Author: Reduck AI (reduck)

## About

A quick check to run before other lemlist scripts. If the browser is signed out, the run fails with a sign-in error. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lemlist.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lemlist.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `id` (string | null, optional): Kept for older callers; same as userId.
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional)

## FAQ

### What does "lemlist whoami (signed-in account)" do?

Report which lemlist account this browser is signed in as: the user id and email. Fails with a sign-in error when the browser is not signed in to lemlist.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, name, email, userId, evidence, loggedIn.

### Do I need to be logged in to lemlist.com?

Yes. It acts as you on lemlist.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for lemlist.com.

### Does it change anything on lemlist.com, or only read data?

It only reads. It looks things up on lemlist.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lemlist.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lemlist.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lemlist.com/whoami
