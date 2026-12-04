# Get current Mistral Le Chat user

Automatically get current Mistral Le Chat user on chat.mistral.ai. Check which Mistral Le Chat account this browser is signed in to: email and name.

- Site: chat.mistral.ai
- Address: `reduck/chat.mistral.ai/get_current_user`
- Updated: 2026-11-30 (v9)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Le Chat scripts. If the browser is signed out, the run fails and asks you to sign in. It needs a browser signed in to Le Chat.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chat.mistral.ai/get_current_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chat.mistral.ai/get_current_user
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)

## FAQ

### What does "Get current Mistral Le Chat user" do?

Report which Mistral (Le Chat) account this browser is signed in as: email and name. When the browser is not signed in to Le Chat, the run fails with a signed-out error that says to sign in, so it can be used to check a session before running other Le Chat scripts.

### How do I automatically get current Mistral Le Chat user on chat.mistral.ai?

Ask an AI agent connected to Reduck to run reduck/chat.mistral.ai/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chat.mistral.ai/get_current_user

### Is there a chat.mistral.ai API to get current Mistral Le Chat user?

You do not need one. "Get current Mistral Le Chat user" drives the real chat.mistral.ai pages in a browser, so it works whether or not chat.mistral.ai offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, loggedIn.

### Do I need to be logged in to chat.mistral.ai?

Yes. It acts as you on chat.mistral.ai: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for chat.mistral.ai.

### Does it change anything on chat.mistral.ai, or only read data?

It only reads. It looks things up on chat.mistral.ai and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chat.mistral.ai/get_current_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chat.mistral.ai/get_current_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chat.mistral.ai/get_current_user
