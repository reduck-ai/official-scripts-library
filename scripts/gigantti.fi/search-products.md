# Search Gigantti products

Automatically search Gigantti products on gigantti.fi. Search gigantti.fi (Finland) by free text, with its sort orders. Returns one page of up to 48 products in items, each with its id (which Get Gigantti product takes), url, name, brand, seller, price and the price before a discount in euros, the savings label, picture, stock line, rating and review count, plus has_next_page. items is empty when nothing matches. Gigantti refuses many addresses outside Finland: callers run it on a cloud browser from a Nordic or nearby European address.

- Site: gigantti.fi
- Address: `reduck/gigantti.fi/search-products`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gigantti.fi/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gigantti.fi/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 48 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: popular (Suosituimmat, the default), price-asc (cheapest first), price-desc (most expensive first), wholesalestock_desc (orderable from the web shop first), rating_desc (best rated first).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): EUR: every price of the result is in euros, VAT included.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Gigantti products" do?

Search gigantti.fi (Finland) by free text, with its sort orders. Returns one page of up to 48 products in items, each with its id (which Get Gigantti product takes), url, name, brand, seller, price and the price before a discount in euros, the savings label, picture, stock line, rating and review count, plus has_next_page. items is empty when nothing matches. Gigantti refuses many addresses outside Finland: callers run it on a cloud browser from a Nordic or nearby European address.

### How do I automatically search Gigantti products on gigantti.fi?

Ask an AI agent connected to Reduck to run reduck/gigantti.fi/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gigantti.fi/search-products

### Is there a gigantti.fi API to search Gigantti products?

You do not need one. "Search Gigantti products" drives the real gigantti.fi pages in a browser, so it works whether or not gigantti.fi offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to gigantti.fi?

No. It only uses pages of gigantti.fi that are reachable without signing in.

### Does it change anything on gigantti.fi, or only read data?

It only reads. It looks things up on gigantti.fi and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gigantti.fi/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gigantti.fi/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gigantti.fi/search-products
