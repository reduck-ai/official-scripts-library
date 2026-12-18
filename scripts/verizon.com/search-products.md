# Search Verizon products

Automatically search Verizon products on verizon.com. Search Verizon's shop (phones, tablets, watches, accessories) by free-text query, with the results page's own filters (brand, color, memory, OS, condition, rating, price, availability) and sort (best match, highest rating, lowest price, highest price). Returns one page of up to 24 results: each item's id, title, URL, picture, type, price as Verizon shows it (a monthly price "Starts at $27.22/mo" with its term and APR, or a full price), the struck-through price before the deal, the full retail price, the deal badge ("Save $1020."), rating, colors and whether every color is out of stock. Also returns the total count, has_next_page, the spelling Verizon used when it corrected the query, the sort options and the filter groups with each option's value and count; pass a value back in filters under the group's key (one value per group, as the page allows). A query with no match returns an empty list; a filter value the search does not offer is refused with the values it does. Prices are in US dollars for a signed-out visitor.

- Site: verizon.com
- Address: `reduck/verizon.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/verizon.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/verizon.com/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "iphone".
- `page` (integer, optional): Result page, 24 results a page; has_next_page says when to stop.
- `sort` (string, optional): Sort order, as the page's Sort by menu offers it.
- `filters` (object, optional): Filters of the results page, one value per group, each taken from filters[].options[].value of an earlier call with the same query, under that group's key.

## Output

- `url` (string, required)
- `page` (integer, required)
- `sort` (string, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `sort_options` (array, required)
- `has_next_page` (boolean, required)
- `total` (integer | null, optional)
- `corrected_query` (string | null, optional): The spelling Verizon searched instead, when it corrected the query.

## FAQ

### What does "Search Verizon products" do?

Search Verizon's shop (phones, tablets, watches, accessories) by free-text query, with the results page's own filters (brand, color, memory, OS, condition, rating, price, availability) and sort (best match, highest rating, lowest price, highest price). Returns one page of up to 24 results: each item's id, title, URL, picture, type, price as Verizon shows it (a monthly price "Starts at $27.22/mo" with its term and APR, or a full price), the struck-through price before the deal, the full retail price, the deal badge ("Save $1020."), rating, colors and whether every color is out of stock. Also returns the total count, has_next_page, the spelling Verizon used when it corrected the query, the sort options and the filter groups with each option's value and count; pass a value back in filters under the group's key (one value per group, as the page allows). A query with no match returns an empty list; a filter value the search does not offer is refused with the values it does. Prices are in US dollars for a signed-out visitor.

### How do I automatically search Verizon products on verizon.com?

Ask an AI agent connected to Reduck to run reduck/verizon.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/verizon.com/search-products

### Is there a verizon.com API to search Verizon products?

You do not need one. "Search Verizon products" drives the real verizon.com pages in a browser, so it works whether or not verizon.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, sort, items, query, total, filters, currency, sort_options, has_next_page, corrected_query.

### Do I need to be logged in to verizon.com?

No. It only uses pages of verizon.com that are reachable without signing in.

### Does it change anything on verizon.com, or only read data?

It only reads. It looks things up on verizon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/verizon.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/verizon.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/verizon.com/search-products
