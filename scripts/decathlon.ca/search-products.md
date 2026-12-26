# Search Decathlon Canada products

Automatically search Decathlon Canada products on decathlon.ca. Search Decathlon Canada (decathlon.ca, English site, prices in Canadian dollars before taxes as the site shows them; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price, discount, the badges of its card (Promotion, Last quantities), the promotion dates as written, rating, review count, pictures, the seller (Decathlon or a marketplace seller), the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (seller, brand, colour, gender, product type, price, size, sport), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. A query with no match gives an empty list. The search takes no postcode: its cards are the same for every place. Pass a link to Get Decathlon Canada product, which takes a postcode.

- Site: decathlon.ca
- Address: `reduck/decathlon.ca/search-products`
- Updated: 2026-12-25 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.ca/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.ca/search-products
```

## Input

- `query` (string, required): Free-text search, for example "tent" or "hockey skates".
- `page` (integer, optional): Page of results, 40 per page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: relevance, price ascending, price descending, biggest discount, best rated.
- `facets` (array, optional): Filters to apply, each one a facet string taken from the filters of an earlier search (for example "attributes.brandId:1592|QUECHUA_"). Several are combined.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required): The currency of every price: CAD.
- `total_pages` (integer | null, required)
- `category_url` (string | null, required): The category page the site opened for this query instead of search results, whose listing the items are. Null for ordinary search results.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `applied_filters` (array, required)

## FAQ

### What does "Search Decathlon Canada products" do?

Search Decathlon Canada (decathlon.ca, English site, prices in Canadian dollars before taxes as the site shows them; sports retailer and marketplace) by free-text query, with the site's own sort orders and filters. Returns one page of 40 results: the total number of results, the page count and has_next_page, then for each product its sku id, name, link, brand, price and struck-through list price, discount, the badges of its card (Promotion, Last quantities), the promotion dates as written, rating, review count, pictures, the seller (Decathlon or a marketplace seller), the sizes on offer and whether it can be bought online. Also returns the filters that apply and the filters the page offers (seller, brand, colour, gender, product type, price, size, sport), each value with its result count and the facet to pass back in facets. A query the site sends to a category page returns that category's products, with its link in category_url. A query with no match gives an empty list. The search takes no postcode: its cards are the same for every place. Pass a link to Get Decathlon Canada product, which takes a postcode.

### How do I automatically search Decathlon Canada products on decathlon.ca?

Ask an AI agent connected to Reduck to run reduck/decathlon.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ca/search-products

### Is there a decathlon.ca API to search Decathlon Canada products?

You do not need one. "Search Decathlon Canada products" drives the real decathlon.ca pages in a browser, so it works whether or not decathlon.ca offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, facets.

### What does it return?

It returns page, items, query, filters, currency, total_pages, category_url, has_next_page, total_results, applied_filters.

### Do I need to be logged in to decathlon.ca?

No. It only uses pages of decathlon.ca that are reachable without signing in.

### Does it change anything on decathlon.ca, or only read data?

It only reads. It looks things up on decathlon.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ca/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.ca/search-products
