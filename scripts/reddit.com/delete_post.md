# Delete Reddit post

Automatically delete Reddit post on reddit.com. Delete one of your own Reddit posts from its link.

- Site: reddit.com
- Address: `reduck/reddit.com/delete_post`
- Updated: 2026-12-01 (v8)
- Author: Reduck AI (reduck)

## About

Use it to remove a post you no longer want online. It deletes the post as you, and you cannot undo it. It works only on your own posts. It runs only on your own browser through the Reduck extension. It needs a browser signed in to Reddit.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reddit.com/delete_post`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reddit.com/delete_post
```

## Input

- `url` (string, required): Post URL (full or path)

## Output

- `postId` (string, required)
- `deleted` (boolean, required)
- `account_used` (string, required): The real logged-in Reddit handle that performed the action, read from the page's own account drawer (not assumed from args)
- `already_present` (boolean, required): True when the post was already gone (removed/deleted) before this call — idempotent no-op, no mutation attempted
- `verified_on_page` (boolean, required): Whether the script reloaded the post's URL afterward and confirmed it's actually gone

## FAQ

### What does "Delete Reddit post" do?

Delete your own Reddit post by its URL. Returns deleted and postId. This is irreversible and only works on your own posts. Runs only via the browser extension, not the hosted cloud browser.

### How do I automatically delete Reddit post on reddit.com?

Ask an AI agent connected to Reduck to run reduck/reddit.com/delete_post, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reddit.com/delete_post

### Is there a reddit.com API to delete Reddit post?

You do not need one. "Delete Reddit post" drives the real reddit.com pages in a browser, so it works whether or not reddit.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns postId, deleted, account_used, already_present, verified_on_page.

### Do I need to be logged in to reddit.com?

Yes. It acts as you on reddit.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for reddit.com.

### Does it change anything on reddit.com, or only read data?

It makes changes on reddit.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reddit.com/delete_post, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reddit.com/delete_post

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reddit.com/delete_post
