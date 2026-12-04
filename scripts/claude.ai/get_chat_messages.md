# Get Claude chat messages

Automatically get Claude chat messages on claude.ai. Read one Claude conversation from start to end, with each message's sender, its text and the tools Claude called.

- Site: claude.ai
- Address: `reduck/claude.ai/get_chat_messages`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Use it to save, search or summarize a past chat. Get the conversation id from the list_chats or search_chats script. If the account has no conversation with that id, the run fails. It needs a browser signed in to Claude.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/claude.ai/get_chat_messages`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/claude.ai/get_chat_messages
```

## Input

- `conversation_uuid` (string, required): The conversation uuid, from claude.ai/list_chats or claude.ai/search_chats (also the /chat/<uuid> part of its address).

## Output

- `name` (string, required)
- `uuid` (string, required)
- `messages` (array, required)
- `model` (string | null, optional)
- `created_at` (string, optional)
- `is_starred` (boolean | null, optional)
- `updated_at` (string, optional)

## FAQ

### What does "Get Claude chat messages" do?

Read one Claude conversation by uuid: every message shown in the chat, oldest first, with sender, text and the tools Claude called. Fails if this account has no conversation with that uuid; get uuids from list_chats or search_chats.

### How do I automatically get Claude chat messages on claude.ai?

Ask an AI agent connected to Reduck to run reduck/claude.ai/get_chat_messages, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/claude.ai/get_chat_messages

### Is there a claude.ai API to get Claude chat messages?

You do not need one. "Get Claude chat messages" drives the real claude.ai pages in a browser, so it works whether or not claude.ai offers an API for this.

### What information do I need to provide?

Required: conversation_uuid.

### What does it return?

It returns name, uuid, model, messages, created_at, is_starred, updated_at.

### Do I need to be logged in to claude.ai?

Yes. It acts as you on claude.ai: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for claude.ai.

### Does it change anything on claude.ai, or only read data?

It only reads. It looks things up on claude.ai and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/claude.ai/get_chat_messages, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/claude.ai/get_chat_messages

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/claude.ai/get_chat_messages
