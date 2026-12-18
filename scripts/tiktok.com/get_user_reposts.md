# Get TikTok user reposts

Automatically get TikTok user reposts on tiktok.com. List the videos a TikTok user has reposted, one page per run.

- Site: tiktok.com
- Address: `reduck/tiktok.com/get_user_reposts`
- Updated: 2026-11-30 (v7)
- Author: Reduck AI (reduck)

## About

Use it to see what a creator shares from others. Give it the username, then pass the returned cursor to get the next page. It needs a browser signed in to TikTok.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tiktok.com/get_user_reposts`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tiktok.com/get_user_reposts
```

## Input

- `username` (string, required): TikTok handle, with or without the leading @.
- `cursor` (string, optional): The cursor a previous run returned, for the next page. Omit for the first page.

## Output

- `cursor` (string | null, required): Pass as cursor to get the next page; null on the last page.
- `videos` (array, required): Reposted videos in TikTok's order. Each author is the original creator, not the reposting user.
- `hasMore` (boolean, required): True when TikTok has another page.
- `username` (string, required)

## FAQ

### What does "Get TikTok user reposts" do?

List the videos a TikTok user has reposted (from their Reposts tab), by @username, one page per run; pass the returned cursor to get the next page.

### How do I automatically get TikTok user reposts on tiktok.com?

Ask an AI agent connected to Reduck to run reduck/tiktok.com/get_user_reposts, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tiktok.com/get_user_reposts

### Is there a tiktok.com API to get TikTok user reposts?

You do not need one. "Get TikTok user reposts" drives the real tiktok.com pages in a browser, so it works whether or not tiktok.com offers an API for this.

### What information do I need to provide?

Required: username. Optional: cursor.

### What does it return?

It returns cursor, videos, hasMore, username.

### Do I need to be logged in to tiktok.com?

Yes. It acts as you on tiktok.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for tiktok.com.

### Does it change anything on tiktok.com, or only read data?

It only reads. It looks things up on tiktok.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tiktok.com/get_user_reposts, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tiktok.com/get_user_reposts

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tiktok.com/get_user_reposts
