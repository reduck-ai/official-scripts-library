# Get Le Chat conversation messages

Automatically get Le Chat conversation messages on chat.mistral.ai. Read all the messages of a Le Chat conversation, oldest first.

- Site: chat.mistral.ai
- Address: `reduck/chat.mistral.ai/get_chat_messages`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Give it the conversation id. Use it to save, summarize or reuse a conversation. You get each message with its role, its text in Markdown and its time, and the versions of a regenerated answer. Long conversations come in pages. It needs a browser signed in to Le Chat.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chat.mistral.ai/get_chat_messages`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chat.mistral.ai/get_chat_messages
```

## Input

- `chatId` (string, required): Conversation id, from list_chats or search_chats
- `cursor` (integer | null, optional): nextCursor from the previous call, for the next page of a long conversation.

## Output

- `chatId` (string, required)
- `messages` (array, required)
- `nextCursor` (integer | null, required): Pass as cursor for the next page; null on the last page.
- `title` (string | null, optional)

## FAQ

### What does "Get Le Chat conversation messages" do?

Read one Le Chat conversation by id: every message, oldest first, with its role, text as Le Chat stores it (Markdown), time and version of a regenerated turn. Long conversations come in pages: pass nextCursor back as cursor.

### How do I automatically get Le Chat conversation messages on chat.mistral.ai?

Ask an AI agent connected to Reduck to run reduck/chat.mistral.ai/get_chat_messages, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chat.mistral.ai/get_chat_messages

### Is there a chat.mistral.ai API to get Le Chat conversation messages?

You do not need one. "Get Le Chat conversation messages" drives the real chat.mistral.ai pages in a browser, so it works whether or not chat.mistral.ai offers an API for this.

### What information do I need to provide?

Required: chatId. Optional: cursor.

### What does it return?

It returns title, chatId, messages, nextCursor.

### Do I need to be logged in to chat.mistral.ai?

Yes. It acts as you on chat.mistral.ai: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for chat.mistral.ai.

### Does it change anything on chat.mistral.ai, or only read data?

It only reads. It looks things up on chat.mistral.ai and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chat.mistral.ai/get_chat_messages, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chat.mistral.ai/get_chat_messages

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chat.mistral.ai/get_chat_messages
