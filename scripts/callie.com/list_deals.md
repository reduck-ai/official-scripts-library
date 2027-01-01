# List Callie deals

Automatically list Callie deals on callie.com. List the products of the Sale page of Callie (callie.com, personalized gifts, United States), one page at a time: each one's id, link (the input of Get Callie product), name, price in US dollars, the struck-through price before the discount, picture, rating and review count, with the total and has_next_page. Takes the shop's orders or price ranges, or tags of the page (Keychain, For Baby, Wooden…), whose products the shop puts first, by the ids in tag_groups. tabs lists the shop's deals pages: today, the Sale page alone. An empty list means nothing is on sale for that choice, or a page past the last one. Cards show no stock, delivery or condition, so those fields are null: Get Callie product gives the delivery.

- Site: callie.com
- Address: `reduck/callie.com/list_deals`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/callie.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/callie.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs.
- `page` (integer, optional): Page of the list. has_next_page says when to stop.
- `sort` (string, optional): An order (relevancy, price-desc, price-asc, best-selling, recommended) or a price range in US dollars (under-20, 20-to-30, 30-to-40, over-40). The shop takes one at a time.
- `tags` (array, optional): Tags of the page, by their id from tag_groups: the shop puts their products first and keeps the others after them. Only with sort relevancy.
- `limit` (integer, optional): Products a page. The shop shows 20.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `tag_groups` (array, optional): The tags of the page, by group.

## FAQ

### What does "List Callie deals" do?

List the products of the Sale page of Callie (callie.com, personalized gifts, United States), one page at a time: each one's id, link (the input of Get Callie product), name, price in US dollars, the struck-through price before the discount, picture, rating and review count, with the total and has_next_page. Takes the shop's orders or price ranges, or tags of the page (Keychain, For Baby, Wooden…), whose products the shop puts first, by the ids in tag_groups. tabs lists the shop's deals pages: today, the Sale page alone. An empty list means nothing is on sale for that choice, or a page past the last one. Cards show no stock, delivery or condition, so those fields are null: Get Callie product gives the delivery.

### How do I automatically list Callie deals on callie.com?

Ask an AI agent connected to Reduck to run reduck/callie.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/callie.com/list_deals

### Is there a callie.com API to list Callie deals?

You do not need one. "List Callie deals" drives the real callie.com pages in a browser, so it works whether or not callie.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, tags, limit.

### What does it return?

It returns tab, url, page, tabs, deals, tag_groups, has_next_page, total_results.

### Do I need to be logged in to callie.com?

No. It only uses pages of callie.com that are reachable without signing in.

### Does it change anything on callie.com, or only read data?

It only reads. It looks things up on callie.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/callie.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/callie.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/callie.com/list_deals
