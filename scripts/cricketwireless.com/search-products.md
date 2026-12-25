# Search Cricket Wireless phones

Automatically search Cricket Wireless phones on cricketwireless.com. Search the phones and devices of Cricket Wireless by free-text query, as the Phones tab of Cricket's site search shows them, 20 a page: each result's name, product page URL, picture, description, storage capacity, product type and, for a pre-owned phone, the condition its name gives, with Cricket's id. Cricket's search shows no price, stock, delivery, rating, filter or sort, so those fields are null: the product page gives the price, the stock and the delivery. Returns total_results and has_next_page; pass page for the next page. One phone can appear once per color or storage, each with its own URL. When nothing matches, items is empty and no_match is true (the site then shows its whole phone list instead).

- Site: cricketwireless.com
- Address: `reduck/cricketwireless.com/search-products`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cricketwireless.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example iphone or galaxy.
- `page` (integer, optional): Result page, 20 results a page. has_next_page says when to stop.

## Output

- `url` (string, required): The search page for this query.
- `page` (integer, required)
- `items` (array, required): The results of this page, in the site's order.
- `query` (string, required)
- `no_match` (boolean, required): True when no phone matches the query.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): How many phones match the query, over all pages.

## FAQ

### What does "Search Cricket Wireless phones" do?

Search the phones and devices of Cricket Wireless by free-text query, as the Phones tab of Cricket's site search shows them, 20 a page: each result's name, product page URL, picture, description, storage capacity, product type and, for a pre-owned phone, the condition its name gives, with Cricket's id. Cricket's search shows no price, stock, delivery, rating, filter or sort, so those fields are null: the product page gives the price, the stock and the delivery. Returns total_results and has_next_page; pass page for the next page. One phone can appear once per color or storage, each with its own URL. When nothing matches, items is empty and no_match is true (the site then shows its whole phone list instead).

### How do I automatically search Cricket Wireless phones on cricketwireless.com?

Ask an AI agent connected to Reduck to run reduck/cricketwireless.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/search-products

### Is there a cricketwireless.com API to search Cricket Wireless phones?

You do not need one. "Search Cricket Wireless phones" drives the real cricketwireless.com pages in a browser, so it works whether or not cricketwireless.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, no_match, has_next_page, total_results.

### Do I need to be logged in to cricketwireless.com?

No. It only uses pages of cricketwireless.com that are reachable without signing in.

### Does it change anything on cricketwireless.com, or only read data?

It only reads. It looks things up on cricketwireless.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cricketwireless.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cricketwireless.com/search-products
