# Mark Gmail thread as read

Automatically mark Gmail thread as read on mail.google.com. Mark a Gmail thread as read, in the Google account you choose.

- Site: mail.google.com
- Address: `reduck/mail.google.com/mark_read`
- Updated: 2026-12-01 (v8)
- Author: Reduck AI (reduck)

## About

Give it the thread id. It works wherever the thread is filed, and it reports success only when Gmail shows the thread as read. A thread that is already read is not changed, so it is safe to run again. An unknown id is refused. It needs a browser signed in to Gmail.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mail.google.com/mark_read`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mail.google.com/mark_read
```

## Input

- `threadId` (string, required): Hex legacy thread id (as returned by search_emails).
- `account` (string, optional): The Google account whose thread this is: its email address, or Gmail's account number in this browser (e.g. "2"). The run fails if that account is not signed in. Omit for the first signed-in account (u/0).

## Output

- `read` (boolean, required)
- `threadId` (string, required)
- `already_read` (boolean, optional): true = the thread was already read; nothing was clicked.

## FAQ

### What does "Mark Gmail thread as read" do?

Mark a Gmail thread as read by its hex threadId, in the chosen Google account, wherever the thread is filed. Returns read, threadId and already_read. Safe to repeat: a thread that is already read returns already_read:true without changing anything. Success is reported only once Gmail has saved the change and a fresh read shows the thread read. An unknown or malformed id is refused without changing anything.

### How do I automatically mark Gmail thread as read on mail.google.com?

Ask an AI agent connected to Reduck to run reduck/mail.google.com/mark_read, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mail.google.com/mark_read

### Is there a mail.google.com API to mark Gmail thread as read?

You do not need one. "Mark Gmail thread as read" drives the real mail.google.com pages in a browser, so it works whether or not mail.google.com offers an API for this.

### What information do I need to provide?

Required: threadId. Optional: account.

### What does it return?

It returns read, threadId, already_read.

### Do I need to be logged in to mail.google.com?

Yes. It acts as you on mail.google.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for mail.google.com.

### Does it change anything on mail.google.com, or only read data?

It makes changes on mail.google.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mail.google.com/mark_read, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mail.google.com/mark_read

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mail.google.com/mark_read
