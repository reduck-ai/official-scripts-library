# Follow Instagram user

Automatically follow Instagram user on instagram.com. Follow an Instagram account from its profile.

- Site: instagram.com
- Address: `reduck/instagram.com/follow_user`
- Updated: 2026-12-01 (v9)
- Author: Reduck AI (reduck)

## About

It follows the account as you. For a private account, it sends a follow request. You get your follow status, whether the account follows you, and its user id. It fails if there is no Follow button, for example when you already follow the account. It needs a browser signed in to Instagram.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/instagram.com/follow_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/instagram.com/follow_user
```

## Input

- `username` (string, required): Instagram handle without @, e.g. davidguetta

## Output

- `user_id` (string, required)
- `username` (string, required)
- `following` (boolean, required): True once the follow is active (public accounts). False with outgoing_request=true means a pending request to a private account.
- `followed_by` (boolean, required): Whether the target already follows the caller back.
- `outgoing_request` (boolean, required): True when the target is private and the follow request is awaiting approval.

## FAQ

### What does "Follow Instagram user" do?

Follow an Instagram user from their profile. outgoing_request=true means a pending request to a private account; fails if there's no Follow button (already followed/requested). Returns following, outgoing_request, followed_by, user_id.

### How do I automatically follow Instagram user on instagram.com?

Ask an AI agent connected to Reduck to run reduck/instagram.com/follow_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instagram.com/follow_user

### Is there a instagram.com API to follow Instagram user?

You do not need one. "Follow Instagram user" drives the real instagram.com pages in a browser, so it works whether or not instagram.com offers an API for this.

### What information do I need to provide?

Required: username.

### What does it return?

It returns user_id, username, following, followed_by, outgoing_request.

### Do I need to be logged in to instagram.com?

Yes. It acts as you on instagram.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for instagram.com.

### Does it change anything on instagram.com, or only read data?

It makes changes on instagram.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/instagram.com/follow_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instagram.com/follow_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/instagram.com/follow_user
