# Search Saks Fifth Avenue products

Automatically search Saks Fifth Avenue products on saksfifthavenue.com. Search the products of saksfifthavenue.com (the US store, prices in US dollars) by keywords, one page at a time, with the sort orders the site offers. Each product gives its URL and id (which Get Saks Fifth Avenue product takes), brand, name, price, the price before a discount when the card shows one, pictures, the card's badge (for example "Best Seller", "Limited Inventory") and its promotion line. Returns the total count of results the site states; an empty list when the site finds nothing. Cards show no rating, stock or delivery: those fields are null.

- Site: saksfifthavenue.com
- Address: `reduck/saksfifthavenue.com/search-products`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/saksfifthavenue.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/saksfifthavenue.com/search-products
```

## Input

- `query` (string, required): Keywords, as typed in the site's search box.
- `page` (integer, optional): Page of results, from 1.
- `sort` (string, optional): featured_newest (Featured, the site's default), best-sellers-dollars (Best Sellers), newest, price-high-to-low, price-low-to-high, sale-first, brand (Brand A-Z).
- `limit` (integer, optional): Products per page; the site's own page holds 24.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required)
- `total_results` (integer | null, required): The count of results the page states. Null when it states none.
- `url` (string, optional)
- `has_more` (boolean, optional)

## FAQ

### What does "Search Saks Fifth Avenue products" do?

Search the products of saksfifthavenue.com (the US store, prices in US dollars) by keywords, one page at a time, with the sort orders the site offers. Each product gives its URL and id (which Get Saks Fifth Avenue product takes), brand, name, price, the price before a discount when the card shows one, pictures, the card's badge (for example "Best Seller", "Limited Inventory") and its promotion line. Returns the total count of results the site states; an empty list when the site finds nothing. Cards show no rating, stock or delivery: those fields are null.

### How do I automatically search Saks Fifth Avenue products on saksfifthavenue.com?

Ask an AI agent connected to Reduck to run reduck/saksfifthavenue.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/saksfifthavenue.com/search-products

### Is there a saksfifthavenue.com API to search Saks Fifth Avenue products?

You do not need one. "Search Saks Fifth Avenue products" drives the real saksfifthavenue.com pages in a browser, so it works whether or not saksfifthavenue.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit.

### What does it return?

It returns url, page, items, query, currency, has_more, total_results.

### Do I need to be logged in to saksfifthavenue.com?

No. It only uses pages of saksfifthavenue.com that are reachable without signing in.

### Does it change anything on saksfifthavenue.com, or only read data?

It only reads. It looks things up on saksfifthavenue.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/saksfifthavenue.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/saksfifthavenue.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/saksfifthavenue.com/search-products
