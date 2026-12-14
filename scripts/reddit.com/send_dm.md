# Send Reddit DM

Automatically send Reddit DM on reddit.com. Send a Reddit direct message to a user.

- Site: reddit.com
- Address: `reduck/reddit.com/send_dm`
- Updated: 2026-11-30 (v9)
- Author: Reduck AI (reduck)

## About

Give it the user, a subject and your message. Reddit asks for a subject, but it does not show in the conversation. You get back whether the message was sent. It fails if the user does not accept direct messages. It sends the message as you. It runs only on your own browser, through the Reduck extension. It needs a browser signed in to Reddit.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reddit.com/send_dm`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reddit.com/send_dm
```

## Input

- `to` (string, required): Recipient username, with or without u/ prefix
- `message` (string, required): Message body (max 10000 chars)
- `subject` (string, required): Message subject/title (max 100 chars); required by the form but not shown in the chat thread

## Output

- `to` (string, required): Recipient username the message was sent to (u/ prefix stripped)
- `sent` (boolean, required): True only when Reddit confirmed the message was sent

## FAQ

### What does "Send Reddit DM" do?

Send a Reddit direct message to a user. Returns sent and recipient. A subject is required by Reddit but won't appear in the conversation. Fails for recipients who don't accept DMs. Runs only via the browser extension, not the hosted cloud browser.

### How do I automatically send Reddit DM on reddit.com?

Ask an AI agent connected to Reduck to run reduck/reddit.com/send_dm, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reddit.com/send_dm

### Is there a reddit.com API to send Reddit DM?

You do not need one. "Send Reddit DM" drives the real reddit.com pages in a browser, so it works whether or not reddit.com offers an API for this.

### What information do I need to provide?

Required: to, subject, message.

### What does it return?

It returns to, sent.

### Do I need to be logged in to reddit.com?

Yes. It acts as you on reddit.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for reddit.com.

### Does it change anything on reddit.com, or only read data?

It makes changes on reddit.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reddit.com/send_dm, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reddit.com/send_dm

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reddit.com/send_dm
