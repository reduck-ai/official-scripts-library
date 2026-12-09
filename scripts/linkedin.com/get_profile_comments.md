# Get LinkedIn profile comments

Automatically get LinkedIn profile comments on linkedin.com. Get the comments a LinkedIn profile left on posts, with the text, reactions and the post commented on.

- Site: linkedin.com
- Address: `reduck/linkedin.com/get_profile_comments`
- Updated: 2026-11-30 (v9)
- Author: Reduck AI (reduck)

## About

Use it to see what a person talks about before you contact them. Give the profile's public id and how many comments you want. Each comment comes with its age, reactions, and the post's author, text and link. It needs a browser signed in to LinkedIn.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/linkedin.com/get_profile_comments`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/linkedin.com/get_profile_comments
```

## Input

- `publicId` (string, required): LinkedIn public profile ID — the slug in linkedin.com/in/<publicId>/ (e.g. 'peter-csiba').
- `count` (integer, optional): Max number of the owner's comments to collect by scrolling the Comments activity feed. Default 10; the feed may return fewer if exhausted.

## Output

- `comments` (array, required)
- `complete` (boolean, required): true when the feed ended and every comment of it is returned; false when count stopped the list first.

## FAQ

### What does "Get LinkedIn profile comments" do?

Get the comments a LinkedIn profile has left on posts, from its Comments activity feed by public ID, scrolling to load up to count comments. Returns each comment's text/urn/age/reactions and the post it was made on (author, text, url).

### How do I automatically get LinkedIn profile comments on linkedin.com?

Ask an AI agent connected to Reduck to run reduck/linkedin.com/get_profile_comments, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/linkedin.com/get_profile_comments

### Is there a linkedin.com API to get LinkedIn profile comments?

You do not need one. "Get LinkedIn profile comments" drives the real linkedin.com pages in a browser, so it works whether or not linkedin.com offers an API for this.

### What information do I need to provide?

Required: publicId. Optional: count.

### What does it return?

It returns comments, complete.

### Do I need to be logged in to linkedin.com?

Yes. It acts as you on linkedin.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for linkedin.com.

### Does it change anything on linkedin.com, or only read data?

Unknown: its author has not declared whether it changes anything on linkedin.com, so treat it as if it could.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/linkedin.com/get_profile_comments, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/linkedin.com/get_profile_comments

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/linkedin.com/get_profile_comments
