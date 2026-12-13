# OpenAI Platform whoami

Check which OpenAI Platform account this browser is signed in to: email, name and default organization.

- Site: platform.openai.com
- Address: `reduck/platform.openai.com/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

A quick check to run before other OpenAI Platform scripts. If the browser is signed out, the run fails and asks you to sign in to platform.openai.com. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/platform.openai.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/platform.openai.com/whoami
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `workspace` (object | null, optional)
- `organization` (string | null, optional)

## FAQ

### What does "OpenAI Platform whoami" do?

Report which OpenAI API Platform account this browser is signed in as: the account email, name and default organization. When the browser is signed out, the run fails with a signed-out error that asks to sign in to platform.openai.com, so it can be used to check a session before running other platform.openai.com scripts.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, loggedIn, workspace, organization.

### Do I need to be logged in to platform.openai.com?

Yes. It acts as you on platform.openai.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for platform.openai.com.

### Does it change anything on platform.openai.com, or only read data?

It only reads. It looks things up on platform.openai.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/platform.openai.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/platform.openai.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/platform.openai.com/whoami
