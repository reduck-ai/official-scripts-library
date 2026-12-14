# Get Reddit home feed

Automatically get Reddit home feed on reddit.com. Read your Reddit home feed one page at a time, in the order Reddit shows it.

- Site: reddit.com
- Address: `reduck/reddit.com/get_feed`
- Updated: 2026-12-07 (v11)
- Author: Reduck AI (reduck)

## About

Use it to see what Reddit shows you: posts from your communities, recommendations and ads. Each post comes with its title, link, community, author, score, comment count and text, and tells if it comes from a community you joined or if it is an ad. It is not r/popular: use the get_trending script for that. It needs a browser signed in to Reddit.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reddit.com/get_feed`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reddit.com/get_feed
```

## Input

- `feed` (string, optional): The tab of the home page to read. for_you: Reddit's recommendations mixed with posts from the communities the account joined. following: only posts from the communities and people the account follows. Default for_you, which is the tab Reddit opens first.
- `sort` (string, optional): The sort of the following feed. Default best, which is Reddit's own default. The for_you feed has no sort: omit sort, or set it to best.
- `time` (string, optional): Time window for the top sort of the following feed (Reddit applies it to top only, and uses day when you omit it). The for_you feed has no time window: omit it.
- `cursor` (string, optional): The nextCursor of the previous answer, to read the next page. Omit for the first page. Pass the same feed, sort and time as for the first page.

## Output

- `count` (number, required): Number of items on this page.
- `posts` (array, required)
- `nextCursor` (string | null, required): Pass as cursor to read the next page; null when the feed has no next page.

## FAQ

### What does "Get Reddit home feed" do?

Get the signed-in account's Reddit home feed, one page at a time. The home page has two tabs, and feed selects one. for_you (the default) is Reddit's recommendations mixed with posts from the communities the account joined, ad slots included. following has only posts from the communities and people the account follows. is_subscribed tells the two kinds of post apart: true for a post from a community the account joined, false for a recommendation or an ad. Not r/popular: use get_trending for the trending feed of all Reddit. Returns per item id, url, title, subreddit, author, created, score, num_comments, upvote_ratio, post_type, content_href, body, is_subscribed and is_promoted (an ad slot). An ad has no subreddit, because it is posted from a user profile. sort (best, hot, new, top) and time (the window of the top sort) apply to following only. For You has no sort, so a sort other than best, or a time, is refused with for_you. Each call returns one page as Reddit serves it (Reddit sets its size) and a nextCursor. To read the next page, pass it as cursor with the same feed, sort and time, and do not wait long: Reddit ranks best again over time, so a late cursor can repeat posts. nextCursor is null when the feed has no more posts: Following ends after a few days of posts. A cursor of one feed given with the other feed is refused.

### How do I automatically get Reddit home feed on reddit.com?

Ask an AI agent connected to Reduck to run reduck/reddit.com/get_feed, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reddit.com/get_feed

### Is there a reddit.com API to get Reddit home feed?

You do not need one. "Get Reddit home feed" drives the real reddit.com pages in a browser, so it works whether or not reddit.com offers an API for this.

### What information do I need to provide?

Optional: feed, sort, time, cursor.

### What does it return?

It returns count, posts, nextCursor.

### Do I need to be logged in to reddit.com?

Yes. It acts as you on reddit.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for reddit.com.

### Does it change anything on reddit.com, or only read data?

It only reads. It looks things up on reddit.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reddit.com/get_feed, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reddit.com/get_feed

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reddit.com/get_feed
