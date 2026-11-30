# Search YETI France products

Automatically search YETI France products on fr.yeti.com. Search the YETI France store (fr.yeti.com, prices in euros, texts in French) by free-text query, with the site's sort orders and its filters (category, color, collection, size, features, material, lid type, price range). Returns one page of 24 products in the site's order: product id, handle (the id Get YETI France product takes), link, series, name, subline, full title, product type, SKU, price and struck-through price in euros, image and the number of colors, plus the total count, page count, has_next_page and the filters the site offers, each value with the string to pass back. Each color of a product is its own result. A search with no match returns an empty list. Works on a managed browser without a proxy.

- Site: fr.yeti.com
- Address: `reduck/fr.yeti.com/search-products`
- Updated: 2026-11-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fr.yeti.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fr.yeti.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the site's search box, for example gobelet rambler.
- `page` (integer, optional): Result page, 24 products a page. Stop when has_next_page is false.
- `sort` (string, optional): The site's sort orders: relevance, price low to high, price high to low.
- `filters` (array, optional): Filters, each as a filter string from the filters of a previous search (for example filter.p.m.filter.product_category=Tumblers), or a price bound as filter.v.price.gte=20 or filter.v.price.lte=40 (euros). Values of one filter are alternatives; different filters all apply.

## Output

- `url` (string, required): The search page these results come from.
- `page` (integer, required)
- `items` (array, required): The products of the page, in the site's order. Empty when nothing matches.
- `query` (string, required)
- `filters` (array, required): The filters the site offers for this search.
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `sort` (string, optional)
- `currency` (string, optional): ISO 4217 code of every price: EUR.
- `total_results` (integer | null, optional): The site's count of results for the search.

## FAQ

### What does "Search YETI France products" do?

Search the YETI France store (fr.yeti.com, prices in euros, texts in French) by free-text query, with the site's sort orders and its filters (category, color, collection, size, features, material, lid type, price range). Returns one page of 24 products in the site's order: product id, handle (the id Get YETI France product takes), link, series, name, subline, full title, product type, SKU, price and struck-through price in euros, image and the number of colors, plus the total count, page count, has_next_page and the filters the site offers, each value with the string to pass back. Each color of a product is its own result. A search with no match returns an empty list. Works on a managed browser without a proxy.

### How do I automatically search YETI France products on fr.yeti.com?

Ask an AI agent connected to Reduck to run reduck/fr.yeti.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fr.yeti.com/search-products

### Is there a fr.yeti.com API to search YETI France products?

You do not need one. "Search YETI France products" drives the real fr.yeti.com pages in a browser, so it works whether or not fr.yeti.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, sort, items, query, filters, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to fr.yeti.com?

No. It only uses pages of fr.yeti.com that are reachable without signing in.

### Does it change anything on fr.yeti.com, or only read data?

It only reads. It looks things up on fr.yeti.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fr.yeti.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fr.yeti.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fr.yeti.com/search-products
