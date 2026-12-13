# Search RadioShack products

Automatically search RadioShack products on radioshack.com. Search RadioShack's catalog by keyword and read one page of results: each item's product id, SKU, title, URL, picture, price, the MSRP or regular price it is compared to and the badge (such as "50% OFF") when the card shows them; plus the total number of results and whether a next page exists. Optional: page, a sort among the page's options (relevance, name, price, size), the direction, and the page size the site offers (12, 24 or 36). A search with no match returns no items. Run it on a managed browser with a proxy in the US (browser: "cloud", country: "US"): the site blocks browsers outside the US. The left-column filters are not arguments of this version.

- Site: radioshack.com
- Address: `reduck/radioshack.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/radioshack.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/radioshack.com/search-products
```

## Input

- `query` (string, required): What to search for, as typed in the site's search box.
- `page` (integer, optional): The page of results.
- `sort` (string, optional): One of the page's sort options: relevance (the default), name, price or size.
- `limit` (integer, optional): One of the page sizes the site offers. Omit for its default of 24.
- `direction` (string, optional): The order of the sort. Omit for the site's default.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `url` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search RadioShack products" do?

Search RadioShack's catalog by keyword and read one page of results: each item's product id, SKU, title, URL, picture, price, the MSRP or regular price it is compared to and the badge (such as "50% OFF") when the card shows them; plus the total number of results and whether a next page exists. Optional: page, a sort among the page's options (relevance, name, price, size), the direction, and the page size the site offers (12, 24 or 36). A search with no match returns no items. Run it on a managed browser with a proxy in the US (browser: "cloud", country: "US"): the site blocks browsers outside the US. The left-column filters are not arguments of this version.

### How do I automatically search RadioShack products on radioshack.com?

Ask an AI agent connected to Reduck to run reduck/radioshack.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/radioshack.com/search-products

### Is there a radioshack.com API to search RadioShack products?

You do not need one. "Search RadioShack products" drives the real radioshack.com pages in a browser, so it works whether or not radioshack.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, direction.

### What does it return?

It returns url, page, items, query, has_next_page, total_results.

### Do I need to be logged in to radioshack.com?

No. It only uses pages of radioshack.com that are reachable without signing in.

### Does it change anything on radioshack.com, or only read data?

It only reads. It looks things up on radioshack.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/radioshack.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/radioshack.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/radioshack.com/search-products
