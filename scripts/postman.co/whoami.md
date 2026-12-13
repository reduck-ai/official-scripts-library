# Postman whoami (signed-in account)

Check which Postman account this browser is signed in to: the account email.

- Site: postman.co
- Address: `reduck/postman.co/whoami`
- Updated: 2026-11-30 (v3)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Postman scripts. If the browser is signed out, or shows the account chooser, the run fails and asks you to sign in. It needs a browser signed in to Postman.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/postman.co/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/postman.co/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `email` (string | null, optional)

## FAQ

### What does "Postman whoami (signed-in account)" do?

Report which Postman account this browser is signed in as: the account email. When the browser is not signed in to Postman (sign-in page or account chooser), the run fails with a signed-out error asking you to sign in, so it can be used to check a session before running other Postman scripts.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns email, evidence, loggedIn.

### Do I need to be logged in to postman.co?

Yes. It acts as you on postman.co: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for postman.co.

### Does it change anything on postman.co, or only read data?

It only reads. It looks things up on postman.co and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/postman.co/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/postman.co/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/postman.co/whoami
