# List Grok Chats

Automatically list Grok Chats on grok.com. List your recent Grok conversations, newest first, with their id, title and last activity.

- Site: grok.com
- Address: `reduck/grok.com/list_chats`
- Updated: 2026-12-01 (v7)
- Author: Reduck AI (reduck)

## About

Use it to find a past chat. If the browser is signed out, the run fails and asks you to sign in at grok.com. It needs a browser signed in to Grok.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/grok.com/list_chats`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/grok.com/list_chats
```

## Input

It takes no input.

## Output

- `chats` (array, required)

## FAQ

### What does "List Grok Chats" do?

List recent Grok conversations (newest first): id, title, and a human-readable last-activity label as Grok itself displays it. A signed-out browser fails with a signed-out error asking to sign in at grok.com.

### How do I automatically list Grok Chats on grok.com?

Ask an AI agent connected to Reduck to run reduck/grok.com/list_chats, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/grok.com/list_chats

### Is there a grok.com API to list Grok Chats?

You do not need one. "List Grok Chats" drives the real grok.com pages in a browser, so it works whether or not grok.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns chats.

### Do I need to be logged in to grok.com?

Yes. It acts as you on grok.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for grok.com.

### Does it change anything on grok.com, or only read data?

It only reads. It looks things up on grok.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/grok.com/list_chats, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/grok.com/list_chats

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/grok.com/list_chats
