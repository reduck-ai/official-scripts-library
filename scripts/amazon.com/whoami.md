# Amazon whoami (signed-in account)

Check which Amazon.com account this browser is signed in to, by its first name.

- Site: amazon.com
- Address: `reduck/amazon.com/whoami`
- Updated: 2026-11-30 (v11)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Amazon scripts. You get only the first name that Amazon shows in its header, because Amazon asks for the password again before it shows the full name or email. If the browser is signed out, the run fails. It needs a browser signed in to Amazon.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.com/whoami
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `firstName` (string | null, optional)

## FAQ

### What does "Amazon whoami (signed-in account)" do?

Report which Amazon.com account this browser is signed in as: the first name of the account, as the site shows it in its header (Amazon hides the full name and email behind a password re-check). Fails with a signed-out error when the browser is not signed in to Amazon.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, loggedIn, firstName.

### Do I need to be logged in to amazon.com?

Yes. It acts as you on amazon.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for amazon.com.

### Does it change anything on amazon.com, or only read data?

It only reads. It looks things up on amazon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.com/whoami
