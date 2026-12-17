# List Discord direct messages

Automatically list Discord direct messages on discord.com. List your Discord direct messages, most recent first, with which ones are unread.

- Site: discord.com
- Address: `reduck/discord.com/list_dms`
- Updated: 2026-12-16 (v16)
- Author: Reduck AI (reduck)

## About

You get your one-to-one and group DMs as the Direct Messages sidebar shows them, with the number of unread messages on each. Nothing is marked as read. To read a conversation, pass its link to the read_messages script. It needs a browser signed in to Discord.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/discord.com/list_dms`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/discord.com/list_dms
```

## Input

- `limit` (integer, optional): Return at most this many conversations, from the top of the sidebar. Omit to list them all.

## Output

- `dms` (array, required): In sidebar order: the conversations the account marked as favorites first, then the others, most recent first in each.
- `count` (integer, required)

## FAQ

### What does "List Discord direct messages" do?

Lists the direct messages (DMs) of the signed-in Discord account, one-to-one and group DMs, in the order of the Direct Messages sidebar: the conversations the account marked as favorites first, then the others, most recent first in each. Each one comes with the conversation's name, its channelId, its url, whether it has unread messages (unread) and the number on its sidebar badge (mentionCount, 0 when none; in a DM Discord counts each unread message). Reading the list marks nothing as read. Pass a conversation's url to discord.com/read_messages to read it, or use discord.com/list_unreads for the unread messages themselves. Requires being logged in.

### How do I automatically list Discord direct messages on discord.com?

Ask an AI agent connected to Reduck to run reduck/discord.com/list_dms, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/discord.com/list_dms

### Is there a discord.com API to list Discord direct messages?

You do not need one. "List Discord direct messages" drives the real discord.com pages in a browser, so it works whether or not discord.com offers an API for this.

### What information do I need to provide?

Optional: limit.

### What does it return?

It returns dms, count.

### Do I need to be logged in to discord.com?

Yes. It acts as you on discord.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for discord.com.

### Does it change anything on discord.com, or only read data?

It only reads. It looks things up on discord.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/discord.com/list_dms, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/discord.com/list_dms

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/discord.com/list_dms
