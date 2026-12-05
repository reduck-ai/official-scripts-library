# Doctolib whoami (signed-in account)

Check which Doctolib patient account this browser is signed in to: name and email.

- Site: doctolib.fr
- Address: `reduck/doctolib.fr/whoami`
- Updated: 2026-11-30 (v4)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Doctolib scripts. If the browser is signed out, the run fails and asks you to sign in to Doctolib. It needs a browser signed in to Doctolib.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/doctolib.fr/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/doctolib.fr/whoami
```

## Input

It takes no input.

## Output

- `name` (string | null, required): The account holder's name.
- `email` (string | null, required): The account's email.
- `loggedIn` (boolean, required): Always true: a signed-out browser fails with a signed-out error.

## FAQ

### What does "Doctolib whoami (signed-in account)" do?

Report which Doctolib patient account this browser is signed in as: the account holder's name and email. When the browser is signed out, the run fails with a signed-out error that says to sign in to Doctolib, so it can be used to check a session before running other Doctolib scripts.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, loggedIn.

### Do I need to be logged in to doctolib.fr?

Yes. It acts as you on doctolib.fr: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for doctolib.fr.

### Does it change anything on doctolib.fr, or only read data?

It only reads. It looks things up on doctolib.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/doctolib.fr/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/doctolib.fr/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/doctolib.fr/whoami
