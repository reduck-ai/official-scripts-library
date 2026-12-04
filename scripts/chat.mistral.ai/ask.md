# Ask Le Chat

Automatically ask Le Chat on chat.mistral.ai. Ask Mistral's Le Chat one question and get its answer, with the web sources it cites.

- Site: chat.mistral.ai
- Address: `reduck/chat.mistral.ai/ask`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Use it to get an answer from Le Chat or to compare it with other assistants. It starts a new conversation as you, sends the question and waits for the answer. You get the answer text and the domains of the web sources it cites. It needs a browser signed in to Le Chat.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chat.mistral.ai/ask`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chat.mistral.ai/ask
```

## Input

- `question` (string, required): The question or prompt to send to Le Chat

## Output

- `answer` (string, required): The assistant's answer text (markdown as rendered)
- `chatId` (string, required): Id of the newly created conversation
- `question` (string, required)
- `citations` (array, required): Web-search source domains Le Chat cited inline, if any. Le Chat's UI does not expose full source URLs, only the source domain.
- `messageId` (string, required): Id of the assistant's answer message

## FAQ

### What does "Ask Le Chat" do?

Open a new Le Chat conversation, send one question, wait for the answer, and return the answer text plus any web-search source domains cited.

### How do I automatically ask Le Chat on chat.mistral.ai?

Ask an AI agent connected to Reduck to run reduck/chat.mistral.ai/ask, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chat.mistral.ai/ask

### Is there a chat.mistral.ai API to ask Le Chat?

You do not need one. "Ask Le Chat" drives the real chat.mistral.ai pages in a browser, so it works whether or not chat.mistral.ai offers an API for this.

### What information do I need to provide?

Required: question.

### What does it return?

It returns answer, chatId, question, citations, messageId.

### Do I need to be logged in to chat.mistral.ai?

Yes. It acts as you on chat.mistral.ai: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for chat.mistral.ai.

### Does it change anything on chat.mistral.ai, or only read data?

It makes changes on chat.mistral.ai, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chat.mistral.ai/ask, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chat.mistral.ai/ask

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chat.mistral.ai/ask
