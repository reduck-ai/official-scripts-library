# Create a Discord forum post

Automatically create a Discord forum post on discord.com. Create a new post in a Discord forum channel, with a title and an opening message.

- Site: discord.com
- Address: `reduck/discord.com/create_forum_post`
- Updated: 2026-12-01 (v14)
- Author: Reduck AI (reduck)

## About

Use it to start a topic in a forum channel, where the post_message script cannot write. It posts as you and gives the new post's link and ids. If a post with the same title exists, it tells you and does not make a copy. To reply to a post, use post_message with the post's link. It needs a browser signed in to Discord.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/discord.com/create_forum_post`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/discord.com/create_forum_post
```

## Input

- `title` (string, required): The post title, shown as the thread name in the forum listing. An existing post with this exact title is reported rather than duplicated.
- `content` (string, required): The opening message body of the post.
- `channelUrl` (string, required): Full forum channel URL, e.g. https://discord.com/channels/<guildId>/<channelId>. Get one from discord.com/list_channels or create one with discord.com/create_channel (type: forum).

## Output

- `url` (string, required)
- `name` (string, required)
- `threadId` (string, required)
- `already_present` (boolean, required): True when a post with this exact title already existed, in which case it is reported rather than duplicated.
- `parentId` (string | null, optional)
- `verified_on_page` (boolean, optional): Whether the post was confirmed visible in the forum after creation.
- `response_captured` (boolean, optional): False when Discord's confirmation of the new post was not received and the post was identified from the forum listing instead. The post is still real.

## FAQ

### What does "Create a Discord forum post" do?

Create a post in a Discord forum channel, with a title and an opening message. Forum channels only accept posts, so discord.com/post_message cannot write to one directly. Returns the new post's threadId, name, url, parentId and opening message id. A post with the exact same title is reported rather than duplicated. To reply to an existing post, use discord.com/post_message with the post's url; to list a forum's posts, use discord.com/list_forum_posts.

### How do I automatically create a Discord forum post on discord.com?

Ask an AI agent connected to Reduck to run reduck/discord.com/create_forum_post, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/discord.com/create_forum_post

### Is there a discord.com API to create a Discord forum post?

You do not need one. "Create a Discord forum post" drives the real discord.com pages in a browser, so it works whether or not discord.com offers an API for this.

### What information do I need to provide?

Required: channelUrl, title, content.

### What does it return?

It returns url, name, parentId, threadId, already_present, verified_on_page, response_captured.

### Do I need to be logged in to discord.com?

Yes. It acts as you on discord.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for discord.com.

### Does it change anything on discord.com, or only read data?

It makes changes on discord.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/discord.com/create_forum_post, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/discord.com/create_forum_post

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/discord.com/create_forum_post
