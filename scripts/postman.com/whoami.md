# Postman whoami (signed-in account)

Check which Postman account this browser is signed in to: the account email.

- Site: postman.com
- Address: `reduck/postman.com/whoami`
- Updated: 2026-11-30 (v4)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Postman scripts. If the browser is signed out, the run fails and asks you to sign in to postman.com. It needs a browser signed in to Postman.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/postman.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/postman.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `email` (string | null, optional)

## FAQ

### What does "Postman whoami (signed-in account)" do?

Report which Postman account this browser is signed in as: the account email. When the browser is signed out of Postman, the run fails with a signed-out error asking you to sign in to postman.com.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns email, evidence, loggedIn.

### Do I need to be logged in to postman.com?

Yes. It acts as you on postman.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for postman.com.

### Does it change anything on postman.com, or only read data?

It only reads. It looks things up on postman.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/postman.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/postman.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/postman.com/whoami
