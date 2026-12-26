# Search Dillard's products

Automatically search Dillard's products on dillards.com. Search Dillard's by free text, for the country to ship to (the United States by default), with its sort orders and paging (96 products a page). Returns the total count, the page and the page count, and the products of that page: id and URL (which Get Dillard's product takes), name, brand, item number, price (the lowest of a range, with the highest beside it), the price before a reduction with its label (for example "Permanently Reduced"), images, rating, review count, badges (for example "Dillard's Exclusive"), color count and the country they ship to. Abroad, it lists only the products that ship there, with prices in the currency the site shows for that country. A search that names a category opens that category, whose products are returned; one that opens a page of categories only (for example "sweater") fails with an error that names them. A search with no match returns an empty list. A country Dillard's does not ship to fails with an error.

- Site: dillards.com
- Address: `reduck/dillards.com/search-products`
- Updated: 2026-12-25 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dillards.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dillards.com/search-products
```

## Input

- `query` (string, required): What to search for, as typed in Dillard's search box.
- `page` (integer, optional)
- `sort` (string, optional): Dillard's sort orders: Popular Items, Price Low To High, Price High To Low, Top Rated, Newest, Sale.
- `country` (string, optional): The country to ship to, as a two-letter code (US, BS, CA, GB). Outside the US, prices are in the currency of that country, and only the products that ship there are listed.

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `query` (string, optional)
- `total` (integer | null, optional)
- `currency` (string, optional)
- `page_count` (integer | null, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "Search Dillard's products" do?

Search Dillard's by free text, for the country to ship to (the United States by default), with its sort orders and paging (96 products a page). Returns the total count, the page and the page count, and the products of that page: id and URL (which Get Dillard's product takes), name, brand, item number, price (the lowest of a range, with the highest beside it), the price before a reduction with its label (for example "Permanently Reduced"), images, rating, review count, badges (for example "Dillard's Exclusive"), color count and the country they ship to. Abroad, it lists only the products that ship there, with prices in the currency the site shows for that country. A search that names a category opens that category, whose products are returned; one that opens a page of categories only (for example "sweater") fails with an error that names them. A search with no match returns an empty list. A country Dillard's does not ship to fails with an error.

### How do I automatically search Dillard's products on dillards.com?

Ask an AI agent connected to Reduck to run reduck/dillards.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dillards.com/search-products

### Is there a dillards.com API to search Dillard's products?

You do not need one. "Search Dillard's products" drives the real dillards.com pages in a browser, so it works whether or not dillards.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country.

### What does it return?

It returns url, page, items, query, total, currency, page_count, has_next_page.

### Do I need to be logged in to dillards.com?

No. It only uses pages of dillards.com that are reachable without signing in.

### Does it change anything on dillards.com, or only read data?

It only reads. It looks things up on dillards.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dillards.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dillards.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dillards.com/search-products
