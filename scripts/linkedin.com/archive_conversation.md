# Archive/restore LinkedIn conversation

Archive a LinkedIn conversation, or bring an archived one back to your inbox.

- Site: linkedin.com
- Address: `reduck/linkedin.com/archive_conversation`
- Updated: 2026-12-07 (v7)
- Author: Reduck AI (reduck)

## About

Give it the conversation link from the list_inbox script. It tells you if the conversation was archived or restored. It opens the conversation, so it marks it as read. To archive many conversations without opening them, use the bulk_conversations script. It changes your inbox as you. It needs a browser signed in to LinkedIn.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/linkedin.com/archive_conversation`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/linkedin.com/archive_conversation
```

## Input

- `threadUrl` (string, required): URL of the conversation thread, e.g. https://www.linkedin.com/messaging/thread/<id>/ (from list_inbox)

## Output

- `status` (string, required): What happened: "archived" = the conversation was moved out of the inbox; "restored" = an already-archived conversation was moved back into the inbox
- `threadUrl` (string, required)

## FAQ

### What does "Archive/restore LinkedIn conversation" do?

Archive or restore one conversation in classic LinkedIn messaging (not Sales Navigator), by its thread URL from linkedin.com/list_inbox. Running it on a conversation in the inbox archives it; running it on an archived conversation brings it back to the inbox. Returns which one happened (archived or restored). It opens the conversation, which marks it as read. To archive several conversations at once, without opening them, use linkedin.com/bulk_conversations instead. A conversation the account cannot open fails with a clear message.

### What information do I need to provide?

Required: threadUrl.

### What does it return?

It returns status, threadUrl.

### Do I need to be logged in to linkedin.com?

Yes. It acts as you on linkedin.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for linkedin.com.

### Does it change anything on linkedin.com, or only read data?

It makes changes on linkedin.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/linkedin.com/archive_conversation, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/linkedin.com/archive_conversation

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/linkedin.com/archive_conversation
