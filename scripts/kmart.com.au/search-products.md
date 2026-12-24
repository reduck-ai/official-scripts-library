# Search Kmart Australia products

Automatically search Kmart Australia products on kmart.com.au. Search kmart.com.au by free text, with the site's sort and its filters (shop, category, colour, price band, brand and the other facets it returns). Returns one page of up to 60 results: total, has_next_page, the facets with their values for the filters arg, and items with id, url, name, brand, price and the struck-through was price in Australian dollars, picture, rating, review count, the sellers the card names (Kmart, Target, marketplace shops), badges, bestseller and clearance flags. Results include marketplace products, as the site shows by default. A search with no match returns an empty list. A search that the site answers with a category page returns that category's products. Delivery and stock are not on a search card: get-product gives them.

- Site: kmart.com.au
- Address: `reduck/kmart.com.au/search-products`
- Updated: 2026-12-20 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kmart.com.au/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kmart.com.au/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 60 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (Popular, the default), newest (New), price-asc ($), price-desc ($$$).
- `filters` (array, optional): Filters as facet:value, from facets of an earlier call, e.g. "Shops:Kmart", "Colour:Black", "Brand:Anko". Values of one facet are alternatives; different facets all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required)
- `facets` (array, required)
- `currency` (string, required): AUD: every price of the store.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Kmart Australia products" do?

Search kmart.com.au by free text, with the site's sort and its filters (shop, category, colour, price band, brand and the other facets it returns). Returns one page of up to 60 results: total, has_next_page, the facets with their values for the filters arg, and items with id, url, name, brand, price and the struck-through was price in Australian dollars, picture, rating, review count, the sellers the card names (Kmart, Target, marketplace shops), badges, bestseller and clearance flags. Results include marketplace products, as the site shows by default. A search with no match returns an empty list. A search that the site answers with a category page returns that category's products. Delivery and stock are not on a search card: get-product gives them.

### How do I automatically search Kmart Australia products on kmart.com.au?

Ask an AI agent connected to Reduck to run reduck/kmart.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kmart.com.au/search-products

### Is there a kmart.com.au API to search Kmart Australia products?

You do not need one. "Search Kmart Australia products" drives the real kmart.com.au pages in a browser, so it works whether or not kmart.com.au offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, items, query, total, facets, currency, has_next_page.

### Do I need to be logged in to kmart.com.au?

No. It only uses pages of kmart.com.au that are reachable without signing in.

### Does it change anything on kmart.com.au, or only read data?

It only reads. It looks things up on kmart.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kmart.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kmart.com.au/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kmart.com.au/search-products
