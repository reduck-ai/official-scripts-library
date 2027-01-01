# Search Callie products

Automatically search Callie products on callie.com. Search Callie (callie.com, personalized gifts, United States) by free text, one page at a time, with the choices of the shop's Sort By list: an order, or a price range. Returns the total, has_next_page and, for each product, its id, link (the input of Get Callie product), name, price in US dollars, the struck-through price before a discount, the saving under a condition (for example "Buy More Save More - Up to $5 Off!"), picture, rating and review count. For some words, such as "blanket" or "ring", the shop opens a category page: its products are returned, page_name and url say which page it is, and tag_groups gives the tags whose products the shop can put first. When nothing matches, the shop lists its nearest products instead of an empty list. A page past the last one returns an empty list. Cards show no stock, delivery or condition, so those fields are null: Get Callie product gives the delivery. The shop asks for no postcode, and its country list leads to its stores on other addresses.

- Site: callie.com
- Address: `reduck/callie.com/search-products`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/callie.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/callie.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the shop's search box.
- `page` (integer, optional): Page of results. has_next_page says when to stop.
- `sort` (string, optional): One choice of the shop's Sort By list, which holds orders (relevancy, price-desc, price-asc, best-selling, recommended) and price ranges in US dollars (under-20, 20-to-30, 30-to-40, over-40). The shop takes one at a time.
- `tags` (array, optional): Tags of a category page, by their id from tag_groups: the shop puts their products first and keeps the others after them. Only for words that the shop answers with a category page, and only with sort relevancy.
- `limit` (integer, optional): Products a page. The shop shows 20.

## Output

- `url` (string, required): The page of the results: the search page, or the category page the shop opens for these words.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `page_name` (string | null, optional): The name of the category page the shop opens for these words. Null for plain search results.
- `tag_groups` (array, optional): The tags of a category page, by group. Empty for plain search results.

## FAQ

### What does "Search Callie products" do?

Search Callie (callie.com, personalized gifts, United States) by free text, one page at a time, with the choices of the shop's Sort By list: an order, or a price range. Returns the total, has_next_page and, for each product, its id, link (the input of Get Callie product), name, price in US dollars, the struck-through price before a discount, the saving under a condition (for example "Buy More Save More - Up to $5 Off!"), picture, rating and review count. For some words, such as "blanket" or "ring", the shop opens a category page: its products are returned, page_name and url say which page it is, and tag_groups gives the tags whose products the shop can put first. When nothing matches, the shop lists its nearest products instead of an empty list. A page past the last one returns an empty list. Cards show no stock, delivery or condition, so those fields are null: Get Callie product gives the delivery. The shop asks for no postcode, and its country list leads to its stores on other addresses.

### How do I automatically search Callie products on callie.com?

Ask an AI agent connected to Reduck to run reduck/callie.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/callie.com/search-products

### Is there a callie.com API to search Callie products?

You do not need one. "Search Callie products" drives the real callie.com pages in a browser, so it works whether or not callie.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, tags, limit.

### What does it return?

It returns url, page, items, query, page_name, tag_groups, has_next_page, total_results.

### Do I need to be logged in to callie.com?

No. It only uses pages of callie.com that are reachable without signing in.

### Does it change anything on callie.com, or only read data?

It only reads. It looks things up on callie.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/callie.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/callie.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/callie.com/search-products
