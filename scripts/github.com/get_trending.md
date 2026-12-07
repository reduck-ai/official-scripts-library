# Get GitHub trending repositories

Automatically get GitHub trending repositories on github.com. List the trending repositories on GitHub, with stars, forks and the stars gained in the period.

- Site: github.com
- Address: `reduck/github.com/get_trending`
- Updated: 2026-11-30 (v4)
- Author: Reduck AI (reduck)

## About

Use it to follow popular open-source projects. You can filter by language and by period: daily, weekly or monthly. GitHub has no official API for this page. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/github.com/get_trending`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/github.com/get_trending
```

## Input

- `period` (string, optional): Date range (default daily)
- `language` (string, optional): Programming language filter, as typed on the page (e.g. "python", "typescript", "c++"). Omit for all languages.

## Output

- `count` (number, required)
- `repos` (array, required)
- `period` (string, required)
- `language` (string | null, optional)

## FAQ

### What does "Get GitHub trending repositories" do?

List GitHub's Trending repositories, a page with no official API, optionally filtered by language and period (daily/weekly/monthly). Returns repo, url, description, language, stars, forks, and stars gained over the period.

### How do I automatically get GitHub trending repositories on github.com?

Ask an AI agent connected to Reduck to run reduck/github.com/get_trending, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/github.com/get_trending

### Is there a github.com API to get GitHub trending repositories?

You do not need one. "Get GitHub trending repositories" drives the real github.com pages in a browser, so it works whether or not github.com offers an API for this.

### What information do I need to provide?

Optional: period, language.

### What does it return?

It returns count, repos, period, language.

### Do I need to be logged in to github.com?

No. It only uses pages of github.com that are reachable without signing in.

### Does it change anything on github.com, or only read data?

It only reads. It looks things up on github.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/github.com/get_trending, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/github.com/get_trending

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/github.com/get_trending
