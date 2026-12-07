# Block Instagram user

Automatically block Instagram user on instagram.com. Block an Instagram user from their profile.

- Site: instagram.com
- Address: `reduck/instagram.com/block_user`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Use it to stop an account from contacting you or seeing your content. It blocks the user as you and returns the username and user id. It fails if the profile shows no Block option, for example if the user is already blocked. It needs a browser signed in to Instagram.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/instagram.com/block_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/instagram.com/block_user
```

## Input

- `username` (string, required): Instagram handle without @, e.g. natgeo

## Output

- `user_id` (string, required)
- `blocking` (boolean, required): True once the block is active.
- `username` (string, required)

## FAQ

### What does "Block Instagram user" do?

Block an Instagram user from their profile. Fails loudly if the profile doesn't render a Block option (e.g. already blocked). Returns username, user_id, and blocking.

### How do I automatically block Instagram user on instagram.com?

Ask an AI agent connected to Reduck to run reduck/instagram.com/block_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instagram.com/block_user

### Is there a instagram.com API to block Instagram user?

You do not need one. "Block Instagram user" drives the real instagram.com pages in a browser, so it works whether or not instagram.com offers an API for this.

### What information do I need to provide?

Required: username.

### What does it return?

It returns user_id, blocking, username.

### Do I need to be logged in to instagram.com?

Yes. It acts as you on instagram.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for instagram.com.

### Does it change anything on instagram.com, or only read data?

It makes changes on instagram.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/instagram.com/block_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instagram.com/block_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/instagram.com/block_user
