# Search franprix products on promotion

Automatically search franprix products on promotion on franprix.fr. Searches the products of franprix.fr by words, 16 per page, with a department filter. franprix lists only products on promotion: each item has its price, price before discount, loyalty-card cashback, offers and dates. Returns the departments of the results as filters.

- Site: franprix.fr
- Address: `reduck/franprix.fr/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/franprix.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/franprix.fr/search-products
```

## Input

- `query` (string, required): The words to search, e.g. "lait".
- `cursor` (string, optional): The next_cursor of a previous result, to read the next page of 16 products.
- `filter` (string, optional): A department value from `filters` of a previous result, e.g. "boissons" or a sub-department.

## Output

- `url` (string, optional)
- `page` (integer, optional)
- `items` (array, optional): The products of this page, in the order of the site. franprix lists only products on promotion.
- `query` (string, optional)
- `total` (integer, optional): The number of products the search finds, all pages, with the filter.
- `filter` (string | null, optional)
- `filters` (array, optional): The departments and sub-departments of the results, with their product counts. The site offers no sort.
- `currency` (string, optional): ISO 4217 code.
- `page_count` (integer, optional): 0 when nothing matches.
- `next_cursor` (string | null, optional): Pass it back as cursor for the next page. Null on the last page.

## FAQ

### What does "Search franprix products on promotion" do?

Searches the products of franprix.fr by words, 16 per page, with a department filter. franprix lists only products on promotion: each item has its price, price before discount, loyalty-card cashback, offers and dates. Returns the departments of the results as filters.

### How do I automatically search franprix products on promotion on franprix.fr?

Ask an AI agent connected to Reduck to run reduck/franprix.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/franprix.fr/search-products

### Is there a franprix.fr API to search franprix products on promotion?

You do not need one. "Search franprix products on promotion" drives the real franprix.fr pages in a browser, so it works whether or not franprix.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: cursor, filter.

### What does it return?

It returns url, page, items, query, total, filter, filters, currency, page_count, next_cursor.

### Do I need to be logged in to franprix.fr?

No. It only uses pages of franprix.fr that are reachable without signing in.

### Does it change anything on franprix.fr, or only read data?

It only reads. It looks things up on franprix.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/franprix.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/franprix.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/franprix.fr/search-products
