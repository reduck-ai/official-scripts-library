# Like Substack post

Automatically like Substack post on substack.com. Like a Substack post from your account.

- Site: substack.com
- Address: `reduck/substack.com/like_post`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

Use it to like posts as part of your reading or engagement routine. It likes the post as you. It needs a browser signed in to Substack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/substack.com/like_post`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/substack.com/like_post
```

## Input

- `url` (string, required): Full URL of the Substack post, e.g. https://example.substack.com/p/my-post-slug

## Output

- `url` (string, required)
- `liked` (boolean, required)
- `postId` (number, required)
- `alreadyLiked` (boolean, optional): True when the post was already liked, so nothing was clicked.

## FAQ

### What does "Like Substack post" do?

Like a Substack post as the logged-in account.

### How do I automatically like Substack post on substack.com?

Ask an AI agent connected to Reduck to run reduck/substack.com/like_post, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/substack.com/like_post

### Is there a substack.com API to like Substack post?

You do not need one. "Like Substack post" drives the real substack.com pages in a browser, so it works whether or not substack.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, liked, postId, alreadyLiked.

### Do I need to be logged in to substack.com?

Yes. It acts as you on substack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for substack.com.

### Does it change anything on substack.com, or only read data?

It makes changes on substack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/substack.com/like_post, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/substack.com/like_post

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/substack.com/like_post
