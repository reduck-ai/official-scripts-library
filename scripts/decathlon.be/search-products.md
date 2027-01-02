# Search Decathlon Belgium products

Automatically search Decathlon Belgium products on decathlon.be. Search Decathlon Belgium (decathlon.be, French site, prices in euros; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in euros, discount, the coupon the card shows (what to do to pay less, such as 50% sur la 3ème paire), badges, rating, review count, pictures, the seller (Decathlon or a marketplace seller), availability and delivery lines, the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, color, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. A query with no match gives an empty list. The search takes no postcode: its cards are the same for every place, and ships_to is null. Pass a link to Get Decathlon Belgium product, which takes a postcode. Texts are in French.

- Site: decathlon.be
- Address: `reduck/decathlon.be/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.be/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.be/search-products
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
- `currency` (string, required): The currency of every price, as a code: EUR.
- `total_pages` (integer | null, required)
- `category_url` (string | null, required): The category page the site opened for this query instead of search results, whose listing the items are. Null for ordinary search results. A category page does not take the sort.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `applied_filters` (array, required)

## FAQ

### What does "Search Decathlon Belgium products" do?

Search Decathlon Belgium (decathlon.be, French site, prices in euros; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price in euros, discount, the coupon the card shows (what to do to pay less, such as 50% sur la 3ème paire), badges, rating, review count, pictures, the seller (Decathlon or a marketplace seller), availability and delivery lines, the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, color, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. A query with no match gives an empty list. The search takes no postcode: its cards are the same for every place, and ships_to is null. Pass a link to Get Decathlon Belgium product, which takes a postcode. Texts are in French.

### How do I automatically search Decathlon Belgium products on decathlon.be?

Ask an AI agent connected to Reduck to run reduck/decathlon.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.be/search-products

### Is there a decathlon.be API to search Decathlon Belgium products?

You do not need one. "Search Decathlon Belgium products" drives the real decathlon.be pages in a browser, so it works whether or not decathlon.be offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, facets.

### What does it return?

It returns page, items, query, filters, currency, total_pages, category_url, has_next_page, total_results, applied_filters.

### Do I need to be logged in to decathlon.be?

No. It only uses pages of decathlon.be that are reachable without signing in.

### Does it change anything on decathlon.be, or only read data?

It only reads. It looks things up on decathlon.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.be/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.be/search-products
