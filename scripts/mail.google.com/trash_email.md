# Trash Gmail thread

Automatically trash Gmail thread on mail.google.com. Move a Gmail thread to the Bin.

- Site: mail.google.com
- Address: `reduck/mail.google.com/trash_email`
- Updated: 2026-12-01 (v9)
- Author: Reduck AI (reduck)

## About

Give it the thread's id. It moves the thread to the Bin as you, and confirms only when the thread is really there. If something goes wrong, it fails with a clear error and nothing else is deleted. It needs a browser signed in to Gmail.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mail.google.com/trash_email`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mail.google.com/trash_email
```

## Input

- `threadId` (string, required): Hex legacy thread id (as returned by search_emails).
- `account` (string, optional): Google account email to act as (authuser=). Without it Gmail picks u/0, nondeterministic in a multi-account browser jar.

## Output

- `trashed` (boolean, required)
- `threadId` (string, required)
- `page` (integer, optional): Which All Mail page the thread was found on (1-based).

## FAQ

### What does "Trash Gmail thread" do?

Move a Gmail thread to the Bin by its hex threadId. Returns trashed and threadId only once the thread is confirmed in the Bin; otherwise it fails with an error naming what happened, and nothing else is deleted.

### How do I automatically trash Gmail thread on mail.google.com?

Ask an AI agent connected to Reduck to run reduck/mail.google.com/trash_email, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mail.google.com/trash_email

### Is there a mail.google.com API to trash Gmail thread?

You do not need one. "Trash Gmail thread" drives the real mail.google.com pages in a browser, so it works whether or not mail.google.com offers an API for this.

### What information do I need to provide?

Required: threadId. Optional: account.

### What does it return?

It returns page, trashed, threadId.

### Do I need to be logged in to mail.google.com?

Yes. It acts as you on mail.google.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for mail.google.com.

### Does it change anything on mail.google.com, or only read data?

It makes changes on mail.google.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mail.google.com/trash_email, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mail.google.com/trash_email

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mail.google.com/trash_email
