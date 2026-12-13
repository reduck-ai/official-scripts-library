# Perplexity whoami

Check which Perplexity account this browser is signed in to: email and user id.

- Site: perplexity.ai
- Address: `reduck/perplexity.ai/whoami`
- Updated: 2026-11-30 (v4)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Perplexity scripts. If the browser is signed out, the run fails and asks you to sign in and try again. It needs a browser signed in to Perplexity.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/perplexity.ai/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/perplexity.ai/whoami
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `email` (string | null, optional)
- `userId` (string | null, optional)

## FAQ

### What does "Perplexity whoami" do?

Report which Perplexity account this browser is signed in as: the account email and user id. When the browser is not signed in to Perplexity, the run fails with a sign-in error that says to sign in and retry.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns email, userId, loggedIn.

### Do I need to be logged in to perplexity.ai?

Yes. It acts as you on perplexity.ai: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for perplexity.ai.

### Does it change anything on perplexity.ai, or only read data?

It only reads. It looks things up on perplexity.ai and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/perplexity.ai/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/perplexity.ai/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/perplexity.ai/whoami
