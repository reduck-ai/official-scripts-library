# Search Denon products

Automatically search Denon products on denon.com. Search the products of the Denon US store (denon.com/en-us) by free-text query, 18 at a time, with the store's own filters (product type, channels, power, streaming, price range and the others its search page shows) and its sort orders. Each item has its product id, name, tagline, URL, image, price, the MSRP it is reduced from when it is on sale, and its badge ("Sale", "New", "Refurbished"). Returns the filters and sorts the search offers, with their values, to pass back. Pass next_cursor back as cursor for the next products; it is null on the last page. A query with no match returns no items.

- Site: denon.com
- Address: `reduck/denon.com/search-products`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/denon.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/denon.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example "receiver" or "AVR-X3800H".
- `sort` (string, optional): A sort order by its id from sorts: Featured (default), top-sellers, price-low-to-high, price-high-to-low, product-name-ascending, product-name-descending.
- `cursor` (integer, optional): next_cursor of the previous call, for the next 18 products; 0 for the first.
- `refinements` (array, optional): Filters of the search page, each as group:value, with the group id and a value from filters of an earlier call, for example "product-type:AV Receivers" or "price:$500 - $999.99". Values of one group are alternatives; different groups all apply. Case is ignored.

## Output

- `url` (string, required): The search page.
- `items` (array, required)
- `query` (string, required)
- `sorts` (array, required)
- `filters` (array, required)
- `next_cursor` (integer | null, required): Pass it back as cursor for the next products; null on the last page.
- `sort` (string | null, optional): The sort applied, or null for the default (Featured).
- `refinements` (array, optional): The filters applied, as group:value.
- `total_count` (integer | null, optional): The number of products the search finds, with the filters applied.

## FAQ

### What does "Search Denon products" do?

Search the products of the Denon US store (denon.com/en-us) by free-text query, 18 at a time, with the store's own filters (product type, channels, power, streaming, price range and the others its search page shows) and its sort orders. Each item has its product id, name, tagline, URL, image, price, the MSRP it is reduced from when it is on sale, and its badge ("Sale", "New", "Refurbished"). Returns the filters and sorts the search offers, with their values, to pass back. Pass next_cursor back as cursor for the next products; it is null on the last page. A query with no match returns no items.

### How do I automatically search Denon products on denon.com?

Ask an AI agent connected to Reduck to run reduck/denon.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/search-products

### Is there a denon.com API to search Denon products?

You do not need one. "Search Denon products" drives the real denon.com pages in a browser, so it works whether or not denon.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, cursor, refinements.

### What does it return?

It returns url, sort, items, query, sorts, filters, next_cursor, refinements, total_count.

### Do I need to be logged in to denon.com?

No. It only uses pages of denon.com that are reachable without signing in.

### Does it change anything on denon.com, or only read data?

It only reads. It looks things up on denon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/denon.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/denon.com/search-products
