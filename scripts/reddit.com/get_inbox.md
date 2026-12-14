# Get Reddit chat inbox

Automatically get Reddit chat inbox on reddit.com. List the conversations of your Reddit chat inbox, newest activity first, with the last message of each.

- Site: reddit.com
- Address: `reduck/reddit.com/get_inbox`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

Use it to see who wrote to you and what is unread. For each chat you get its link, name, type, unread count, other members and the last message with its time. Chat requests you have not accepted are marked as invites. It works only on your own browser through the Reduck extension. It needs a browser signed in to Reddit.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reddit.com/get_inbox`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reddit.com/get_inbox
```

## Input

- `limit` (integer, optional): Maximum number of conversations to return, newest activity first. Omit for every conversation the chat client holds.

## Output

- `me` (string, required): The signed-in account as chat identifies it, e.g. "@t2_29fgxvhi79:reddit.com" — the id `sent_by_me` compares senders against. Chat speaks account ids, not usernames; reddit.com/whoami names the account.
- `count` (number, required): How many conversations are returned (after `limit`).
- `conversations` (array, required)

## FAQ

### What does "Get Reddit chat inbox" do?

List the conversations in your Reddit chat inbox (DMs), newest activity first: room id + url, name, chat type, your membership (invite = a chat request you have not accepted), unread count, the other members, and the last message with its direction and real timestamp. Returns the whole inbox, not only what's currently visible on screen. Threads are a separate surface and are not listed. Runs only via the browser extension, not the hosted cloud browser.

### How do I automatically get Reddit chat inbox on reddit.com?

Ask an AI agent connected to Reduck to run reduck/reddit.com/get_inbox, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reddit.com/get_inbox

### Is there a reddit.com API to get Reddit chat inbox?

You do not need one. "Get Reddit chat inbox" drives the real reddit.com pages in a browser, so it works whether or not reddit.com offers an API for this.

### What information do I need to provide?

Optional: limit.

### What does it return?

It returns me, count, conversations.

### Do I need to be logged in to reddit.com?

Yes. It acts as you on reddit.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for reddit.com.

### Does it change anything on reddit.com, or only read data?

It only reads. It looks things up on reddit.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reddit.com/get_inbox, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reddit.com/get_inbox

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reddit.com/get_inbox
