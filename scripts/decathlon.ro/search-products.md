# Search Decathlon Romania products

Automatically search Decathlon Romania products on decathlon.ro. Search Decathlon Romania (decathlon.ro, Romanian site, prices in Romanian lei; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through or recommended list price in lei, discount, the coupon the card shows (what to do to pay less, such as typing a code or buying several), price notes and promotion dates as written, badges, rating, review count, pictures, the seller (Decathlon or a marketplace seller), condition, availability and delivery lines when the card shows them, the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, color, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. For the name of a sport alone (for example "schi"), the site opens that sport's page: the result is then its few featured products, with the page's link in category_url, and a sort or a filter is refused with an error that says so; name a product ("clapari schi") to get the full results. A query the site sends to one product's page, such as a product code, returns that product. A query with no match, or a page past the last one, gives an empty list. The search takes no postcode: its cards are the same for every place. Pass a link to Get Decathlon Romania product, which takes one. Texts are in Romanian.

- Site: decathlon.ro
- Address: `reduck/decathlon.ro/search-products`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.ro/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.ro/search-products
```

## Input

- `query` (string, required): Free-text search, for example "minge fotbal" or "rucsac drumeție".
- `page` (integer, optional): Page of results, 40 per page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: relevance, price ascending, price descending, biggest discount, best rated.
- `facets` (array, optional): Filters to apply, each one a facet string taken from the filters of an earlier search with the same query (for example "attributes.brandId:461|DEUTER_", or "f-brand_quechua" on a category page). Several are combined.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required): The currency of every price, as a code: RON.
- `total_pages` (integer | null, required)
- `category_url` (string | null, required): The category page the site opened for this query instead of search results, whose listing the items are. Null for ordinary search results.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `applied_filters` (array, required)

## FAQ

### What does "Search Decathlon Romania products" do?

Search Decathlon Romania (decathlon.ro, Romanian site, prices in Romanian lei; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through or recommended list price in lei, discount, the coupon the card shows (what to do to pay less, such as typing a code or buying several), price notes and promotion dates as written, badges, rating, review count, pictures, the seller (Decathlon or a marketplace seller), condition, availability and delivery lines when the card shows them, the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (brand, color, size, sport, seller and more), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. For the name of a sport alone (for example "schi"), the site opens that sport's page: the result is then its few featured products, with the page's link in category_url, and a sort or a filter is refused with an error that says so; name a product ("clapari schi") to get the full results. A query the site sends to one product's page, such as a product code, returns that product. A query with no match, or a page past the last one, gives an empty list. The search takes no postcode: its cards are the same for every place. Pass a link to Get Decathlon Romania product, which takes one. Texts are in Romanian.

### How do I automatically search Decathlon Romania products on decathlon.ro?

Ask an AI agent connected to Reduck to run reduck/decathlon.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ro/search-products

### Is there a decathlon.ro API to search Decathlon Romania products?

You do not need one. "Search Decathlon Romania products" drives the real decathlon.ro pages in a browser, so it works whether or not decathlon.ro offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, facets.

### What does it return?

It returns page, items, query, filters, currency, total_pages, category_url, has_next_page, total_results, applied_filters.

### Do I need to be logged in to decathlon.ro?

No. It only uses pages of decathlon.ro that are reachable without signing in.

### Does it change anything on decathlon.ro, or only read data?

It only reads. It looks things up on decathlon.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ro/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.ro/search-products
