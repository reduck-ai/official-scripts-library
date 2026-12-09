# Like LinkedIn post

Automatically like LinkedIn post on linkedin.com. Like a LinkedIn post from its link.

- Site: linkedin.com
- Address: `reduck/linkedin.com/react_post`
- Updated: 2026-11-30 (v25)
- Author: Reduck AI (reduck)

## About

Use it to support posts from your network. It gives only the default Like, not the other reactions, and it likes the post itself, not a comment. If you already liked the post, it tells you so and does not fail. It likes the post as you. It needs a browser signed in to LinkedIn.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/linkedin.com/react_post`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/linkedin.com/react_post
```

## Input

- `postUrl` (string, required): LinkedIn post permalink, e.g. https://www.linkedin.com/feed/update/urn:li:activity:123.../ or https://www.linkedin.com/posts/<slug>.
- `reaction` (string, optional): Reaction type. v1 supports only "like"; other values error.

## Output

- `status` (string, required)
- `postUrl` (string, required)
- `account_used` (object, required): The real account the reaction was performed under, echoed from the session/UI.
- `verified_on_page` (boolean, required): True if the script independently reloaded the post permalink and confirmed the react control's reacted state, not just that the click's own in-page state change fired. Always true on an already_reacted hit (the pre-existing state was what was matched).
- `reaction` (string, optional)

## FAQ

### What does "Like LinkedIn post" do?

Like a LinkedIn post by its permalink. Only the default Like reaction is supported (not celebrate, support, love, insightful, or funny), and it likes the main post itself, not an individual comment. Safe to call again on a post you already liked — it reports that instead of erroring.

### How do I automatically like LinkedIn post on linkedin.com?

Ask an AI agent connected to Reduck to run reduck/linkedin.com/react_post, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/linkedin.com/react_post

### Is there a linkedin.com API to like LinkedIn post?

You do not need one. "Like LinkedIn post" drives the real linkedin.com pages in a browser, so it works whether or not linkedin.com offers an API for this.

### What information do I need to provide?

Required: postUrl. Optional: reaction.

### What does it return?

It returns status, postUrl, reaction, account_used, verified_on_page.

### Do I need to be logged in to linkedin.com?

Yes. It acts as you on linkedin.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for linkedin.com.

### Does it change anything on linkedin.com, or only read data?

It makes changes on linkedin.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/linkedin.com/react_post, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/linkedin.com/react_post

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/linkedin.com/react_post
