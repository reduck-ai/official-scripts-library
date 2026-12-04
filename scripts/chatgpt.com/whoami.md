# ChatGPT whoami (signed-in account)

Check which ChatGPT account this browser is signed in to: name, email and user id.

- Site: chatgpt.com
- Address: `reduck/chatgpt.com/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

A quick check to run before other ChatGPT scripts. If the browser is signed out, the run fails and asks you to sign in to chatgpt.com. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chatgpt.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chatgpt.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional)

## FAQ

### What does "ChatGPT whoami (signed-in account)" do?

Report which ChatGPT account this browser is signed in as: the user id, email and name. When the browser is signed out of ChatGPT, the run fails with a message asking you to sign in to chatgpt.com, so it can be used to check a session before running other ChatGPT scripts.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, userId, evidence, loggedIn.

### Do I need to be logged in to chatgpt.com?

Yes. It acts as you on chatgpt.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for chatgpt.com.

### Does it change anything on chatgpt.com, or only read data?

It only reads. It looks things up on chatgpt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chatgpt.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chatgpt.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chatgpt.com/whoami
