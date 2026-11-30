# Search YETI UK products

Automatically search YETI UK products on uk.yeti.com. Search the YETI UK store (uk.yeti.com, prices in pounds sterling, texts in English) by free-text query, with the site's sort orders and its filters (category, color, collection, size, features, material, lid type, price range). Returns one page of 24 products in the site's order: product id, handle (the id Get YETI UK product takes), link, series, name, subline, full title, product type, SKU, price and struck-through price in pounds, image and the number of colors, plus the total count, page count, has_next_page and the filters the site offers, each value with the string to pass back. Each color of a product is its own result. A search with no match returns an empty list. Works on a managed browser without a proxy.

- Site: uk.yeti.com
- Address: `reduck/uk.yeti.com/search-products`
- Updated: 2026-11-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/uk.yeti.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/uk.yeti.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the site's search box, for example rambler tumbler.
- `page` (integer, optional): Result page, 24 products a page. Stop when has_next_page is false.
- `sort` (string, optional): The site's sort orders: relevance, price low to high, price high to low.
- `filters` (array, optional): Filters, each as a filter string from the filters of a previous search (for example filter.p.m.filter.product_category=Tumblers), or a price bound as filter.v.price.gte=20 or filter.v.price.lte=40 (pounds). Values of one filter are alternatives; different filters all apply.

## Output

- `url` (string, required): The search page these results come from.
- `page` (integer, required)
- `items` (array, required): The products of the page, in the site's order. Empty when nothing matches.
- `query` (string, required)
- `filters` (array, required): The filters the site offers for this search.
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `sort` (string, optional)
- `currency` (string, optional): ISO 4217 code of every price: GBP.
- `total_results` (integer | null, optional): The site's count of results for the search.

## FAQ

### What does "Search YETI UK products" do?

Search the YETI UK store (uk.yeti.com, prices in pounds sterling, texts in English) by free-text query, with the site's sort orders and its filters (category, color, collection, size, features, material, lid type, price range). Returns one page of 24 products in the site's order: product id, handle (the id Get YETI UK product takes), link, series, name, subline, full title, product type, SKU, price and struck-through price in pounds, image and the number of colors, plus the total count, page count, has_next_page and the filters the site offers, each value with the string to pass back. Each color of a product is its own result. A search with no match returns an empty list. Works on a managed browser without a proxy.

### How do I automatically search YETI UK products on uk.yeti.com?

Ask an AI agent connected to Reduck to run reduck/uk.yeti.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/uk.yeti.com/search-products

### Is there a uk.yeti.com API to search YETI UK products?

You do not need one. "Search YETI UK products" drives the real uk.yeti.com pages in a browser, so it works whether or not uk.yeti.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, sort, items, query, filters, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to uk.yeti.com?

No. It only uses pages of uk.yeti.com that are reachable without signing in.

### Does it change anything on uk.yeti.com, or only read data?

It only reads. It looks things up on uk.yeti.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/uk.yeti.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/uk.yeti.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/uk.yeti.com/search-products
