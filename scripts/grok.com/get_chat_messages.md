# Read a Grok conversation (grok.com)

Automatically read a Grok conversation (grok.com) on grok.com. Read one Grok conversation, oldest message first, with each answer and the steps Grok took to reach it.

- Site: grok.com
- Address: `reduck/grok.com/get_chat_messages`
- Updated: 2026-11-30 (v9)
- Author: Reduck AI (reduck)

## About

Use it to review or archive what you asked Grok and how it answered. For each answer you get the text, the tool calls such as web searches, the pages those tools returned, the pages the answer cites and the model used. If Grok is still writing, the result says so, and you can read the conversation again later. It needs a browser signed in to Grok.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/grok.com/get_chat_messages`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/grok.com/get_chat_messages
```

## Input

- `conversationId` (string, required): The conversation's id: from grok.com/list_chats, the conversationId of grok.com/ask, or the end of a grok.com/c/<id> link.

## Output

- `url` (string, required): https://grok.com/c/<conversationId>.
- `model` (string | null, required): The mode the conversation last ran in, as Grok names it ("auto", "fast", "expert"...). Null when Grok gives none.
- `messages` (array, required): Every message of the conversation, oldest first.
- `streaming` (boolean, required): True while Grok is still writing an answer in the conversation: its last message is then not complete yet. Read it again later.
- `conversationId` (string, required)
- `waitingForUser` (boolean, required): True when Grok stopped to wait for the user (a question or an approval) before it goes on.

## FAQ

### What does "Read a Grok conversation (grok.com)" do?

Read one Grok conversation by id, oldest message first: what the user sent, and each answer of Grok with what it did to reach it. Each answer gives its text (Markdown), its steps in order (the step headings Grok showed, and each tool call, such as a web search or an opened page, with what Grok gave the tool and what the tool returned), every web page those tools returned (the sources the app lists), the pages the answer cites, the model and reasoning effort, and when Grok started and finished. streaming says Grok is still writing an answer: read the conversation again later. waitingForUser says Grok stopped to wait for the user. Get ids from grok.com/list_chats or grok.com/ask. An id the account has no conversation for fails with an error that says so. Requires being signed in to grok.com.

### How do I automatically read a Grok conversation (grok.com) on grok.com?

Ask an AI agent connected to Reduck to run reduck/grok.com/get_chat_messages, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/grok.com/get_chat_messages

### Is there a grok.com API to read a Grok conversation (grok.com)?

You do not need one. "Read a Grok conversation (grok.com)" drives the real grok.com pages in a browser, so it works whether or not grok.com offers an API for this.

### What information do I need to provide?

Required: conversationId.

### What does it return?

It returns url, model, messages, streaming, conversationId, waitingForUser.

### Do I need to be logged in to grok.com?

Yes. It acts as you on grok.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for grok.com.

### Does it change anything on grok.com, or only read data?

It only reads. It looks things up on grok.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/grok.com/get_chat_messages, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/grok.com/get_chat_messages

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/grok.com/get_chat_messages
