# Who am I (ChatGPT)

Check which ChatGPT account this browser is signed in to: id, name, email, picture and sign-in provider.

- Site: chatgpt.com
- Address: `reduck/chatgpt.com/who_am_i`
- Updated: 2026-11-30 (v8)
- Author: Reduck AI (reduck)

## About

A quick check to run before other ChatGPT scripts. If nobody is signed in, it says so instead of failing. It never returns the session's access token. No account is needed to run it.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chatgpt.com/who_am_i`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chatgpt.com/who_am_i
```

## Input

It takes no input.

## Output

- `user` (object | null, required): The signed-in account; null when the browser is anonymous.
- `loggedIn` (boolean, required)

## FAQ

### What does "Who am I (ChatGPT)" do?

Report which ChatGPT account the browser is signed into: id, name, email, picture and identity provider, or loggedIn:false when the browser is anonymous. Never returns the session's access token.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns user, loggedIn.

### Do I need to be logged in to chatgpt.com?

No. It only uses pages of chatgpt.com that are reachable without signing in.

### Does it change anything on chatgpt.com, or only read data?

It only reads. It looks things up on chatgpt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chatgpt.com/who_am_i, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chatgpt.com/who_am_i

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chatgpt.com/who_am_i
