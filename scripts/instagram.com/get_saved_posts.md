# List the signed-in account's saved Instagram posts

Automatically list the signed-in account's saved Instagram posts on instagram.com. List the Instagram posts you saved, with owner, caption, like count and date.

- Site: instagram.com
- Address: `reduck/instagram.com/get_saved_posts`
- Updated: 2026-12-01 (v10)
- Author: Reduck AI (reduck)

## About

Use it to review or export your saved posts. It reads the All posts collection. The answer tells you if more saved posts exist. An account with nothing saved gives an empty list. It needs a browser signed in to Instagram.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/instagram.com/get_saved_posts`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/instagram.com/get_saved_posts
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `posts` (array, required)
- `moreAvailable` (boolean, required)

## FAQ

### What does "List the signed-in account's saved Instagram posts" do?

List the posts the signed-in Instagram account has saved (bookmarked), from the "All posts" saved collection. Returns each post's short code and link, owner username, caption text, like count, and taken-at timestamp, plus whether more saved posts exist. An account with nothing saved returns an empty list. Only you can see what you've saved: this is your own private list.

### How do I automatically list the signed-in account's saved Instagram posts on instagram.com?

Ask an AI agent connected to Reduck to run reduck/instagram.com/get_saved_posts, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instagram.com/get_saved_posts

### Is there a instagram.com API to list the signed-in account's saved Instagram posts?

You do not need one. "List the signed-in account's saved Instagram posts" drives the real instagram.com pages in a browser, so it works whether or not instagram.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, posts, moreAvailable.

### Do I need to be logged in to instagram.com?

Yes. It acts as you on instagram.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for instagram.com.

### Does it change anything on instagram.com, or only read data?

It only reads. It looks things up on instagram.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/instagram.com/get_saved_posts, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instagram.com/get_saved_posts

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/instagram.com/get_saved_posts
