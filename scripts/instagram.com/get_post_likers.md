# Get Instagram post likers

Automatically get Instagram post likers on instagram.com. Get the accounts that liked an Instagram post or reel.

- Site: instagram.com
- Address: `reduck/instagram.com/get_post_likers`
- Updated: 2026-12-01 (v8)
- Author: Reduck AI (reduck)

## About

Use it to see who engaged with a post. You get the like count and, for each liker, the username, full name, private and verified status, and if you follow each other. On popular posts, Instagram shows only part of the likers, not all of them. It needs a browser signed in to Instagram.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/instagram.com/get_post_likers`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/instagram.com/get_post_likers
```

## Input

- `code` (string, required): Post shortcode, e.g. the X in instagram.com/p/X/
- `count` (integer, optional): Max likers to return

## Output

- `code` (string, required)
- `likers` (array, required)
- `url` (string, optional)
- `complete` (boolean, optional): False when count cut the list or Instagram listed fewer likers than like_count
- `like_count` (integer | null, optional)
- `available_count` (integer, optional): How many liker entries Instagram exposed in this preview response — its own cap, not the same as like_count

## FAQ

### What does "Get Instagram post likers" do?

Fetch the accounts that liked an Instagram post or reel by shortcode. Returns like_count, available_count (how many liker entries Instagram exposed in this preview — its own cap, not the full like_count for popular posts), and likers (username, full_name, is_private, is_verified, following, followed_by, profile_pic_url).

### How do I automatically get Instagram post likers on instagram.com?

Ask an AI agent connected to Reduck to run reduck/instagram.com/get_post_likers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instagram.com/get_post_likers

### Is there a instagram.com API to get Instagram post likers?

You do not need one. "Get Instagram post likers" drives the real instagram.com pages in a browser, so it works whether or not instagram.com offers an API for this.

### What information do I need to provide?

Required: code. Optional: count.

### What does it return?

It returns url, code, likers, complete, like_count, available_count.

### Do I need to be logged in to instagram.com?

Yes. It acts as you on instagram.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for instagram.com.

### Does it change anything on instagram.com, or only read data?

It only reads. It looks things up on instagram.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/instagram.com/get_post_likers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instagram.com/get_post_likers

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/instagram.com/get_post_likers
