# Search Decathlon Switzerland products

Automatically search Decathlon Switzerland products on decathlon.ch. Search Decathlon Switzerland with the site's sorts and filters, and get products with prices in Swiss francs.

- Site: decathlon.ch
- Address: `reduck/decathlon.ch/search-products`
- Updated: 2026-12-29 (v7)
- Author: Reduck AI (reduck)

## About

Use it to find sports products on decathlon.ch, the French site. You get 40 products per page with title, brand, price and struck-through price in CHF, rating, seller, sizes and whether you can buy it online, plus the filters the page offers. It works only in your own browser, through the Reduck extension. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.ch/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.ch/search-products
```

## Input

- `query` (string, required): Free-text search, for example "tente" or "ballon de football".
- `page` (integer, optional): Page of results, 40 per page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: relevance, price ascending, price descending, biggest discount, best rated.
- `facets` (array, optional): Filters to apply, each one a facet string taken from the filters of an earlier search (for example "brands:QUECHUA_"). Several are combined.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required): The currency of every price, as a code: CHF.
- `total_pages` (integer | null, required)
- `category_url` (string | null, required): The category page the site opened for this query instead of search results, whose listing the items are. Null for ordinary search results. A category page does not take the sort.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `applied_filters` (array, required)

## FAQ

### What does "Search Decathlon Switzerland products" do?

Search Decathlon Switzerland (decathlon.ch, French site, prices in Swiss francs; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in CHF, discount, the coupon the card shows (what to do to pay less, such as a code or buying several), badges, rating, review count, pictures, the seller (Decathlon or a marketplace seller), availability and delivery lines, the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, color, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. A query with no match gives an empty list. The search takes no postcode: its cards are the same everywhere in Switzerland; Get Decathlon Switzerland product takes one. Pass a link to Get Decathlon Switzerland product.

### How do I automatically search Decathlon Switzerland products on decathlon.ch?

Ask an AI agent connected to Reduck to run reduck/decathlon.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ch/search-products

### Is there a decathlon.ch API to search Decathlon Switzerland products?

You do not need one. "Search Decathlon Switzerland products" drives the real decathlon.ch pages in a browser, so it works whether or not decathlon.ch offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, facets.

### What does it return?

It returns page, items, query, filters, currency, total_pages, category_url, has_next_page, total_results, applied_filters.

### Do I need to be logged in to decathlon.ch?

No. It only uses pages of decathlon.ch that are reachable without signing in.

### Does it change anything on decathlon.ch, or only read data?

It only reads. It looks things up on decathlon.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ch/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.ch/search-products
