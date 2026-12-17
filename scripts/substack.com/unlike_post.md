# Unlike Substack post

Automatically unlike Substack post on substack.com. Remove your like from a Substack post.

- Site: substack.com
- Address: `reduck/substack.com/unlike_post`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Use it to undo a like. It removes the like as you. It needs a browser signed in to Substack.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/substack.com/unlike_post`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/substack.com/unlike_post
```

## Input

- `url` (string, required): Full URL of the Substack post, e.g. https://example.substack.com/p/my-post-slug

## Output

- `url` (string, required)
- `liked` (boolean, required)
- `postId` (number, required)

## FAQ

### What does "Unlike Substack post" do?

Remove the logged-in account's like from a Substack post.

### How do I automatically unlike Substack post on substack.com?

Ask an AI agent connected to Reduck to run reduck/substack.com/unlike_post, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/substack.com/unlike_post

### Is there a substack.com API to unlike Substack post?

You do not need one. "Unlike Substack post" drives the real substack.com pages in a browser, so it works whether or not substack.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, liked, postId.

### Do I need to be logged in to substack.com?

Yes. It acts as you on substack.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for substack.com.

### Does it change anything on substack.com, or only read data?

It makes changes on substack.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/substack.com/unlike_post, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/substack.com/unlike_post

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/substack.com/unlike_post
