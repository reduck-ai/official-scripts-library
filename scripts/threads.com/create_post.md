# Create Threads post

Automatically create Threads post on threads.com. Publish a text post on Threads.

- Site: threads.com
- Address: `reduck/threads.com/create_post`
- Updated: 2026-12-01 (v11)
- Author: Reduck AI (reduck)

## About

Use it to post on Threads from a chat or a workflow. It publishes the post as you, from the account the browser uses. It needs a browser signed in to Threads.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/threads.com/create_post`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/threads.com/create_post
```

## Input

- `text` (string, required): Post body, max 500 characters (Threads' own limit).

## Output

- `text` (string, required)
- `username` (string, required)
- `published` (boolean, required)
- `postId` (string | null, optional)
- `createdAt` (string | null, optional)
- `permalink` (string | null, optional)

## FAQ

### What does "Create Threads post" do?

Publish a new text post (thread) to Threads from the logged-in account.

### How do I automatically create Threads post on threads.com?

Ask an AI agent connected to Reduck to run reduck/threads.com/create_post, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/threads.com/create_post

### Is there a threads.com API to create Threads post?

You do not need one. "Create Threads post" drives the real threads.com pages in a browser, so it works whether or not threads.com offers an API for this.

### What information do I need to provide?

Required: text.

### What does it return?

It returns text, postId, username, createdAt, permalink, published.

### Do I need to be logged in to threads.com?

Yes. It acts as you on threads.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for threads.com.

### Does it change anything on threads.com, or only read data?

It makes changes on threads.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/threads.com/create_post, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/threads.com/create_post

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/threads.com/create_post
