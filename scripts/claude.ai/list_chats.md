# List Claude chats

Automatically list Claude chats on claude.ai. List your recent Claude.ai chats, newest first, as the sidebar shows them.

- Site: claude.ai
- Address: `reduck/claude.ai/list_chats`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Use it to find a past chat before you read or reuse it. You can read the list page by page. It needs a browser signed in to Claude.ai; signed out, the run fails and asks you to sign in.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/claude.ai/list_chats`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/claude.ai/list_chats
```

## Input

- `limit` (integer, optional): Max conversations to return (default 30).
- `offset` (integer, optional): How many to skip. The site's infinite scroll is a growing offset; order is updated_at desc and stable, so offset paging is safe.

## FAQ

### What does "List Claude chats" do?

List your recent Claude.ai chats (the sidebar's recent list), newest first. Paginate with limit and offset; an offset past the end returns an empty list. Signed out, the run fails and asks you to sign in.

### How do I automatically list Claude chats on claude.ai?

Ask an AI agent connected to Reduck to run reduck/claude.ai/list_chats, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/claude.ai/list_chats

### Is there a claude.ai API to list Claude chats?

You do not need one. "List Claude chats" drives the real claude.ai pages in a browser, so it works whether or not claude.ai offers an API for this.

### What information do I need to provide?

Optional: limit, offset.

### Do I need to be logged in to claude.ai?

Yes. It acts as you on claude.ai: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for claude.ai.

### Does it change anything on claude.ai, or only read data?

It only reads. It looks things up on claude.ai and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/claude.ai/list_chats, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/claude.ai/list_chats

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/claude.ai/list_chats
