# Get Threads profile

Automatically get Threads profile on threads.com. Get a Threads user's public profile: name, bio, avatar, website, topics and follower count.

- Site: threads.com
- Address: `reduck/threads.com/get_profile`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

Use it to look up a creator or a brand on Threads. It reads the profile only, not the posts. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/threads.com/get_profile`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/threads.com/get_profile
```

## Input

- `username` (string, required): Threads username, with or without the leading @

## Output

- `found` (boolean, required): Always true: a username with no viewable profile throws a UserError instead. Kept so existing callers keep working.
- `username` (string, required)
- `bio` (string | null, optional)
- `tags` (array, optional)
- `website` (string | null, optional)
- `avatarUrl` (string | null, optional)
- `displayName` (string | null, optional)
- `followersText` (string | null, optional): Raw follower count as displayed (locale-formatted, e.g. '12,6 M followers')

## FAQ

### What does "Get Threads profile" do?

Fetch a Threads user's profile: display name, bio, avatar, website, topic tags, and follower count.

### How do I automatically get Threads profile on threads.com?

Ask an AI agent connected to Reduck to run reduck/threads.com/get_profile, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/threads.com/get_profile

### Is there a threads.com API to get Threads profile?

You do not need one. "Get Threads profile" drives the real threads.com pages in a browser, so it works whether or not threads.com offers an API for this.

### What information do I need to provide?

Required: username.

### What does it return?

It returns bio, tags, found, website, username, avatarUrl, displayName, followersText.

### Do I need to be logged in to threads.com?

No. It only uses pages of threads.com that are reachable without signing in.

### Does it change anything on threads.com, or only read data?

It only reads. It looks things up on threads.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/threads.com/get_profile, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/threads.com/get_profile

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/threads.com/get_profile
