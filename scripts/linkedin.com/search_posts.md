# Search LinkedIn posts

Automatically search LinkedIn posts on linkedin.com. Search LinkedIn posts by keyword, and get each post's full text, author and number of reactions, comments and reposts.

- Site: linkedin.com
- Address: `reduck/linkedin.com/search_posts`
- Updated: 2026-12-08 (v23)
- Author: Reduck AI (reduck)

## About

Use it to follow what people post about a topic, a brand or a competitor, or to find people who talk about a problem. Sort by date or by relevance, and keep only posts from the past day, week or month. Put a phrase in quotes for an exact match. It searches as your LinkedIn account, so a free account can reach LinkedIn's monthly search limit.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/linkedin.com/search_posts`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/linkedin.com/search_posts
```

## Input

- `limit` (integer, optional): Maximum posts to return (default 10). Results are scrolled until this many cards have loaded; fewer come back when the query has fewer posts.
- `sortBy` (string, optional): Result ordering: relevance (default) or date_posted.
- `keyword` (string, optional): Search terms, as typed into LinkedIn's content search. "keywords" is accepted as an alias for this field (it is what LinkedIn's own URL calls it).
- `keywords` (string, optional): Alias for "keyword" — same meaning; pass either one.
- `datePosted` (string, optional): Only posts from this period. Leave it out for all dates. This is LinkedIn's "Date posted" filter.
- `contentType` (string, optional): Only this type of post. "jobs" is LinkedIn's "Job posts" type: posts where someone offers a job. Leave it out for all types. This is LinkedIn's "Content type" filter.

## Output

- `posts` (array, required)
- `complete` (boolean, required): True only when LinkedIn showed the end of the results before limit was reached.
- `start` (number, optional)
- `total` (number | null, optional)

## FAQ

### What does "Search LinkedIn posts" do?

Search LinkedIn posts by keyword, newest first or by relevance. Returns each post's permalink (a lnkd.in short link) and activity urn, author name, profile URL and headline, full text, relative age, and reaction, comment and repost counts. Accepts limit (default 10) and sortBy ("relevance" | "date_posted"). Two optional filters, the same as LinkedIn's own: datePosted ("past-24h", "past-week" or "past-month") and contentType ("jobs" for LinkedIn's "Job posts" type, or "videos", "photos", "liveVideos", "documents"). The "jobs" type is narrow: many hiring posts are plain text and are not in it, so it often returns few posts or none. LinkedIn has no place filter for posts: put the place in the keyword. The same post can appear several times when several accounts share it.

### How do I automatically search LinkedIn posts on linkedin.com?

Ask an AI agent connected to Reduck to run reduck/linkedin.com/search_posts, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/linkedin.com/search_posts

### Is there a linkedin.com API to search LinkedIn posts?

You do not need one. "Search LinkedIn posts" drives the real linkedin.com pages in a browser, so it works whether or not linkedin.com offers an API for this.

### What information do I need to provide?

Optional: limit, sortBy, keyword, keywords, datePosted, contentType.

### What does it return?

It returns posts, start, total, complete.

### Do I need to be logged in to linkedin.com?

Yes. It acts as you on linkedin.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for linkedin.com.

### Does it change anything on linkedin.com, or only read data?

It only reads. It looks things up on linkedin.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/linkedin.com/search_posts, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/linkedin.com/search_posts

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/linkedin.com/search_posts
