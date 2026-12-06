# Find Facebook groups by keyword

Automatically find Facebook groups by keyword on facebook.com. Find Facebook groups by keyword, with their number of members and posts per day.

- Site: facebook.com
- Address: `reduck/facebook.com/search_groups`
- Updated: 2026-11-30 (v11)
- Author: Reduck AI (reduck)

## About

Use it to find the groups where your audience talks, and to pick the most active ones. Each group comes with its link and whether it is public or private. It needs a browser signed in to Facebook.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/facebook.com/search_groups`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/facebook.com/search_groups
```

## Input

- `query` (string, required): Free-text search, e.g. "automatisation IA".
- `limit` (integer, optional): Max groups to return. The page is infinite-scroll; the script scrolls until it has this many cards or the list is exhausted.

## FAQ

### What does "Find Facebook groups by keyword" do?

Find Facebook groups by keyword with member counts and posting activity, as structured data. Search Facebook groups by keyword. Returns groupId, name, url, privacy, members, postsPerDay. Results are infinite-scroll, capped by limit.

### How do I automatically find Facebook groups by keyword on facebook.com?

Ask an AI agent connected to Reduck to run reduck/facebook.com/search_groups, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/facebook.com/search_groups

### Is there a facebook.com API to find Facebook groups by keyword?

You do not need one. "Find Facebook groups by keyword" drives the real facebook.com pages in a browser, so it works whether or not facebook.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: limit.

### Do I need to be logged in to facebook.com?

Yes. It acts as you on facebook.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for facebook.com.

### Does it change anything on facebook.com, or only read data?

It only reads. It looks things up on facebook.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/facebook.com/search_groups, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/facebook.com/search_groups

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/facebook.com/search_groups
