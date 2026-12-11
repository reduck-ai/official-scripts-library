# Search JBL US products

Automatically search JBL US products on jbl.com. Search JBL's US store (www.jbl.com) by free-text query, with the store's sort orders and its filters (color, category, sale items...). Returns one page of results (18 products a page): the total the store counts, has_next_page, and the products in page order up to limit, each with name, product id, variant id, category, URL, price and price before the discount in USD, deal label (e.g. "Save 33%"), badges and picture, plus the filters the page offers (name and value to pass back in refinements). Nothing found, or a page past the last one: items empty and has_next_page false. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): other browsers are sent to another country's JBL store.

- Site: jbl.com
- Address: `reduck/jbl.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jbl.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jbl.com/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "flip" or "noise cancelling headphones".
- `page` (integer, optional): Result page (18 products a page). has_next_page says when to stop.
- `sort` (string, optional): The store's sort order: best-matches (Recommended, the store's default), price-low-to-high, price-high-to-low, product-name-ascending (A-Z), product-name-descending (Z-A), most-popular, top-sellers.
- `limit` (integer, optional): Maximum number of products to return from the page. Default: all of them.
- `refinements` (array, optional): Filters, each as name:value from the filters of an earlier result, e.g. "color:Black" or "listSalePriceDiff:All Sale Items".

## Output

- `url` (string, required): The search page of the query and its filters.
- `page` (integer, required): The result page returned.
- `items` (array, required): Products of the page, in page order, up to limit.
- `query` (string, required): The query searched.
- `total` (integer, required): Number of results the store counts. 0 when nothing matches.
- `filters` (array, required): Filters the page links for this search, the store's fixed ones (brand, isRefurbished) included.
- `has_next_page` (boolean, required): True when the store offers a page after this one. False on the last page, past it, and when nothing matches.

## FAQ

### What does "Search JBL US products" do?

Search JBL's US store (www.jbl.com) by free-text query, with the store's sort orders and its filters (color, category, sale items...). Returns one page of results (18 products a page): the total the store counts, has_next_page, and the products in page order up to limit, each with name, product id, variant id, category, URL, price and price before the discount in USD, deal label (e.g. "Save 33%"), badges and picture, plus the filters the page offers (name and value to pass back in refinements). Nothing found, or a page past the last one: items empty and has_next_page false. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): other browsers are sent to another country's JBL store.

### How do I automatically search JBL US products on jbl.com?

Ask an AI agent connected to Reduck to run reduck/jbl.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbl.com/search-products

### Is there a jbl.com API to search JBL US products?

You do not need one. "Search JBL US products" drives the real jbl.com pages in a browser, so it works whether or not jbl.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, refinements.

### What does it return?

It returns url, page, items, query, total, filters, has_next_page.

### Do I need to be logged in to jbl.com?

No. It only uses pages of jbl.com that are reachable without signing in.

### Does it change anything on jbl.com, or only read data?

It only reads. It looks things up on jbl.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jbl.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbl.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jbl.com/search-products
