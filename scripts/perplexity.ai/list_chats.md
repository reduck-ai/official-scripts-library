# List Perplexity chats

Automatically list Perplexity chats on perplexity.ai. List your recent Perplexity conversations, the most recent first.

- Site: perplexity.ai
- Address: `reduck/perplexity.ai/list_chats`
- Updated: 2026-12-01 (v4)
- Author: Reduck AI (reduck)

## About

Use it to find a past conversation, or to get the id that the delete_chat script needs. You get the conversations as they show in your account's sidebar. It needs a browser signed in to Perplexity.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/perplexity.ai/list_chats`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/perplexity.ai/list_chats
```

## Input

It takes no input.

## Output

- `chats` (array, required)

## FAQ

### What does "List Perplexity chats" do?

List your recent Perplexity threads (most recent first), as shown in the account's sidebar.

### How do I automatically list Perplexity chats on perplexity.ai?

Ask an AI agent connected to Reduck to run reduck/perplexity.ai/list_chats, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/perplexity.ai/list_chats

### Is there a perplexity.ai API to list Perplexity chats?

You do not need one. "List Perplexity chats" drives the real perplexity.ai pages in a browser, so it works whether or not perplexity.ai offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns chats.

### Do I need to be logged in to perplexity.ai?

Yes. It acts as you on perplexity.ai: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for perplexity.ai.

### Does it change anything on perplexity.ai, or only read data?

It only reads. It looks things up on perplexity.ai and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/perplexity.ai/list_chats, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/perplexity.ai/list_chats

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/perplexity.ai/list_chats
