# Search Sceptre products

Automatically search Sceptre products on sceptre.com. Search the Sceptre US store (TVs, monitors, sound bars, accessories) by free-text query, in all results, products only or accessories only, with the store's sort orders, a page size and a page. Returns one page of items: product id, model name and model year, URL, price in US dollars (and the price before a discount when the card shows one), rating and review count, pictures, feature labels, and whether the card offers Add to Cart or shows another state (ReStock Soon, Out Of Stock); most TVs and monitors are sold through other retailers and have no cart button. has_next_page is false on the last page, past it, and when nothing matches (items is then empty).

- Site: sceptre.com
- Address: `reduck/sceptre.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sceptre.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sceptre.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example a model number (C345B-QU240T), a size or a kind of product (curved, remote).
- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (string, optional): Sort order: newest (new arrivals), price_asc, price_desc, rating (highest rated), size_asc (small to large screen), size_desc. Omit for the store's default order.
- `limit` (integer, optional): Number of results per page (the store shows 16 by default).
- `section` (string, optional): The tab of the search results: all (the default), products (TVs, monitors, audio) or accessories (remotes, cables, adapters, stands).

## Output

- `url` (string, required): The search page read.
- `page` (integer, required): The page read.
- `items` (array, required): The results in page order. Empty when nothing matches or the page is past the last one.
- `query` (string, required): The query searched.
- `section` (string, required): The tab of the results that was read.
- `has_next_page` (boolean, required): True when the store offers a page after this one.
- `sort` (string | null, optional): The sort order asked, null for the store's default.

## FAQ

### What does "Search Sceptre products" do?

Search the Sceptre US store (TVs, monitors, sound bars, accessories) by free-text query, in all results, products only or accessories only, with the store's sort orders, a page size and a page. Returns one page of items: product id, model name and model year, URL, price in US dollars (and the price before a discount when the card shows one), rating and review count, pictures, feature labels, and whether the card offers Add to Cart or shows another state (ReStock Soon, Out Of Stock); most TVs and monitors are sold through other retailers and have no cart button. has_next_page is false on the last page, past it, and when nothing matches (items is then empty).

### How do I automatically search Sceptre products on sceptre.com?

Ask an AI agent connected to Reduck to run reduck/sceptre.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sceptre.com/search-products

### Is there a sceptre.com API to search Sceptre products?

You do not need one. "Search Sceptre products" drives the real sceptre.com pages in a browser, so it works whether or not sceptre.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, section.

### What does it return?

It returns url, page, sort, items, query, section, has_next_page.

### Do I need to be logged in to sceptre.com?

No. It only uses pages of sceptre.com that are reachable without signing in.

### Does it change anything on sceptre.com, or only read data?

It only reads. It looks things up on sceptre.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sceptre.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sceptre.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sceptre.com/search-products
