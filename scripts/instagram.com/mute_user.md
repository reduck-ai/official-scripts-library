# Mute a followed Instagram account

Automatically mute a followed Instagram account on instagram.com. Mute the posts, the stories, or both, of an Instagram account you follow.

- Site: instagram.com
- Address: `reduck/instagram.com/mute_user`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Use it to see less of an account in your feed without unfollowing it. Instagram does not tell the account that you muted it. It works only on accounts you follow. It needs a browser signed in to Instagram.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/instagram.com/mute_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/instagram.com/mute_user
```

## Input

- `username` (string, required): The account's username to mute
- `posts` (boolean, optional): Mute their posts from your feed. Omit to leave unchanged.
- `stories` (boolean, optional): Mute their stories. Omit to leave unchanged.

## Output

- `username` (string, required)
- `postsMuted` (boolean, required)
- `storiesMuted` (boolean, required)

## FAQ

### What does "Mute a followed Instagram account" do?

Mute an Instagram account's posts and/or stories from your feed (requires following them). Instagram does not notify the muted account.

### How do I automatically mute a followed Instagram account on instagram.com?

Ask an AI agent connected to Reduck to run reduck/instagram.com/mute_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instagram.com/mute_user

### Is there a instagram.com API to mute a followed Instagram account?

You do not need one. "Mute a followed Instagram account" drives the real instagram.com pages in a browser, so it works whether or not instagram.com offers an API for this.

### What information do I need to provide?

Required: username. Optional: posts, stories.

### What does it return?

It returns username, postsMuted, storiesMuted.

### Do I need to be logged in to instagram.com?

Yes. It acts as you on instagram.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for instagram.com.

### Does it change anything on instagram.com, or only read data?

It makes changes on instagram.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/instagram.com/mute_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instagram.com/mute_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/instagram.com/mute_user
