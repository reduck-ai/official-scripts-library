# Ask Grok (grok.com)

Automatically ask Grok (grok.com) on grok.com. Ask Grok a question in a new conversation and get its answer, its steps and the web sources it used.

- Site: grok.com
- Address: `reduck/grok.com/ask`
- Updated: 2026-11-30 (v13)
- Author: Reduck AI (reduck)

## About

Use it to put a question to Grok from your agent. You get the answer in Markdown, the steps and tool calls Grok made, the pages its tools found, the pages the answer cites, the model and the times. If Grok is still working after about 3 minutes, the run returns pending, and you read the rest with the get_chat_messages script. Each run starts a new conversation in your account. It needs a browser signed in to Grok.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/grok.com/ask`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/grok.com/ask
```

## Input

- `question` (string, required): The message to send as the first message of a new Grok conversation. Line breaks are kept. It must hold at least one character that is not a space.

## Output

- `url` (string, required): https://grok.com/c/<conversationId>.
- `model` (string | null, required): The mode the conversation ran in, as Grok names it ("auto", "fast", "expert"...): the one the composer was set to.
- `steps` (array, required): What Grok did before it answered, in order, as Grok records it.
- `answer` (string, required): Grok's answer as it wrote it (Markdown), without its steps. Empty while pending, when Grok had written none yet.
- `effort` (string | null, required): The reasoning effort Grok chose ("LOW", "HIGH"...). Null when Grok gives none.
- `endedAt` (string | null, required): When Grok finished (ISO 8601, Grok's own clock): with startedAt, how long Grok took. Null while pending.
- `pending` (boolean, required): True when Grok was still answering when the run ended (about 3 minutes): the fields hold what Grok had recorded by then, and grok.com/get_chat_messages reads the rest once it ends. False when the answer is complete.
- `sources` (array, required): Every web page Grok's tools returned for this answer, once each, in order of first appearance: the pool the app lists as the answer's sources, not only the pages the answer names.
- `citations` (array, required): The pages Grok cites on its answer, the source chips the app draws on it, once each, in order. Each is also in sources. Empty when the answer cites none.
- `startedAt` (string | null, required): When Grok started working on the answer (ISO 8601, Grok's own clock).
- `conversationId` (string, required): The new conversation's id: pass it to grok.com/get_chat_messages to read the conversation again, for example once a pending answer ends.
- `waitingForUser` (boolean, required): True when Grok stopped to wait for the user (a question or an approval) before it goes on.

## FAQ

### What does "Ask Grok (grok.com)" do?

Send one message to Grok in a new conversation, in the mode the composer is set to, and wait until Grok ends its turn (up to about 3 minutes). Returns the conversation id, Grok's answer (Markdown), its steps in order (the step headings, and each tool call, such as a web search or an opened page, with what Grok gave the tool and what it returned), every web page those tools returned (the sources the app lists), the pages the answer cites, the model, the reasoning effort, and when Grok started and finished. A turn still running after about 3 minutes returns pending: read the rest with grok.com/get_chat_messages and the conversation id. waitingForUser says Grok stopped to wait for the user. A turn Grok ends with an error (for example a usage limit) fails with that error. Requires being signed in to grok.com. Each run starts a new conversation in the account.

### How do I automatically ask Grok (grok.com) on grok.com?

Ask an AI agent connected to Reduck to run reduck/grok.com/ask, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/grok.com/ask

### Is there a grok.com API to ask Grok (grok.com)?

You do not need one. "Ask Grok (grok.com)" drives the real grok.com pages in a browser, so it works whether or not grok.com offers an API for this.

### What information do I need to provide?

Required: question.

### What does it return?

It returns url, model, steps, answer, effort, endedAt, pending, sources, citations, startedAt, conversationId, waitingForUser.

### Do I need to be logged in to grok.com?

Yes. It acts as you on grok.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for grok.com.

### Does it change anything on grok.com, or only read data?

It makes changes on grok.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/grok.com/ask, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/grok.com/ask

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/grok.com/ask
