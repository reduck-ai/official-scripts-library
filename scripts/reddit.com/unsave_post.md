# Unsave Reddit post

Automatically unsave Reddit post on reddit.com. Remove a Reddit post from your saved list.

- Site: reddit.com
- Address: `reduck/reddit.com/unsave_post`
- Updated: 2026-12-01 (v7)
- Author: Reduck AI (reduck)

## About

Give it the post's link. It removes the post from your saved posts, as you. If the post was not saved, nothing changes and the answer says so. It works only in your own browser, through the Reduck extension. It needs a browser signed in to Reddit.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reddit.com/unsave_post`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reddit.com/unsave_post
```

## Input

- `url` (string, required): Post URL (full or path)

## Output

- `saved` (boolean, required)
- `postId` (string, required)
- `changed` (boolean, required): False when not saved (no click, no mutation)

## FAQ

### What does "Unsave Reddit post" do?

Remove a Reddit post from your saved list by its URL. If it wasn't saved, nothing changes and changed is returned as false. Runs only via the browser extension, not the hosted cloud browser.

### How do I automatically unsave Reddit post on reddit.com?

Ask an AI agent connected to Reduck to run reduck/reddit.com/unsave_post, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reddit.com/unsave_post

### Is there a reddit.com API to unsave Reddit post?

You do not need one. "Unsave Reddit post" drives the real reddit.com pages in a browser, so it works whether or not reddit.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns saved, postId, changed.

### Do I need to be logged in to reddit.com?

Yes. It acts as you on reddit.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for reddit.com.

### Does it change anything on reddit.com, or only read data?

It makes changes on reddit.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reddit.com/unsave_post, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reddit.com/unsave_post

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reddit.com/unsave_post
