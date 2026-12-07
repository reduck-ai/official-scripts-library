# Get Instagram home feed

Automatically get Instagram home feed on instagram.com. Get the posts from your Instagram home feed.

- Site: instagram.com
- Address: `reduck/instagram.com/get_feed`
- Updated: 2026-12-01 (v6)
- Author: Reduck AI (reduck)

## About

Use it to see what Instagram shows you on your home (For You) feed. The posts are the ones Instagram picks for your account. It needs a browser signed in to Instagram.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/instagram.com/get_feed`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/instagram.com/get_feed
```

## Input

- `count` (integer, optional): Number of home-feed posts to return (scrolls to load more). Default 12.

## Output

- `posts` (array, required)

## FAQ

### What does "Get Instagram home feed" do?

Fetch the posts from your Instagram home (For You) feed.

### How do I automatically get Instagram home feed on instagram.com?

Ask an AI agent connected to Reduck to run reduck/instagram.com/get_feed, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instagram.com/get_feed

### Is there a instagram.com API to get Instagram home feed?

You do not need one. "Get Instagram home feed" drives the real instagram.com pages in a browser, so it works whether or not instagram.com offers an API for this.

### What information do I need to provide?

Optional: count.

### What does it return?

It returns posts.

### Do I need to be logged in to instagram.com?

Yes. It acts as you on instagram.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for instagram.com.

### Does it change anything on instagram.com, or only read data?

Unknown: its author has not declared whether it changes anything on instagram.com, so treat it as if it could.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/instagram.com/get_feed, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instagram.com/get_feed

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/instagram.com/get_feed
